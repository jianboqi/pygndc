# pygndc API Reference

This reference describes the public dataset, reader, encoder, backend-selection, and
analysis APIs in pygndc 1.0.16.

## 1. Package-Level Functions

### `pygndc.open()`

```python
pygndc.open(path: str, mode: str = "native_wgpu") -> GNDCDataset
```

Opens a v1.0 or v0.9 `.gndc` container. This is the recommended read API for both single- and
multi-chunk files.

| Parameter | Type  | Default         | Description                                          |
| --------- | ----- | --------------- | ---------------------------------------------------- |
| `path`    | `str` | required        | Container path                                       |
| `mode`    | `str` | `"native_wgpu"` | `native_wgpu` or `native_cpu` |

```python
import pygndc

with pygndc.open("data.gndc") as dataset:
    frame = dataset.read(time=0)
```

### `GNDCCollection`

```python
GNDCCollection(
    path=None,
    *,
    mode="native_wgpu",
    memory_limit=None,
    cache_limit=None,
    max_open=None,
    workers=None,
)
```

Presents independently encoded `.gndc` members as one indexed logical cube. The
collection stores paths and geospatial metadata only; member datasets and neural
chunks are opened lazily.

By default, up to nine member files remain open. GPU backends use an 8 GiB
estimated cache budget; CPU caches use up to 8 GiB subject to available memory.
Models are loaded on demand. Set `cache_limit` and `max_open` explicitly to
adjust these limits for the query area and hardware.

```python
from pygndc import GNDCCollection

collection = GNDCCollection(mode="native_cpu")
collection.add(r"Y:\_GNDC\outputs\*.gndc")
collection.remove("obsolete_member")
collection.save("higlass_china.gndc-collection.json")

collection = GNDCCollection.load("higlass_china.gndc-collection.json")
values = collection.query(
    points=[(116.4, 39.9), (118.2, 36.5)],
    time="2023-07-15",
    bands=[0, 1],
)
```

`query()` requires exactly one of `points=` and `bbox=`. `time` accepts one
observed index/timestamp, a sequence, an inclusive timestamp slice, or `None` for
the complete observed time axis. Set `interpolate=True` for continuous-time
evaluation. Large spatiotemporal windows can be returned block-by-block with
`stream=True` or written to a memory-mapped `.npy` file through `out=`.

Adding and removing members modifies the in-memory index; `save()` persists the
change. `remove()` never deletes the underlying `.gndc` file.



### `pygndc.list_wgpu_adapters()`

```python
pygndc.list_wgpu_adapters() -> list[dict]
```

Returns WGPU adapters visible to the native runtime. Each record includes `index`,
`name`, `backend`, `device_type`, storage-buffer limits, and `preferred`. Physical
adapters with the same model name are returned as separate records.

### `pygndc.set_wgpu_adapter()`

```python
pygndc.set_wgpu_adapter(name: Optional[str]) -> None
```

Sets the process-wide adapter preference for future WGPU readers and trainers. `name`
is a case-insensitive substring such as `"NVIDIA"`, `"RTX 4080"`, or
`"Vulkan: NVIDIA"`. Pass `None` or an empty string to restore default selection.
Call this function before the first WGPU device is created.

### `pygndc.get_wgpu_adapter()`

```python
pygndc.get_wgpu_adapter() -> Optional[str]
```

Returns the current process-wide WGPU adapter preference.

### `pygndc.set_wgpu_adapter_index()`

```python
pygndc.set_wgpu_adapter_index(index: Optional[int]) -> None
```

Selects one physical adapter using an `index` returned by
`pygndc.list_wgpu_adapters()`. This is the recommended API on multi-GPU systems
with several identical cards. Pass `None` to restore default selection. The
equivalent environment variable is `PYGNDC_WGPU_ADAPTER_INDEX`.

### `pygndc.get_wgpu_adapter_index()`

```python
pygndc.get_wgpu_adapter_index() -> Optional[int]
```

Returns the current process-wide adapter-index preference.

## 2. Inference Modes

| Mode          | Backend              | Device                     | Requirements                                          |
| ------------- | -------------------- | -------------------------- | ----------------------------------------------------- |
| `native_wgpu` | Rust/WGPU            | Vulkan, DX12, or Metal GPU | Standard wheel; runtime CPU fallback                  |
| `native_cpu`  | Rust                 | CPU                        | Standard wheel                                        |

`native_wgpu` prefers a discrete adapter. If WGPU initialization or execution fails,
the reader or trainer falls back to native CPU and records the fallback reason.

## 2.1 NPY Training Input

```bash
pygndc tif2npy INPUT_TIF_FOLDER OUTPUT_NPY_FOLDER [--overwrite]
```

