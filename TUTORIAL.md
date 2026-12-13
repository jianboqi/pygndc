# pygndc Tutorial: Reading and Analyzing `.gndc` Files

**English** | [简体中文](TUTORIAL.zh-CN.md)

This tutorial covers installation, backend selection, metadata, spatial and temporal
queries, analysis helpers, export, and the desktop viewer. For the container specification, see
[the v1.0 changes](FORMAT_v1_0.md) and [the v0.9 base format](FORMAT_SPECIFICATION.md).

## 1. Installation

Install the standard package:

```bash
pip install pygndc
```

Prebuilt packages support Python 3.10–3.13 on Windows x86-64 and Linux x86-64
with glibc 2.28 or newer. The default mode uses a compatible GPU
when available and falls back to the CPU.

Community encoding is free for noncommercial use. Reading and decoding
do not require an encoder license. Contact `jianboqi@126.com` for evaluation or commercial use.

Install the optional viewer dependencies with:

```bash
pip install "pygndc[viewer]"
```

## 2. Choose a device

Use `native_wgpu` (default) to prefer a discrete GPU or `native_cpu` to use
the CPU.

List visible WGPU adapters and select one before the first WGPU reader is created:

```python
import pygndc

for adapter in pygndc.list_wgpu_adapters():
    print(adapter["index"], adapter["backend"], adapter["device_type"],
          adapter["preferred"], adapter["name"])

pygndc.set_wgpu_adapter("NVIDIA")
```

Use `pygndc.set_wgpu_adapter(None)` to restore the default discrete-GPU-first policy.
On systems with multiple identical GPUs, select the physical adapter by index before
creating the first reader or trainer:

```python
pygndc.set_wgpu_adapter_index(3)
```

For separate worker processes, set `PYGNDC_WGPU_ADAPTER_INDEX=0`, `1`, and so on.

## 3. Opening a Container

Use a context manager so model and container resources are released promptly:

```python
import pygndc

with pygndc.open("satellite.gndc") as dataset:
    print(dataset.info())
    frame = dataset.read(time=0)
```

Select a backend explicitly when required:

```python
with pygndc.open("satellite.gndc", mode="native_cpu") as dataset:
    frame = dataset.read(time=0)
```

Use the same calls for a whole image or a tiled file. Only the requested region and time need to be specified.

## 4. Metadata

```python
with pygndc.open("satellite.gndc") as dataset:
    print(dataset.shape)             # (T, H, W, C)
    print(dataset.n_timestamps)
    print(dataset.n_bands)
    print(dataset.height, dataset.width)
    print(dataset.timestamps)
    print(dataset.crs)
    print(dataset.transform)
    print(dataset.bounds)
    print(dataset.resolution)
    print(dataset.band_names)
    print(dataset.band_wavelengths)
    print(dataset.has_mask)
    print(dataset.has_residuals)
    print(dataset.metrics())
```

`metrics()` returns physical-unit quality metrics recorded by the encoder when they
are available, including per-band RMSE, MAE, maximum error, and PSNR.

## 5. Reading Data

The high-level API separates observed and synthesized time semantics:

| Method          | Time semantics                | Return shape                     |
| --------------- | ----------------------------- | -------------------------------- |
| `read()`        | Stored observation            | area `(H, W, C)` or point `(C,)` |
| `interpolate()` | Continuous model time         | area `(H, W, C)` or point `(C,)` |
| `series()`      | All stored times at one point | `(T, C)`                         |

### Observed frames

```python
with pygndc.open("satellite.gndc") as dataset:
    frame = dataset.read(time=0)
    frame = dataset.read(time="2024-06-15")

    # window=(column offset, row offset, width, height)
    patch = dataset.read(time=0, window=(100, 200, 512, 512))

    # bbox=(minimum x, minimum y, maximum x, maximum y)
    region = dataset.read(time=0, bbox=(116.3, 39.8, 116.5, 40.0))

    pixel = dataset.read(time=0, rowcol=(140, 200))
    pixel = dataset.read(time=0, latlng=(116.825, 40.486))
    rgb = dataset.read(time=0, bands=[2, 1, 0])
```

`read()` accepts a frame index or an exact timestamp. It preserves the
observed mask and stored residual corrections.

### Estimate values between observations

```python
with pygndc.open("satellite.gndc") as dataset:
    observed = dataset.read(0)
    filled = dataset.interpolate(0)
    linear = dataset.interpolate(0.5, method="linear")
    trend = dataset.interpolate("2024-06-15", method="smooth", rowcol=(140, 200))
```

