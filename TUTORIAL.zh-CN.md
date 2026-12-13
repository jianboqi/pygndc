# GeoNDC 读取与分析教程

[English](TUTORIAL.md) | **简体中文**

本教程介绍如何安装 `pygndc`、读取影像、分析时间序列并导出结果。有关文件结构，请参阅 [v1.0 格式变更](FORMAT_v1_0.md)和 [v0.9 基础规范](FORMAT_SPECIFICATION.md)。

## 1. 安装

安装标准版。

```bash
pip install pygndc
```

预编译包支持 Python 3.10–3.13，适用于 Windows x86-64 和 Linux x86-64（glibc 2.28 或更新版本）。默认优先使用兼容的 GPU，没有可用 GPU 时自动使用 CPU。

免费版编码可用于非商业用途。读取和解码无需编码许可。如需商业授权，请联系 `jianboqi@126.com`。

安装可选的桌面查看器。

```bash
pip install "pygndc[viewer]"
```

## 2. 选择设备

默认的 `native_wgpu` 优先使用独立显卡。设置为 `native_cpu` 时仅使用 CPU。

首次打开影像前，可以列出可用的显卡并按名称选择。

```python
import pygndc

for adapter in pygndc.list_wgpu_adapters():
    print(adapter["index"], adapter["backend"], adapter["device_type"],
          adapter["preferred"], adapter["name"])

pygndc.set_wgpu_adapter("NVIDIA")
```

使用 `pygndc.set_wgpu_adapter(None)` 恢复默认选择。多张同型号显卡可按序号指定。

```python
pygndc.set_wgpu_adapter_index(3)
```

不同进程可分别设置 `PYGNDC_WGPU_ADAPTER_INDEX=0`、`1` 等。

## 3. 打开文件

推荐使用 `with`，以便在读取结束后及时释放资源。

```python
import pygndc

with pygndc.open("satellite.gndc") as dataset:
    print(dataset.info())
    frame = dataset.read(time=0)
```

如果只想使用 CPU，可以显式指定。

```python
with pygndc.open("satellite.gndc", mode="native_cpu") as dataset:
    frame = dataset.read(time=0)
```

整幅影像和分块文件的读取方式相同，指定区域和时间即可。

## 4. 查看元数据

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

如果文件包含质量统计，`metrics()` 会返回各波段的均方根误差、平均绝对误差、最大误差及峰值信噪比（PSNR）。

## 5. 读取数据

| 方法 | 时间选择 | 返回形状 |
|---|---|---|
| `read()` | 已存储的观测 | 区域 `(H, W, C)` 或单点 `(C,)` |
| `interpolate()` | 指定时刻的估算值 | 区域 `(H, W, C)` 或单点 `(C,)` |
| `series()` | 单点全部观测时刻 | `(T, C)` |

### 读取观测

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

`read()` 接收帧索引或精确时间戳，保留观测掩膜和残差修正。

### 估算观测之间的数值

```python
with pygndc.open("satellite.gndc") as dataset:
    observed = dataset.read(0)
    filled = dataset.interpolate(0)
    linear = dataset.interpolate(0.5, method="linear")
    trend = dataset.interpolate("2024-06-15", method="smooth", rowcol=(140, 200))
```

整数表示帧索引，`[0, 1]` 之间的浮点数表示归一化时间。只给出日期时，若当天有多次观测，会选取第一次。即使查询时间恰好是观测时刻，`interpolate()` 也会按指定曲线估算。要查看已存储的观测，请使用 `read()`。

| 方法 | 特点 |
|---|---|
| `hermite`（默认） | 使用最多四个有效日期拟合三次曲线。只有两个日期时与 Linear 相同。 |
| `linear` | 使用前后两个有效观测。两次观测间的反射率仍可能呈非线性变化。 |
| `smooth` | 能减弱孤立峰值的影响，也可能削弱真实突变。 |

使用 Linear 和 Hermite 时，如果像元在当前时间段及重叠区内的前后都有有效观测，就可以填补观测日的缺失值。超出观测时间范围的估算需谨慎使用。

Smooth 使用所有波段均有效的日期。超出观测范围时返回最近端点的估算值。没有任何有效观测的像元仍为缺失。交互查询建议从单点或小窗口开始。

### 提取单点时间序列

```python
with pygndc.open("satellite.gndc") as dataset:
    series = dataset.series(rowcol=(140, 200))
    selected = dataset.series(latlng=(116.5, 39.9), bands=[0, 3])
```

读取大幅影像时，可以只查询所需窗口以减少内存占用。

## 6. 分析工具

计算植被指数时可以用 `window` 或 `bbox` 指定范围。

```python
with pygndc.open("satellite.gndc") as dataset:
    ndvi = dataset.ndvi(t=0, red_band=2, nir_band=3)
    evi = dataset.evi(t=0, blue_band=0, red_band=2, nir_band=3)
    ndwi = dataset.ndwi(t=0, green_band=1, nir_band=3)
    ndmi = dataset.ndmi(t=0, nir_band=3, swir_band=4)
```

计算重建影像的空间梯度。

```python
dx, dy = dataset.gradient(t=0, mode="spatial")
magnitude = dataset.gradient(t=0, mode="mag")
```

也可以直接使用 NumPy 数组进行分析。

```python
from pygndc import compute_ndvi, compute_evi, compute_ndwi, compute_ndmi

ndvi = compute_ndvi(red, nir)
```

## 7. 导出

```python
with pygndc.open("satellite.gndc") as dataset:
    array = dataset.to_numpy(t=0, window=(0, 0, 512, 512))
    dataset.to_tif("frame.tif", t=0)
    dataset.to_tifs("frames/", name_prefix="MODIS")
```

如需与 xarray 配合使用，先安装依赖，再读取数据。

```bash
pip install "pygndc[xarray]"
```

```python
with pygndc.open("satellite.gndc") as dataset:
    xds = dataset.to_xarray(times=[0, 5, 10])
```

## 8. 桌面查看器

```bash
pip install "pygndc[viewer]"
pygndc viewer
pygndc viewer -i satellite.gndc
```

运行 `pygndc viewer` 打开查看器。可以先通过 **Tools > WGPU Adapter** 选择显卡，再打开文件。使用 `-i` 可以在启动时直接打开指定文件。

## 9. 命令行示例

不指定日期时，`decompress` 将观测帧导出为 GeoTIFF。指定 `--timestamp` 时输出 NumPy 数组，指定日期范围时输出 GeoTIFF。两种日期查询都会执行插值，包含观测日期。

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

## 10. 直接读取单个分块

`GNDCReader` 可以直接加载一个分块。读取包含多个分块的文件时，建议使用 `pygndc.open()`。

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
