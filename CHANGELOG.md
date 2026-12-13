# Release notes

## 1.0.16 — 2026-12-13

- Community encoding is now available for noncommercial use without a
  license file. Run `pygndc license status` to check the active mode.
- GeoTIFF series now require a valid, unique acquisition time for each
  frame. Compression lists missing, invalid or duplicate dates before
  training. A single image still works without a date.

## 1.0.15 — 2026-12-13

- `compress -i` and `autoparam` target 5% of uncompressed sample bytes by
  default. Use `--ratio 2%` to request a different budget. The generated YAML
  stores explicit XY and XYT resolutions and hash slot limits.
- Use `read()` to retain masks and residual corrections. `interpolate()`
  evaluates the selected curve even at a stored timestamp or frame index.
- Choose `hermite` (default), `linear` or `smooth` in Python and the CLI.
  Smooth can reduce isolated spikes and can also attenuate real rapid changes.
- Repeated Smooth queries over the same area can reuse cached observations
  and weights. Both CPU and WGPU are supported.
- Time queries accept ISO strings and Python `datetime` objects.
- Hybrid quantization assigns different bit widths to groups of weights
  to reduce file size. Optional residual corrections let you set error
  thresholds for observed pixels.
- New files use container format v1.0. Existing v0.9 files remain readable.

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