An integer is a frame index. A float in `[0, 1]` represents normalized time.
A date-only string selects the first acquisition on that day if present.
Even an exact time follows the selected curve. To retrieve the original
decoded observation, call `read()`.

| Method | Behavior |
| --- | --- |
| `hermite` (default) | Uses a cubic curve with up to four valid dates. With two dates it gives the same result as Linear. |
| `linear` | Uses the two surrounding observations. Reflectance can vary nonlinearly between them. |
| `smooth` | Reduces the influence of isolated peaks and may soften real rapid changes. |

For Linear and Hermite, a missing value on an acquisition date can be filled if the pixel has valid observations on both sides within the time segment and its overlap. Estimates outside the observed span are less reliable.

Smooth uses dates where all bands are valid. Outside the observed span it returns the nearest endpoint estimate. Pixels with no valid observations remain missing. Start with a point or a small window for interactive work.

### Point time series

```python
with pygndc.open("satellite.gndc") as dataset:
    series = dataset.series(rowcol=(140, 200))
    selected = dataset.series(latlng=(116.5, 39.9), bands=[0, 3])
```

For large rasters, request only the window you need to reduce memory use.

## 6. Analysis Helpers

Vegetation-index methods accept optional `window` or `bbox` selectors:

```python
with pygndc.open("satellite.gndc") as dataset:
    ndvi = dataset.ndvi(t=0, red_band=2, nir_band=3)
    evi = dataset.evi(t=0, blue_band=0, red_band=2, nir_band=3)
    ndwi = dataset.ndwi(t=0, green_band=1, nir_band=3)
    ndmi = dataset.ndmi(t=0, nir_band=3, swir_band=4)
```

Spatial gradients are computed from reconstructed arrays:

```python
dx, dy = dataset.gradient(t=0, mode="spatial")
magnitude = dataset.gradient(t=0, mode="mag")
```

Standalone NumPy helpers are also available:

```python
from pygndc import compute_ndvi, compute_evi, compute_ndwi, compute_ndmi

ndvi = compute_ndvi(red, nir)
```

## 7. Export

```python
with pygndc.open("satellite.gndc") as dataset:
    array = dataset.to_numpy(t=0, window=(0, 0, 512, 512))
    dataset.to_tif("frame.tif", t=0)
    dataset.to_tifs("frames/", name_prefix="MODIS")
```

For xarray integration:

```bash
pip install "pygndc[xarray]"
```

```python
with pygndc.open("satellite.gndc") as dataset:
    xds = dataset.to_xarray(times=[0, 5, 10])
```

## 8. Desktop Viewer

```bash
pip install "pygndc[viewer]"
pygndc viewer
pygndc viewer -i satellite.gndc
```

Run `pygndc viewer` to open the viewer. Choose **Tools > WGPU Adapter** to select a GPU before opening a file. Use `-i` to open a file at startup.

## 9. Command-Line Examples

Without a date selector, `decompress` exports observed frames as GeoTIFFs.
`--timestamp` writes a NumPy array. A date range produces GeoTIFFs.
Both date selectors use interpolation, including on acquisition dates.

```bash
# Metadata
pygndc info satellite.gndc

# Reconstruct stored or interpolated frames
pygndc decompress -i satellite.gndc -o frames/
pygndc decompress -i satellite.gndc -o frame.npy --timestamp 2024-06-15 --method hermite
pygndc decompress -i satellite.gndc -o frames/ \
  --start 2024-01-01 --end 2024-12-31 --interval 5 --method smooth

# Select a decoder
pygndc decompress -i satellite.gndc -o frames/ --mode native_cpu

# Analysis and point extraction
pygndc ndvi -i satellite.gndc -o ndvi.tif --red-band 2 --nir-band 3
pygndc sample -i satellite.gndc --lon 116.5 --lat 39.9
pygndc timeseries -i satellite.gndc --row 140 --col 200 -o series.csv
```

## 10. Low-Level Reader

`GNDCReader` loads one chunk directly. Prefer `pygndc.open()` for multi-chunk files.

```python
from pygndc import GNDCReader

reader = GNDCReader(mode="native_wgpu")
reader.load("single_chunk.gndc")

frame = reader.reconstruct_single_frame(t_idx=0)
window = reader.reconstruct_window(
    t_idx=0,
    row_off=100,
    col_off=100,
    height=512,
    width=512,
)
series = reader.reconstruct_pixel_series(row=140, col=200)
reader.reset()
```
