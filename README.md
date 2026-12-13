# pygndc

**Geographic Neural Data Cube (GeoNDC)** is a binary Python SDK and an openly
documented file format for compressed, queryable geospatial time-series data.

<img width="286" height="320" alt="GeoNDC" src="assets/logo.png" />

## What is GeoNDC?

GeoNDC compresses a GeoTIFF or a time series of aligned images into a
`.gndc` file. Read a pixel, window, frame or time series without unpacking
the entire archive. The native CPU and WGPU backends support the same files.
Reading does not require an encoder license. Compression requires a valid
encoder license.

## Quick start for 1.0.16

Use `python -m pip install -U pygndc` for the latest release on PyPI.
For a local build, choose the wheel matching your Python version and platform.
For example, on Windows x64 with CPython 3.12, run this in the wheel directory.

```bash
python -m pip install ./pygndc-1.0.16-cp312-cp312-win_amd64.whl
pygndc --version
```

### Compress a time series

With an encoder license, use the first command for automatic planning.
The second example requests a smaller model. For detailed control, generate
the YAML, edit it, then run the last command.

```bash
pygndc compress -i series/ -o series.gndc
pygndc compress -i series/ -o compact.gndc --ratio 2%
pygndc autoparam -i series/ -o series.yaml --ratio 5% --xy-tile-size 1024 --block-size 1
pygndc compress -c series.yaml -o tuned.gndc
```

The planner targets 5% of the uncompressed sample bytes by default.
Masks, quantization, residuals and container overhead affect the final size.
`--xy-tile-size` and `--t-tile-size` split the input into spatial and temporal
chunks. `--block-size` controls how many pixels a single model prediction covers.

### Read observations or evaluate a curve

```python
import pygndc

with pygndc.open("series.gndc") as ds:
    observed = ds.read(0)
    filled = ds.interpolate(0)
    linear = ds.interpolate(0.5, method="linear")
    smooth = ds.interpolate(0.5, method="smooth", rowcol=(0, 0))
```

**Changed in 1.0.16.** Use `read()` for the stored mask and residual corrections.
`interpolate()` always evaluates the selected curve, even on acquisition dates.
Integers select frames. Floats such as `0.5` select normalized time.
Hermite is the default. Linear and Hermite interpolate features before decoding.
Smooth fits a trend to decoded observations and may suppress real rapid changes
as well as outliers. Existing v0.9 and v1.0 files remain readable.

## Documentation

- [Release notes](CHANGELOG.md)
- [Format v1.0 changes](FORMAT_v1_0.md) and [v0.9 base specification](FORMAT_SPECIFICATION.md)
- [Reader and analysis tutorial](TUTORIAL.md) — task-oriented installation,
  reading, analysis, export, and CLI examples
- [Encoder usage guide](ENCODE_TUTORIAL.md) — licensed encoding workflows and
  configuration examples
- [Python API reference](API_REFERENCE.md) — concise function, class, parameter,
  and return-value reference

## Source and distribution model

This repository publishes the GeoNDC format specification and user
documentation. It does not contain the implementation source code.

The `pygndc` wheel is distributed as proprietary binary software. Publishing
the format specification does not place the binary SDK or its implementation
under an open-source license.

See [LICENSE.md](LICENSE.md) for the documentation and software notices.

## Online viewer and sample data

- [Web viewer](https://www.geondc.org/viewer/)
- [Sample datasets](https://huggingface.co/datasets/geondc/geondc-data)

## Citation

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

## Contact

- Author: Jianbo Qi
- Email: jianboqi@126.com
- Website: [geondc.org](https://www.geondc.org/)
- Issues: [GitHub Issues](https://github.com/jianboqi/pygndc/issues)
