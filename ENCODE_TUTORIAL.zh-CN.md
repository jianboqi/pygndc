# GeoNDC 编码器使用教程

[English](ENCODE_TUTORIAL.md) | **简体中文**

使用 `pygndc` 可以将单幅 GeoTIFF 或按日期排列的一组影像压缩为 `.gndc` 文件。
读取、插值和查看影像无需编码许可。非商业用户可以直接使用免费版编码。

预编译包支持 Python 3.10–3.13，平台为 Windows x86-64 和 Linux x86-64
（glibc 2.28 或更新版本）。

```bash
pygndc compress -i input.tif -o output.gndc
```

需要调整参数时，先导出 YAML，再按配置执行：

```bash
pygndc autoparam -i input.tif -o config.yaml
pygndc compress -c config.yaml
```

默认情况下，目标文件大小为未压缩数据量的 5%。下面的示例将目标改为 2%，并将预测块设为 2 行 3 列。

```bash
pygndc compress -i series/ -o series.gndc --ratio 2% --block-size 2 3
pygndc autoparam -i series/ -o series.yaml --ratio 2% --block-size 2 3
pygndc compress -c series.yaml
```

`--ratio` 以未压缩的像素数据量为基准，实际文件大小会随图像内容、掩膜和残差设置变化。
`--block-size` 接收一个正整数或两个正整数（高、宽）。初次使用时可以省略。

## 1. 选择编码设备

默认优先使用独立显卡。如果没有兼容的 GPU，程序会自动使用 CPU。
如需指定设备，可在 `autoparam` 生成的 YAML 中修改 `train.mode`。

| 设置 | 用途 |
|---|---|
| `native_wgpu` | 自动选择可用的 GPU（默认） |
| `native_cpu` | 仅使用 CPU |

## 2. 安装

### 2.1 标准安装

```bash
pip install pygndc
```

安装本地 wheel：

```bash
pip install pygndc-1.0.16-cp312-cp312-win_amd64.whl
```

安装可选的桌面查看器：

```bash
pip install "pygndc[viewer]"
```

使用本地 wheel 时：

```bash
pip install "pygndc-1.0.16-cp312-cp312-win_amd64.whl[viewer]"
```

以上 wheel 文件适用于 Windows x86-64 和 Python 3.12；其他版本应选择对应的文件。

验证安装：

```bash
python -c "import pygndc; print(pygndc.__version__)"
```

## 3. 编码器授权

免费版（Community）可用于非商业用途，无需安装授权文件。运行 `pygndc license status` 可查看当前模式。

如需申请商业授权，请联系 `jianboqi@126.com`。

生成授权请求：

```bash
pygndc license fingerprint
pygndc license request -o request.json
```

收到 `license.dat` 后安装：

```bash
pygndc license install license.dat
pygndc license status
```

默认授权路径：

```text
Windows: %USERPROFILE%\.geondc\license.dat
Linux/macOS: ~/.geondc/license.dat
```

也可以通过 `PYGNDC_LICENSE_FILE` 指定授权文件位置。

## 4. WGPU 设备选择

在首次打开文件或开始编码前，可以先列出可用的显卡，再按名称选择设备。

```python
import pygndc

for adapter in pygndc.list_wgpu_adapters():
    print(adapter["index"], adapter["preferred"], adapter["backend"],
          adapter["device_type"], adapter["name"])

pygndc.set_wgpu_adapter("NVIDIA")
```

参数是大小写不敏感的名称子串，也可以使用 `"RTX 4080"`、
`"Vulkan: NVIDIA"` 等更具体的值。恢复默认策略：

```python
pygndc.set_wgpu_adapter(None)
```

多张同型号显卡应使用 `pygndc.set_wgpu_adapter_index(index)` 精确选择物理卡，
其中 `index` 来自 `list_wgpu_adapters()`。多进程任务也可以分别设置
`PYGNDC_WGPU_ADAPTER_INDEX=0`、`1` 等。

## 5. 命令行编码

### 5.1 自动编码

单幅影像：

```bash
pygndc compress -i input.tif -o output.gndc
```

