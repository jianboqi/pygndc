# GeoNDC container format v1.0 — delta over v0.9

v1.0 is an **additive extension** of [the v0.9 specification](FORMAT_SPECIFICATION.md): the ZIP
container, `meta.json` / `manifest.json` fields, chunk-blob framing, mask
and residual sections are unchanged. What changes:

1. the `version` string stamped into meta/manifest (`"1.0"`),
2. the `quantization_info` mode set (§6.2 of the v0.9 spec), extended with
   group-wise and bit-packed modes.

## 1. Versioning

- Writers stamp `version: "1.0"` (patch form `"1.0.x"` allowed).
- Readers MUST accept both `"0.9.x"` and `"1.0.x"` prefixes and reject
  anything else with a clean version error.
- A v0.9 reader encountering a v1.0 file rejects it at the version gate,
  even when the file only uses legacy quantization modes. This is by
  design: the version is the compatibility boundary.

## 2. New `quantization_info` modes

| Mode | Description |
|------|-------------|
| `int{4,5,6,8}_per_group_f16dec` | Group-wise: one float32 scale per `group_size` contiguous weights per grid component; decoder float16. Default when YAML omits `quantization_bit` (`int8`, `group_size=128`). |
| `int{4,5,6}_per_tensor_f16dec` | Per-tensor scales with bit-packed 4/5/6-bit grids (v0.9 only had 8/16-bit per-tensor). |
| `mixed_per_group_f16dec` | Per-group **adaptive** bit widths from {0,4,5,6,8} (0 = pruned group, zero payload bytes): one float32 scale *and* one uint8 width per `group_size`-weight group, allocated at save time under a size budget (see §2.2). |

New JSON field:

| Field | Type | Description |
|-------|------|-------------|
| `group_size` | int | Contiguous weights per scale; group modes only, >= 2. |

Group modes carry `sizes`, `components`, `decoder_size`, `decoder_name`,
`group_size` — but **no** `scales` in JSON: the scale table lives in the
weights blob (section 3). Per-tensor packed modes keep the v0.9 `scales`
field (one float per grid component).

### 2.1 Write semantics for `quantization_bit` (v0.9 → v1.0)

| | v0.9 (baseline) | v1.0 |
|---|---|---|
| Configuration without an explicit bit setting | `quantization_bit=16` → grid quantized to **int16 per-tensor** (`int16_per_tensor_f16dec`), decoder float16 | `quantization_bit=8` + `group_size=128` → **`int8_per_group_f16dec`** |
| Explicit `quantization_bit=16` | int16 per-tensor quantized grid | **plain `float16`** for all weights, no quantization; `quantization_group_size` ignored |
| Explicit `quantization_bit=8` | int8 per-tensor (`int8_per_tensor_f16dec`) | int8 **group-wise** by default; `group_size=0` selects the legacy per-tensor layout |

The bits=16 change is deliberate: float16 costs the same 2 bytes/weight
as the old int16 mode but carries no quantization error and no scale
table, so v1.0 never writes int16-quantized grids anymore.

**Old-file support**: readers (Python, native CPU/WGPU, web viewer) keep
decoding v0.9 payloads — `int8_per_tensor_f16dec`, `int16_per_tensor_f16dec`,
`int8`, `int16` and `float16` modes are unchanged on the read path. Only
the *write* semantics of bits=16 and the default export differ. Callers
that explicitly passed `quantization_bit=16` on v0.9 get float16 output
on v1.0 (same size, higher fidelity); existing v0.9 files need no
migration.

### 2.2 Hybrid mode: `quantization_bit: hybrid`

The automatic planner in pygndc 1.0.16 explicitly selects hybrid quantization.
Hand-written YAML with no bit setting uses the numeric default in §2.1.

`hybrid` (alias `mixed`) writes `mixed_per_group_f16dec`: every group keeps
the group-wise scale scheme, but each group carries its **own** bit width
from {0,4,5,6,8}, chosen at save time by a rate-distortion allocation. Per-group weight-domain
distortion at each width is weighted by a save-time-probed output
sensitivity (decile strata of group max|w|; near-dead groups measure
near-zero sensitivity and get pruned). Width `0` marks a **pruned group**:
the decoder emits exact zeros, the payload occupies 0 bytes, and the scale
slot is kept at 1.0. A Lagrangian pass spends a budget of
`quantization_hybrid_ratio` × uniform-int4 grid payload, then fills
leftover budget globally on the best marginal gain-per-byte upgrades
(upgrades with non-positive measured gain are never bought).

Config knobs (both optional, `output:` section):

| Key | Default | Meaning |
|-----|---------|---------|
| `quantization_bit: hybrid` | — | selects the allocation path |
| `quantization_hybrid_ratio` | 1.1 | budget = ratio × uniform-int4 grid payload (+ per-group scale/map overhead) |

Blob layout (pre-zstd), component-major:

    [grid payload: per-component variable-width packed groups]
    [decoder float16]
    [per-group scales, float32 LE]
    [per-group bit widths, uint8]

Packing contract: each group occupies `ceil(bits * count / 8)` bytes and
starts at a byte boundary; values pack LSB-first within the group per
§4, so when `group_size * bits` is not a multiple of 8 the group's last
byte carries zero pad bits (for `group_size` 128 full groups are exactly
16·b bytes with no in-group padding; a short tail group uses its actual
count). Component payloads are padded to an even byte count like other
v1.0 modes. `group_size` in JSON keeps its usual meaning.

