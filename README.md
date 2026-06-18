# ml42sroqp-data

MATPOWER case files used by [ml42sroqp](https://github.com/ML42SROQP/ml42sroqp).

These are the standard benchmark networks exercised by the experiments and tests:

| file | network |
|------|---------|
| `case6ww.m`  | 6-bus Wood & Wollenberg |
| `case9.m`    | 9-bus (WSCC) |
| `case30.m`   | IEEE 30-bus |
| `case57.m`   | IEEE 57-bus |
| `case118.m`  | IEEE 118-bus |

## Usage

Point the package at this checkout:

```bash
git clone https://github.com/ML42SROQP/ml42sroqp-data.git
export ML42SROQP_DATA_DIR="$PWD/ml42sroqp-data"
ml42sroqp info --case case9
```

## Provenance and license

The case files are taken verbatim from [MATPOWER](https://matpower.org) 5.0b1 and
are redistributed under the GNU General Public License v3; see [LICENSE](LICENSE)
and [COPYING](COPYING). They are unchanged from the original distribution.
