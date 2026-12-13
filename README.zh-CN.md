# pygndc

[English](README.md) | **简体中文**

**GeoNDC（Geographic Neural Data Cube）** 提供 Python 工具和公开的文件格式规范，用于压缩和查询地理空间时间序列。

<img width="286" height="320" alt="GeoNDC" src="assets/logo.png" />

## GeoNDC 能做什么？

你可以将一幅 GeoTIFF 或一组已对齐的时序影像压缩成一个 `.gndc` 文件。无需解压整个文件，就能读取单个像元、一块区域、某一天的影像或一段时间序列。

免费版可用于非商业用途。读取和解码无需编码许可。

## 快速开始

运行 `python -m pip install -U pygndc` 从 PyPI 安装最新版。如果已下载 wheel，请选择与操作系统和 Python 版本匹配的文件。以下示例适用于 Windows x64 和 Python 3.12。

```bash
python -m pip install ./pygndc-1.0.16-cp312-cp312-win_amd64.whl
pygndc --version
```

### 压缩时间序列

将按日期命名且已对齐的 GeoTIFF 放入 `series/` 目录，然后选择以下任一方式压缩。

```bash
# 按默认比例压缩
pygndc compress -i series/ -o series.gndc

# 将目标大小调整为 2%
pygndc compress -i series/ -o compact.gndc --ratio 2%

# 生成配置文件，修改后再压缩
pygndc autoparam -i series/ -o series.yaml --ratio 5% --block-size 1
pygndc compress -c series.yaml -o tuned.gndc
```

默认目标大小为未压缩像素数据量的 5%。掩膜、量化、残差和文件结构都会影响实际大小。
`--xy-tile-size` 设置空间分块边长，`--t-tile-size` 设置每段的帧数，`--block-size` 设置预测块的大小。

### 读取观测与估算时间序列

```python
import pygndc

with pygndc.open("series.gndc") as ds:
    observed = ds.read(0)
    filled = ds.interpolate(0)
    linear = ds.interpolate(0.5, method="linear")
    smooth = ds.interpolate(0.5, method="smooth", rowcol=(0, 0))
```

`read()` 保留观测掩膜和残差修正。`interpolate()` 即使收到观测日期也会按所选方法估算数值。整数表示帧索引，`0.5` 等浮点数表示归一化时间。
默认方法为 Hermite。Linear 适合查看相邻观测之间的过渡。Smooth 能减弱异常值的影响，也可能削弱真实的突变。

## 文档

- [更新日志](CHANGELOG.md)
- [v1.0 格式变更](FORMAT_v1_0.md)与 [v0.9 基础规范](FORMAT_SPECIFICATION.md)
- [读取和分析教程](TUTORIAL.zh-CN.md)
- [编码教程](ENCODE_TUTORIAL.zh-CN.md)
- [Python API 参考](API_REFERENCE.md)（英文）

## 许可

本仓库发布 GeoNDC 格式规范和使用文档。`pygndc` 以专有二进制软件分发。公开的格式规范不包含软件源码授权。详见[许可说明](LICENSE.md)。

## 在线查看与示例数据

- [在线查看器](https://www.geondc.org/viewer/)
- [示例数据集](https://huggingface.co/datasets/geondc/geondc-data)

## 引用

```bibtex
@misc{qi2026geondcqueryableneuraldata,
  title={GeoNDC: A Queryable Neural Data Cube for Planetary-Scale Earth Observation},
  author={Jianbo Qi and Mengyao Li and Baogui Jiang and Yidan Chen and Qiao Wang},
  year={2026},
  eprint={2603.25037},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2603.25037},
}
```

## 联系方式

- 作者 Jianbo Qi
- 邮箱 jianboqi@126.com
- [官方网站](https://www.geondc.org/)
- [问题反馈](https://github.com/jianboqi/pygndc/issues)