Converts a dated GeoTIFF series to the GeoNDC NPY input layout. Each frame is stored
as an HWC `.npy` array with its original dtype. The directory-level `metadata.json`
stores the authoritative frame order, timestamps, CRS, affine transform, nodata value,
band names, shape, and dtype. Conversion does not apply `data_scale`.

Use the prepared directory with the configuration-driven encoder:

```yaml
paths:
  input_path: prepared_npy
data:
  dataset_mode: npy
```

NPY inputs support the same `xy_tile_size`, `t_tile_size`, overlap, block, Native, and
TCNN training paths as standard TIF inputs.

The encoder accepts `train_loss_type: MSE_RRMSE` for band-wise relative MSE. Native and
TCNN derive fixed mean-one output weights from the complete chunk's per-band target energy.
This objective balances per-band RRMSE and is
useful when low-energy bands would otherwise be underweighted by ordinary MSE.

## 3. `GNDCDataset`

```python
GNDCDataset(
    path: str,
    mode: str = "native_wgpu",
    *,
    reader_pool=None,
    max_cached_readers=9,
    decoder_pool=None,
    prefetch_bytes: int = 0,
    prefetch_depth: int = 2,
    prepare_bytes: int = 0,
)
```

High-level, chunk-aware dataset interface returned by `pygndc.open()`. It supports the
context manager protocol.

### Loading and memory options

| Parameter | Default | Description |
|---|---:|---|
| `max_cached_readers` | `9` | Maximum cached chunk readers. `None` leaves the count unlimited; a supplied `reader_pool` manages its own cache. |
| `prefetch_bytes` | `0` | Byte budget for compressed chunks waiting to be consumed by `iter_chunk_readers()`. Zero disables background reads. |
| `prefetch_depth` | `2` | Maximum number of chunks waiting to be consumed. |
| `prepare_bytes` | `0` | Estimated buffer budget for preparing one next chunk in the background. Requires positive `prefetch_bytes`; zero reads compressed bytes only. |

Prefetch applies to the explicit chunk iterator, not ordinary `read()` calls:

```python
from pygndc import GNDCDataset

with GNDCDataset("data.gndc", prefetch_bytes=128 * 1024**2) as dataset:
    with dataset.iter_chunk_readers(dataset.manifest.chunks) as readers:
        for entry, reader in readers:
            print(entry.id, entry.file)
```

The budgets cover waiting chunks and estimated preparation buffers. They do not
include the chunk currently being queried, loaded models, or all temporary
allocations, and therefore are not a total process-memory limit. Chunks too
large for the budget are loaded synchronously. `prefetch_stats` reports consumed
reads, bytes, waiting time, and peak buffered bytes; waiting time includes
preparation when enabled.

GPU quantized loading does not reduce the float32 model's device-memory usage.
Frame-indexed residual corrections are read for requested dates; formats without
a date index retain their existing decoding behavior. Unreadable residual data
raises `DecompressionError` instead of returning an incomplete reconstruction.

### Properties

| Property           | Type                         | Description                                  |
| ------------------ | ---------------------------- | -------------------------------------------- |
| `mode`             | `str`                        | Requested inference mode                     |
| `shape`            | `tuple[int, int, int, int]`  | `(T, H, W, C)`                               |
| `n_timestamps`     | `int`                        | Number of stored observations                |
| `n_bands`          | `int`                        | Number of output bands                       |
| `height`, `width`  | `int`                        | Raster dimensions                            |
| `timestamps`       | `list[datetime]`             | Stored observation times                     |
| `crs`              | `rasterio.crs.CRS` or `None` | Coordinate reference system                  |
| `transform`        | `rasterio.Affine` or `None`  | Pixel-to-CRS transform                       |
| `bounds`           | `BoundingBox`                | Dataset bounds                               |
| `resolution`       | `tuple[float, float]`        | Pixel resolution                             |
| `band_names`       | `Optional[list[str]]`        | Band names                                   |
| `band_wavelengths` | `Optional[list[float]]`      | Center wavelengths                           |
| `nodata`           | `Optional[float]`            | Missing-data fill value                      |
| `has_mask`         | `bool`                       | Whether any chunk stores a mask              |
| `has_residuals`    | `bool`                       | Whether any chunk stores residual correction |
| `meta`             | `dict`                       | Complete dataset metadata                    |
| `manifest`         | `Manifest`                   | Parsed chunk manifest                        |
| `container`        | `Container`                  | Underlying container object                  |

### `query()`

```python
dataset.query(
    *,
    points=None,
    bbox=None,
    time=None,
    bands=None,
    interpolate=False,
)
```

