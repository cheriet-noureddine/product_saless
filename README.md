<p align="center"><img src="docs/banner.svg" alt="sales-etl-analysis" width="100%"></p>

# sales-etl-analysis

A small ETL and analysis pipeline on twelve months of sales for four products, written in **Python** with **pandas**, **matplotlib** and **seaborn**.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cheriet-noureddine/sales-etl-analysis/blob/main/ProjectPython.ipynb)

## Pipeline

1. **Extract**: builds the monthly calendar for 2025
2. **Transform**: generates sample sales for products A to D, then computes totals, averages, month-over-month growth, quarter, and the best and weakest product per month
3. **Analyse**: quarterly averages and totals
4. **Visualise and report**: four charts and written insights

Intermediate and final tables are saved in `data/` (`initial.csv`, `final.csv`, `output.csv`, `insights.csv`).

## Visuals

| Box plot | Heatmap |
|---|---|
| ![Box plot](viz_boxplot.png) | ![Heatmap](viz_heatmap.png) |
| **Trend line** | **Stacked chart** |
| ![Line chart](viz_line.png) | ![Stacked chart](viz_stacked.png) |

## Run it

Open `ProjectPython.ipynb` in Colab (badge above) or Jupyter. The notebook writes `utils.py`, then runs the pipeline.

```bash
pip install pandas numpy matplotlib seaborn
```

## Author

**Noureddine Cheriet**, AI master's student and AI mentor/instructor in Algiers.
[GitHub](https://github.com/cheriet-noureddine) · [LinkedIn](https://www.linkedin.com/in/c-noureddine-184968311/)
