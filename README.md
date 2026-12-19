# python-2-datatable

Data tables: pandas DataFrames from CSV files, and matplotlib plots of life expectancy, population and GDP.

Part 2 of five small Python modules. Docs for all five, with every recorded output and plot, and a browser runner for the pure-Python exercises: https://mlrcbsousa.github.io/python-0-starting/

## Run

```sh
pip install -r requirements.txt   # pandas, matplotlib
(cd ex00 && python tester.py)
python tests/run.py               # every case below, compared with tests/out/
python tests/run.py --update      # record new outputs
flake8 .
```

Python 3.10 (`.python-version`); CI runs the cases and flake8 on every push.

## Cases

| Exercise | Command | What it shows |
| --- | --- | --- |
| `ex00` | `python tester.py` | a CSV loaded into a pandas DataFrame, and bad paths |
| `ex01` | `python aff_life.py` | life expectancy in Belgium from 1800 to 2100 |
| `ex02` | `python aff_pop.py` | Belgium and France population, parsed from "11.4M"-style values |
| `ex03` | `python projection_life.py` | GDP against life expectancy for every country in 1900 |

Outputs are in `tests/out/`; plots that `plt.show()` would open are saved to `tests/out/figures/`.

Personal learning project.