Unified point, time-series, and spatial-window query. It follows the same selector
and return-shape conventions as `GNDCCollection.query()`, allowing analysis code to
switch between one container and a collection without changing query names.

### `metrics()`

```python
dataset.metrics() -> Optional[dict]
```

Returns physical-unit quality metrics recorded at encode time. When present, the
result contains `unit`, `source`, and per-band `rmse`, `mae`, `max`, `n_valid`, and
possibly `psnr`.

### `read()`

```python
dataset.read(
    time: Union[int, str, datetime] = 0,
    *,
    window=None,
    bbox=None,
    rowcol=None,
    latlng=None,
    bands: Optional[list[int]] = None,
) -> numpy.ndarray
```

Reads a stored observation. A string or `datetime` must match a stored timestamp.
Exactly one spatial selector may be supplied.

| Selector | Format                              | Return shape         |
| -------- | ----------------------------------- | -------------------- |
| omitted  | full frame                          | `(H, W, C)`          |
| `window` | `(col_off, row_off, width, height)` | `(height, width, C)` |
| `bbox`   | `(min_x, min_y, max_x, max_y)`      | `(height, width, C)` |
| `rowcol` | `(row, col)`                        | `(C,)`               |
| `latlng` | `(longitude, latitude)`             | `(C,)`               |

```python
frame = dataset.read(time=0)
patch = dataset.read(time=0, window=(100, 200, 512, 512))
pixel = dataset.read(time=0, rowcol=(140, 200), bands=[0, 3])
```

### `interpolate()`

```python
dataset.interpolate(
    time: Union[int, float, str, datetime],
    *,
    method="hermite",
    window=None,
    bbox=None,
    rowcol=None,
    latlng=None,
    bands: Optional[list[int]] = None,
) -> numpy.ndarray
```

Reconstructs at continuous model time. A float is interpreted as normalized time in
`[0, 1]`; strings and datetimes may fall between stored observations. Spatial selector
and return-shape rules match `read()`.

Every query follows the requested curve, including integer frame indices and exact
acquisitions. Use `read()` to retain observed masks and residual corrections.
`hermite` (default) and `linear` interpolate XYT features before decoding. They
can fill masked pixels on acquisition days where valid neighbors bracket the gap.
`smooth` fits a local trend to decoded multiband samples (15-day scale, or 15
frames without timestamps), downweights isolated spikes and can move observed
values. It clamps outside each pixel's support and requires decoding the time
series for the requested area. Pixels with no valid samples remain missing.
Smooth uses samples with all bands valid, then selects the requested output bands.
The first query decodes the time stack. Subsequent dates can reuse cached tiles
(up to an estimated 512 MiB per open dataset). The default `native_wgpu` backend
uses the GPU for confidence weights and local fitting with CPU fallback.
Use `native_cpu` to force NumPy smoothing.

```python
with pygndc.open("series.gndc") as ds:
    observed = ds.read(3)
    filled = ds.interpolate(3)
    trend = ds.interpolate(3, method="smooth", window=(0, 0, 256, 256))
```

### `series()`

```python
dataset.series(
    *,
    rowcol=None,
    latlng=None,
    bands: Optional[list[int]] = None,
) -> numpy.ndarray
```

Returns all stored observations at one point with shape `(T, C)`. Exactly one of
`rowcol` and `latlng` is required.

### Vegetation indices

```python
dataset.ndvi(t=0, *, red_band=0, nir_band=1, window=None, bbox=None)
dataset.evi(t=0, *, blue_band=0, red_band=1, nir_band=2, window=None, bbox=None)
dataset.ndwi(t=0, *, green_band=0, nir_band=1, window=None, bbox=None)
dataset.ndmi(t=0, *, nir_band=0, swir_band=1, window=None, bbox=None)
```

Each method returns a float32 array for the requested area.

### `gradient()`

```python
dataset.gradient(
    t: Union[int, str, datetime] = 0,
    *,
    mode: str = "spatial",
    window=None,
    bbox=None,
)
```

Computes finite-difference gradients from reconstructed arrays. `mode="spatial"`
returns `(dx, dy)`; `"dx"`, `"dy"`, `"mag"`, `"spatial_mag"`, or `"temporal"`
returns one array.

### Export

```python
dataset.to_numpy(t=0, *, window=None, bbox=None, bands=None) -> numpy.ndarray
dataset.to_tif(path: str, t=0, *, out_dtype: str = "float32") -> None
dataset.to_tifs(
    output_dir: str,
    *,
    out_dtype: str = "float32",
    progress: bool = True,
    name_prefix: str = "Frame",
) -> None
dataset.to_xarray(times: Optional[list[int]] = None) -> xarray.Dataset
```

