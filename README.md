# Cool Charts Project

This project has a notebook with three charts made with Plotly:

1. **Bubble chart:** life expectancy vs. money per person, with bubble size for population (Gapminder 2007).
2. **Funnel chart:** where customers drop off in an online store (made-up data).
3. **Candlestick chart:** Apple (AAPL) stock prices from Feb 2015 to Feb 2017.

## What You Need

- [uv](https://docs.astral.sh/uv/getting-started/installation/). It handles Python and the packages for you.
- Python 3.14 or newer. If you don't have it, uv will download it.
- Internet the first time, to download the packages. After that you don't need it, because the Apple data is saved in `data/aapl.csv` and Gapminder comes with Plotly.

## Setup

Open a terminal in this folder (`advanced-visualization/`) and run:

```bash
uv sync
```

This reads `pyproject.toml` and `uv.lock`, makes a `.venv/` folder, and installs the right versions of everything.

## How to Run the Notebook

**In VS Code (easiest)**

1. Go to File > Open Folder and open the `advanced-visualization` folder.
2. If VS Code asks, install the **Python** and **Jupyter** extensions.
3. Open `advanced_visualization.ipynb`.
4. Click **Select Kernel** in the top right, choose **Python Environments...**, and pick the `.venv` in this folder.
5. Click **Run All**.

**In your web browser**

```bash
uv run jupyter notebook advanced_visualization.ipynb
```

Then click Run > Run All Cells.

**From the terminal (runs it and saves the charts in the file)**

```bash
uv run jupyter nbconvert --to notebook --execute --inplace advanced_visualization.ipynb
```

## What's in the Folder

| File | What it is |
| --- | --- |
| `advanced_visualization.ipynb` | The notebook with the charts and my explanations |
| `data/aapl.csv` | Saved copy of the Apple stock data (from [plotly/datasets](https://github.com/plotly/datasets), `finance-charts-apple.csv`) |
| `pyproject.toml` | List of packages the project uses |
| `uv.lock` | The exact package versions, so it works the same on every computer |

## If Something Goes Wrong

- **Charts don't show up in VS Code:** make sure the kernel is the project's `.venv` and the Jupyter extension is installed.
- **`FileNotFoundError: data/aapl.csv`:** open the `advanced-visualization` folder itself, not the folder around it. The notebook looks for `data/aapl.csv` from where it is running.
- **Python 3.14 not found:** run `uv python install 3.14`.
- **Missing packages:** run `uv sync` again.

## Heads Up

- The funnel data is made up. It is not from a real company.