单幅影像的文件名可以不含日期。压缩时间序列时，每个文件名都要包含有效日期，例如
`S2_20240101.tif` 或 `S2_2024-01-01.tif`。同一天有多次观测时，请在文件名中写明不同的采集时间，例如
`S2_D20240101T103000_B02.tif` 和 `S2_D20240101T143000_B02.tif`。
哨兵 2 文件名中出现多个 `YYYYMMDDTHHMMSS` 时间戳时，取第一个。
程序会按采集时间排序。日期缺失、日期无效或时间戳重复时，程序会在训练前停止并列出相关文件。

```bash
pygndc compress -i series/ -o output.gndc
```

大量 GeoTIFF 需要反复训练时，可以先转换成 mmap 友好的 NPY 数据集：

```bash
pygndc tif2npy series/ series_npy/
```

转换结果为一个帧对应一个同名 HWC `.npy` 文件，并包含公共的
`metadata.json`。转换保留原始 dtype 和像素值，同时记录 CRS、仿射变换、
nodata、日期顺序和波段名称。已有且尺寸、dtype 匹配的 NPY 默认跳过；强制重建：

```bash
pygndc tif2npy series/ series_npy/ --overwrite
```

NPY 输入通过配置驱动编码：

```yaml
paths:
  input_path: series_npy/
  output_model: output.gndc

data:
  dataset_mode: npy
  data_scale: 0.0001
  input_valid_range: [0.0, 1.0]
```

`tif2npy` 不执行数值缩放。`data_scale` 和有效值范围仍在编码时应用，空间及时间
分块参数与 TIF 输入完全相同。

仅显示自动规划结果：

```bash
pygndc autocompress input.tif --dry-run
```

可直接覆盖的结构参数：

```bash
pygndc compress -i input.tif -o output.gndc --block-size 3
pygndc compress -i input.tif -o output.gndc --xy-tile-size 1800
pygndc compress -i series/ -o output.gndc --t-tile-size 120
```

### 5.2 配置驱动编码

```bash
pygndc autoparam -i input.tif -o config.yaml
pygndc compress -c config.yaml
```

输入、输出路径可在命令行覆盖：

```bash
pygndc compress -c config.yaml -i other.tif -o other.gndc
```

#### 调整配置

- 修改压缩比例时，重新运行 `autoparam` 并指定 `--ratio`。命令行使用 `5%`，Python 使用 `ratio=0.05`。
- 更换输入或调整预测块大小后，建议重新生成配置。
- 修改已有配置时，先检查输入路径、波段数、缩放系数和有效范围。下例假设输入包含 10 个波段，像素值已在 0 到 1 之间。

```yaml
data:
  n_bands: 10
  data_scale: 1.0
  input_valid_range: [0.0, 1.0]

train:
  mode: native_wgpu
  block_size: [1, 1]
```

### 5.3 分块与误差设置

空间分块和时间分段的结果保存在同一个 `.gndc` 文件中。读取时只需指定区域和日期。

| YAML 参数 | 用途 |
|---|---|
| `tiled.xy_tile_size` | 空间分块的边长，单位为像素 |
| `tiled.t_tile_size` | 每个时间段的帧数 |
| `tiled.overlap` | 相邻空间分块的重叠宽度，单位为像素 |
| `tiled.t_overlap` | 相邻时间段的重叠帧数 |

如需分别设置各波段的误差阈值，请按波段顺序填写。例如，以下配置将 LAI 和 FPAR 的阈值分别设为 0.5 和 0.1。

```yaml
output:
  save_residuals: true
  residual_threshold: [0.5, 0.1]
```

### 5.4 HiGLASS LAI/FPAR

对于以下目录布局：

```text
ROOT/LAI/n042e117/*.tif
ROOT/FPAR/n042e117/*.tif
```

可以使用简化配置：

```yaml
data:
  dataset_mode: higlass_lai_fpar
  tile_name: n042e117
  n_bands: 2
  data_scale: [0.1, 0.004]
  input_valid_range: [0, 10]
```