Read path: quantized weights are **native-only**. The native CPU/WGPU
decoders ingest the mode as recipe segment **kind 7** (§5), with the
per-group bit-width table uploaded as a third parallel buffer next to
the scales. Readers never silently fall back to the Python decoder:
when the installed native build cannot ingest a file (older binding
without the `widths` parameter, or a native build predating width-0
support), loading raises a `DecompressionError` carrying the native
rejection reason.

## 3. Weights blob layout (group modes)

The pre-zstd `weights_bytes` payload is concatenated in this order:

1. **Grid components** in `components` order:
   - `bits=8`: one byte per weight (int8 two's complement, little endian);
   - `bits=4/5/6`: bit-packed, `ceil(n * bits / 8)` bytes (section 4).
   - Every grid region is **padded to an even byte count** (zero padding,
     never decoded) so the float16 decoder below always starts at an even
     offset — the native decoders read f16 as 16-bit words. Per-tensor
     int8/int16 modes keep their exact v0.9 widths (no padding).
2. **Decoder**: `decoder_size` float16 values (little endian), as in v0.9.
3. **Scale table**: float32 little endian; `ceil(sizes[i] / group_size)`
   entries per grid component, in `components` order.

Dequantization of weight `j` of component `i`:

```
g      = j // group_size                      # integer division
base_i = sum(ceil(sizes[i'] / group_size) for i' < i)
w      = q_j / scale_table[base_i + g]
```

Quantization formula (unchanged from v0.9 / experiments):
`qmax = 2**(bits-1) - 1`, `scale = qmax / (max|w| + 1e-9)` per group
(zero-padded tail; padded positions dequantize to 0), `q = round(w*scale)`
clipped to `[-qmax, qmax]`.

## 4. Bit-packing contract (bits 4/5/6)

- Weight `j` of a component starts at **global bit offset `j * bits`**
  within the component's region; each region starts byte-aligned.
- Bit order is **LSB-first**: value bit 0 lands in the lowest-addressed
  free bit; bytes are little endian; values are two's complement within
  `bits` (e.g. int4 stores -7..7, low nibble of each byte = even weights).
- Tail bits of the final byte are zero. Components pack independently —
  a component never shares bits with its neighbour.

The native packer, CPU decoder and WGPU upload kernel must agree bit for bit.

## 5. Native decoder recipe extension (additive)

The `load_quantized_weights(raw, recipe)` segment schema stays 5 x u32
(`[byte_offset, float_offset, count, kind, multiplier_bits]`, <= 64
segments, contiguous tiling). New segment **kinds**:

| kind | Meaning | Payload width |
|------|---------|---------------|
| 0 | int8 per-tensor | 1 B/weight (unchanged) |
| 1 | int16 per-tensor | 2 B/weight (unchanged) |
| 2 | float16 | 2 B/weight (unchanged) |
| 3 | int4 packed | `ceil(n*4/8)` rounded up to even, B/segment |
| 4 | int5 packed | `ceil(n*5/8)` rounded up to even, B/segment |
| 5 | int6 packed | `ceil(n*6/8)` rounded up to even, B/segment |
| 6 | int8 group-wise | `n` rounded up to even, B/segment |
| 7 | mixed variable-width groups | per group `ceil(bits * count_g / 8)` B (full groups byte-aligned), component payload padded to even; requires the `widths` buffer |

Scale source: when the binding receives `group_size > 0`, kinds 3/4/5/6
take per-group multipliers (`1/scale`, float32 LE) from a separate
`scales` buffer, indexed by the prefix sum of `ceil(count / group_size)`
over preceding quantized segments plus `(index - segment_begin) //
group_size`. The recipe multiplier field must still be finite (writers
use 1.0). Per-tensor files (group_size 0) keep kinds 0/1/2 (+3/4/5 with
the recipe multiplier) exactly as v0.9; kinds 6/7 never appear in
per-tensor files.

Kind 7 additionally requires a `widths` buffer: one uint8 bit width
per group in the same global group order as `scales`. Python writers emit
{0, 4, 5, 6, 8}; width `0` marks a pruned group (zero payload bytes,
decoder emits exact zeros, scale slot 1.0). The native decoders derive
each group's byte offset within its segment as the prefix sum of
`ceil(bits * count_g / 8)`; value `j` of a segment then reads `bits`
LSB-first two's-complement bits at `group_start * 8 + (j mod group_size)
* bits`, multiplied by the group's scale multiplier. Width 0 (pruned
group) occupies zero payload bytes and the native decoders emit exact
zeros for it; widths outside {0, 4, 5, 6, 8} are rejected at upload.
Native builds predating width-0 support reject 0 at upload and loading
raises a `DecompressionError` (no silent Python-decode fallback).

The Python binding adds `group_size=0, scales=None, widths=None`
parameters; defaults reproduce legacy behaviour bit-for-bit. An old
native build rejects new recipes (TypeError on the extra parameter) and
the reader surfaces that as a `DecompressionError` — there is no silent
fallback to Python decoding.

## 6. Compatibility matrix

| Writer | Reader | Result |
|--------|--------|--------|
| v0.9 | v1.0 | fully supported |
| v1.0 | v1.0 | fully supported |
| v1.0 | v0.9 | rejected at version gate (by design) |
| v0.9 | old native build | unchanged |
| v1.0 group/packed modes | old native build | `DecompressionError` (native-only read path) |
