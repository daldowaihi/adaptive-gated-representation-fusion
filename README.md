# Adaptive Gated Representation Fusion for Financial Time-Series Forecasting

ICS 701 Directed Research · Dalal Aldowaihi · KFUPM

[Read the paper](paper/ICS701.pdf) · [Open the executed notebook](Experiment_per_stock.ipynb) · [View aggregate results](results/) · [View all five figures](figures/)

Two representations were derived from the same 20 daily stock returns. A multilayer perceptron encoded 14 statistical features and a GRU processed the ordered sequence. Concatenation was compared with each branch. An adaptive scalar gate was compared with a jointly learned constant and with the same fitted network using its mean training weight during testing.

## Findings

Across 16,934 stock-days, the zero-return benchmark had the lowest overall error. GRU-only had the highest out-of-sample R² among trained models (−0.212%). None of the four paired tests detected a significant gain after Holm adjustment. The TASI extension was exploratory (two-sided p = 0.205). Results are retrospective because earlier specifications used overlapping dates.

![Annual forecast accuracy relative to the zero-return benchmark](figures/3_annual.png)

## Run in Google Colab

1. Download Experiment_per_stock.ipynb and open it in Google Colab. The notebook uses Colab Drive mounting and IPython source inspection. See environment.txt for the versions recorded by the first cell. requirements.txt lists dependencies without version pins.
2. Supply the authorised inputs described in [data/README.md](data/README.md). Use a separate Drive folder for a fresh run. Set PROJECT_DIR in the first code cell. The default is MyDrive/ICS701_data. Existing tables can be overwritten and matching checkpoints are resumed.
3. Run in order through Cell 41 for the main study. The Al Rajhi example generates reference files needed by subsequent checks. Retain those cells. Cell 33 trains or resumes the 71 stock-years. Reference tolerances may be sensitive to software versions.
4. Run the TASI section through Cell 52 for the exploratory extension. With only the stock file, skip the TASI section and the two following example plots. Resume at “Annual forecast accuracy”.
5. Generated files are written to stock_specific_results, tasi_gate_results and paper_figures inside PROJECT_DIR. Expected counts are 24,249 samples, 1,432 test dates, 508,020 neural forecasts including Frozen, 355 Gate fits and 84,670 matched TASI pairs.

## Reading the archive

The submitted notebook recorded 63 executed code cells. Its main loop resumed all 71 matching checkpoints. The extension trained 70 stock-years and verified the Al Rajhi 2021 reference. The notebook retains the original code. Selected outputs showing market observations have been cleared. The paper copy omits contact emails and a placeholder repository link.

The nine CSVs under results are transcribed programmatically from the displayed notebook tables at their printed precision. The by_year and by_stock files report out-of-sample R² in percent. Gate summary values are fractions. Errors use decimal returns. For comparisons, negative loss differences favour the first model. The four main tests use two-sided Diebold–Mariano tests with Newey–West lag 7 and Holm adjustment. The TASI test is separate.

Figures are extracted from the manuscript. The notebook generates a two-panel alternative to the annual chart. The stock heatmap is included as an image and its underlying rounded values appear in results/by_stock.csv. Individual forecasts, checkpoints and vendor inputs are excluded.
