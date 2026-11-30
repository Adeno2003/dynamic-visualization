# Car Fuel Economy — Data Visualization Project

An analysis of 234 vehicle observations using Pandas, Matplotlib, and Seaborn.

## Dataset
Source: https://github.com/has2k1/plotnine/blob/main/plotnine/data/mpg.csv

Included raw file: `mpg.csv`.

## Contents
- `pyproject.toml` — uv project and dependencies
- `uv.lock` — reproducible dependency lockfile (created with `uv lock`)
- `mpg.csv` — raw data
- `data_visualization_project.ipynb` — dataset profile, four labeled charts, and written analysis

## Plots
1. Line: highway MPG versus ordered engine-displacement bins
2. Bar: average highway MPG by car class
3. Heatmap: annotated Pearson correlation matrix
4. Scatter: engine displacement versus highway MPG, colored by class

## Run
```bash
uv sync
uv run jupyter notebook
```

Open `data_visualization_project.ipynb` and run all cells.

The charts show associations, not causal effects.