`to_xarray()` requires the optional xarray dependency.

### Lifecycle and summary

```python
dataset.info() -> str
dataset.close() -> None
```

`close()` releases chunk readers, GPU resources, and the underlying container.

## 4. `GNDCReader`

```python
from pygndc import GNDCReader

reader = GNDCReader(mode="native_wgpu")
```

The low-level reader loads one chunk directly. For multi-chunk containers, use
`pygndc.open()` unless direct access to a chunk model is required.

### Attributes

| Attribute       | Description                   |
| --------------- | ----------------------------- |
| `mode`          | Requested mode                |
| `backend`       | `native`                      |
| `device`        | `wgpu` or `cpu`               |
| `model`         | Loaded decoder implementation |
| `model_config`  | Chunk model configuration     |
| `dataset_meta`  | Chunk metadata                |
| `has_residuals` | Residual-track availability   |
| `quant_mode`    | Weight quantization mode      |

### Loading and reset

```python
reader.load(ndc_path: str) -> None
reader.load_chunk_bytes(chunk_bytes, dataset_meta, *, _prefetched_sections=None) -> None
reader.reset() -> None
```

`load()` loads the first chunk of a container. `load_chunk_bytes()` is used by the
dataset router and advanced applications.

### Reconstruction

```python
reader.reconstruct_single_frame(
    t_idx,
    band_idx=-1,
    chunk_size=2**18,
    apply_mask=True,
    add_residuals=True,
) -> numpy.ndarray

reader.reconstruct_window(
    t_idx=None,
    row_off=0,
    col_off=0,
    height=0,
    width=0,
    band_idx=-1,
    chunk_size=2**18,
    apply_mask=True,
    add_residuals=True,
    t_norm=None,
) -> numpy.ndarray

reader.reconstruct_pixel_series(
    row: int,
    col: int,
    chunk_size: int = 2**16,
    apply_mask: bool = True,
    add_residuals: bool = True,
) -> numpy.ndarray
```

`reconstruct_window()` accepts either a stored `t_idx` or continuous normalized
`t_norm`. A single-band request returns `(H, W)`; all bands return `(H, W, C)`.

### Mask and residual access

```python
reader.get_mask(t_idx: int) -> Optional[numpy.ndarray]
reader.get_mask_decimated(t_idx, row_indices, col_indices) -> numpy.ndarray
reader.get_pixel_mask_series(row: int, col: int) -> numpy.ndarray
reader.get_residual(t_idx: int) -> Optional[numpy.ndarray]
```

Mask arrays use `True` for masked/NoData pixels.

## 5. Encoder API

Encoder operations require a valid encoder license. Reader operations do not.
For an evaluation or commercial encoder license, contact `jianboqi@126.com`.

```python
from pygndc.encoder import (
    autocompress,
    estimate_config,
    compress,
    GNDCConfig,
    GNDCCompressor,
)
```

### `autocompress()`

```python
autocompress(
    input_path,
    output_path=None,
    *,
    gpu_mem_gb=None,
    dry_run=False,
    xy_tile_size=None,
    t_tile_size=None,
    block_size=None,
    ratio=0.05,
)
```

Probes an input, estimates model and chunk parameters, and writes a `.gndc` container.
When `dry_run=True`, prints the plan, skips training, and returns `None`.

### `estimate_config()`

```python
estimate_config(
    input_path,
    output_path=None,
    *,
    gpu_mem_gb=None,
    dataset_mode=None,
    layout=None,
    xy_tile_size=None,
    t_tile_size=None,
    block_size=None,
    ratio=0.05,
) -> GNDCConfig
```

Returns an editable configuration without training. `dataset_mode` and `layout` are
used for compound products such as dual-variable multiband archives.

Both planning functions take `ratio` as a fraction of raw sample bytes
(default `0.05`, equivalent to CLI `--ratio 5%`). Actual output size varies.
`xy_tile_size` counts pixels and `t_tile_size` counts frames. Use `None` for
automatic planning or `0` to disable tiling on that axis. `block_size` is
an integer edge length or a pair `(height, width)`. Pass these options
before planning so layer resolutions and slot budgets reflect the geometry.

### `compress()`

```python
compress(config: Union[GNDCConfig, str, Path]) -> str
```

Runs encoding strictly from a `GNDCConfig` or YAML file and returns the output path.

### `GNDCConfig`

```python
GNDCConfig(config_path=None)
GNDCConfig.from_yaml(path) -> GNDCConfig
GNDCConfig.from_dict(values: dict) -> GNDCConfig
```

