# Release notes

## 1.0.16 — 2026-12-13

- `compress -i` and `autoparam` target 5% of uncompressed sample bytes by
  default. Use `--ratio 2%` to request a different budget. The generated YAML
  stores explicit XY and XYT resolutions and hash slot limits.
- Behavior change. `interpolate()` now evaluates the selected curve even at
  stored timestamps and frame indices. Use `read()` for the observed mask and
  residual corrections. Existing containers need no conversion.
- Added `smooth` alongside `linear` and the default `hermite` in the Python
  dataset API and decompression CLI. Smooth fits decoded observations, can
  suppress spikes and may attenuate real rapid changes.
- WGPU computes multiband confidence and local regression. A bounded tile
  cache reuses decoded samples and weights across dates. CPU remains available.
- Protected wheels accept datetime objects as well as ISO strings for time queries.

## 1.0.15 — 2026-12-10

- Much smaller models at comparable quality: hybrid mixed-bit weight
  quantization assigns each weight group one of {0, 4, 5, 6, 8} bits by its
  measured output sensitivity and prunes near-dead groups (width 0) entirely.
- Group-wise post-training quantization with per-group scales improves quality
  per byte over the previous per-tensor scheme.
- New `.gndc` format version 1.0; existing 0.9 files remain readable.
- Quantized weights are decoded exclusively by the native CPU/WGPU backends. A
  native build that cannot ingest a file now raises a clear `DecompressionError`
  instead of silently falling back to slow host-side decoding.
- Native decoders support pruned (width-0) groups.
- Optional error-bounded blocked-Zstd residual track for pixel models.

## 1.0.14 — 2026-10-05

- Faster encoder startup.
- More efficient GPU training.
- Lower memory use when reading residual corrections for requested dates from
  large archives. Older residual formats remain supported.
- Faster GPU loading of supported quantized models and repeated queries to the
  same date.
- Applications processing chunks in sequence can configure read-ahead and
  preparation budgets through `GNDCDataset`.
- Unreadable residual corrections raise a clear error instead of returning an
  incomplete reconstruction.

Existing `.gndc` files remain supported; re-encoding is not required.

Prebuilt packages cover Python 3.10–3.13 on Windows x86-64 and Linux x86-64
(glibc 2.28 or newer). Reading and decoding do not require an encoder license.
Creating `.gndc` files requires a valid encoder license.