pygndc 会按共同年份配对 LAI/FPAR 文件，并分别应用 scale 和 nodata。也可以使用
`dual_var_multiband` 加显式 `layout` 描述任意复合产品。

## 6. Python 编码 API

推荐入口：

```python
from pygndc.encoder import autocompress, estimate_config, compress
```

直接编码：

```python
autocompress("input.tif", "output.gndc")
```

先估参再修改：

```python
cfg = estimate_config("input.tif", "output.gndc", ratio=0.05,
                      block_size=(3, 3))
cfg.train_mode = "native_wgpu"
cfg.epochs = 60
cfg.save_residuals = True
compress(cfg)
```

按 YAML 编码：

```python
compress("config.yaml")
```

## 7. 大幅影像与长时间序列

### 控制内存和显存用量

- 空间范围大时，先设置 `--xy-tile-size 1024`。若内存仍不足，可继续减小边长。分块越小，通常需要训练和保存的模型越多。
- 时间序列很长时，使用 `--t-tile-size` 按帧分段。使用 Linear 或 Hermite 填补缺口时，分段边界附近可用的观测可能减少。可在配置中增加 `tiled.t_overlap`，让相邻分段共享部分观测。

### 评估压缩效果

建议先选一块包含典型地物和缺失区域的样本，使用相同输入比较不同的 `--ratio`。记录文件大小和总耗时，再用 `read()` 检查有效观测像元的重建误差。用 `interpolate()` 查看缺失日期时，请将估算结果与实测值区分开。

## 8. 解码与 Viewer

读取整帧或指定窗口：

```python
import pygndc

with pygndc.open("output.gndc") as dataset:
    frame = dataset.read(time=0)
    patch = dataset.read(time=0, window=(0, 0, 512, 512))
```

对于时间序列，`read(0)` 保留第 0 帧的掩膜和残差修正。`interpolate(0)` 会估算同一天的像元值，可用于填补缺口。整数表示帧索引，浮点数表示归一化时间。

```python
with pygndc.open("series.gndc") as dataset:
    observed = dataset.read(0, rowcol=(0, 0))
    filled = dataset.interpolate(0, rowcol=(0, 0))
    linear = dataset.interpolate(0.5, method="linear", rowcol=(0, 0))
    trend = dataset.interpolate(0.5, method="smooth", rowcol=(0, 0))
```

默认的 `hermite` 适合查看连续变化，`linear` 适合查看相邻观测之间的过渡。`smooth` 可以减弱异常值的影响，也可能削弱真实突变。首次查询会读取所选区域的时间序列，建议先在小窗口试用。

显式选择后端：

```python
with pygndc.open("output.gndc", mode="native_cpu") as dataset:
    frame = dataset.read(time=0)
```

命令行：

```bash
pygndc decompress -i output.gndc -o output_dir --mode native_wgpu
pygndc viewer
pygndc viewer -i output.gndc
```

不带 `-i` 时打开空 viewer，再通过 **File > Open** 选择文件；带 `-i` 时会在窗口
启动后自动打开指定容器。

## 9. 常见问题

### 没有 NVIDIA GPU 能否编码？

可以。使用 `native_wgpu` 可覆盖 Vulkan、DX12 或 Metal 可见的 GPU；没有可用 GPU 时
会回退 CPU。也可以在 YAML 中设置 `mode: native_cpu`。

### WGPU 选择了集成显卡怎么办？

在首次打开文件或开始编码前执行 `pygndc.set_wgpu_adapter("NVIDIA")`、
`pygndc.set_wgpu_adapter("AMD")` 或更具体的显卡名称。
多张同型号显卡使用 `pygndc.set_wgpu_adapter_index(index)`。

### Viewer 提示缺少 matplotlib 或 Pillow

安装查看器依赖：

```bash
pip install "pygndc[viewer]"
```

### 如何选择 block size？

建议先使用默认值 `[1, 1]`。如需尝试其他设置，可以在同一块样区分别使用
`--block-size 2` 和 `--block-size 3`，比较编码耗时、文件大小和影像细节。
