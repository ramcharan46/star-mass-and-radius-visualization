# Star Mass and Radius Visualization — PRO-C132

Builds a Plotly scatter plot of mass versus radius, using gravity to size the markers.

## Setup and usage

Use Python 3 and run commands from the repository root. A virtual environment keeps the project dependencies isolated.

Keep the bundled `final.csv` beside the script. The data loader reads mass, radius and gravity by column position.

```sh
python -m pip install plotly
python data_visualizaiton.py
```

## Repository contents

- [data_visualizaiton.py](data_visualizaiton.py)
- [final.csv](final.csv)
