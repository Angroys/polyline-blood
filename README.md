# polyline-blood: a port of the Python library polyline in Blood

polyline-blood is an independent port of part of the Python library [polyline](https://github.com/frederickjansen/polyline) 2.0.5 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: Google's compact text for a route. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/geo.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`encode` and `decode`, with `precision` and `geojson`

**Limits:** Precision from 0 to 15, ASCII text, and numbers that fit in 64 bits. Very large whole numbers are rounded to a float first.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/polyline-blood.git
cd polyline-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("polyline")
```

## Tests

3 tests in Blood, and 948 cases with the same result as the original. The port refused 18 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Encode a route of 1,000 points | 1.73 | 0.167 | 10 times faster |
| Decode a route of 1,000 points | 1.1 | 0.0669 | 16 times faster |
| Encode 2 points | 0.00502 | 0.00416 | 1.2 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can polyline-blood replace the Python library polyline?

Only for the part it covers: `encode` and `decode`, with `precision` and `geojson`. Precision from 0 to 15, ASCII text, and numbers that fit in 64 bits. Very large whole numbers are rounded to a float first. For input it does not cover it stops with an error. You build it yourself, and importing polyline still loads the original.

### Is polyline-blood faster than polyline?

In the main task (Encode a route of 1,000 points) this project measured 1.73 ms for the original and 0.167 ms for the Blood version, which is 10 times faster. No measured task was slower.

### Does polyline-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