Important fields include:

| Group    | Fields                                                                                         |
| -------- | ---------------------------------------------------------------------------------------------- |
| Input    | `input_folder`, `dataset_mode`, `layout`, `data_scale`, `input_valid_range`                    |
| Backend  | `train_mode`, `train_dtype`, `cords_norm_mode`                                                 |
| Training | `epochs`, `batch_size`, `lr`, `lr_hash`, `train_loss_type`                                     |
| Model    | `xy_*`, `xyt_*`, `decoder_hidden`, `n_hidden_layers`, `disable_temporal`                         |
| Sampling | `importance_sampling`, `imp_alpha`, `imp_warmup_frac`, `imp_refresh_epochs`                    |
| Chunking | `tiled_enabled`, `xy_tile_size`, `t_tile_size`, `tile_overlap`, `t_tile_overlap`, `block_size` |
| Output   | `output_model`, `quantization_bit`, `quantization_hybrid_ratio`, `mask_mode`, `save_residuals`, `residual_threshold`        |

`train_mode` accepts `native_wgpu` and `native_cpu`. Automatic planning selects
`native_wgpu`, `train_dtype="auto"`, MSE, `cords_norm_mode=3` and hybrid quantization.

### `GNDCCompressor`

```python
GNDCCompressor(
    train_dtype="auto",
    global_start_date=None,
    global_end_date=None,
    train_mode="native_wgpu",
)
```

Low-level encoder for applications that manage loading and training stages directly.

Primary methods:

```python
compressor.load_dataset_folder(...)
compressor.load_dataset_zarr(...)
compressor.load_dataset_zarr_streaming(...)
compressor.prepare_training_data_optimized(
    use_log=False,
    norm_mode=3,
    force_zero_training=False,
    block_size=(1, 1),
)
compressor.build_gndc_model(...)
compressor.fit(
    epochs=100,
    batch_size=2**19,
    lr=1e-2,
    lr_hash=None,
    loss_type="mse",
    importance_sampling=False,
    ...,
)
compressor.compute_residuals(threshold=0.005, batch_size=2**20)
compressor.compute_quality_metrics(n_frames=24, batch_size=2**20)
compressor.save_gndc(...)
compressor.save_chunk_blob(...)
```

Native training supports MSE and one Adam learning rate. `lr_hash` is accepted for
configuration compatibility and is normalized to `lr`.

## 6. Licensing API

```python
from pygndc.licensing import (
    fingerprint,
    request_payload,
    install_license,
    license_status,
    require_encoder_license,
)
```

| Function                                    | Description                                                  |
| ------------------------------------------- | ------------------------------------------------------------ |
| `fingerprint()`                             | Returns the current machine identifier                       |
| `request_payload()`                         | Builds the license-request dictionary                        |
| `install_license(source, destination=None)` | Installs a signed license file                               |
| `license_status()`                          | Returns a `LicenseStatus` record                             |
| `require_encoder_license()`                 | Raises `RuntimeError` unless encoder authorization is usable |

Encoding requires an authentic license for the current machine with the encoder
feature enabled and an expiry date that has not passed.

## 7. Standalone Analysis Functions

```python
from pygndc import (
    compute_ndvi,
    compute_evi,
    compute_ndwi,
    compute_ndmi,
    compute_temporal_gradient,
    compute_spatial_gradient,
)
```

| Function                                                  | Operation                            |
| --------------------------------------------------------- | ------------------------------------ |
| `compute_ndvi(red, nir)`                                  | `(nir - red) / (nir + red)`          |
| `compute_evi(blue, green, nir, g=2.5, c1=6, c2=7.5, l=1)` | Enhanced Vegetation Index            |
| `compute_ndwi(green, nir)`                                | Normalized Difference Water Index    |
| `compute_ndmi(nir, swir)`                                 | Normalized Difference Moisture Index |
| `compute_temporal_gradient(data)`                         | NumPy temporal gradient              |
| `compute_spatial_gradient(data)`                          | NumPy spatial gradients `(dx, dy)`   |

These functions operate on NumPy arrays and are independent of the neural decoder.

## 8. Exceptions

All package-specific exceptions inherit from `GNDCError`:

```text
ConfigError
DataLoadError
ModelError
CompressionError
DecompressionError
FileFormatError
DeviceError
CoordinateError
```

## 9. Viewer Command

```bash
pygndc viewer [--mode native_wgpu|native_cpu] [-i FILE.gndc]
```

Both `--mode` and `-i` are optional. Without `-i`, the command opens an empty viewer
and the user can select a container from **File > Open**. On Windows, the command
enables per-monitor DPI awareness before creating the Tk window.
