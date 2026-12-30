# Product Experimentation and Causal Impact Workbench

A small starter project for checking experiment data, estimating a conversion-rate difference, and showing the result in Streamlit.

## Built with

- Python
- Pandas
- SciPy
- Statsmodels
- DuckDB
- Streamlit
- Plotly

## Dataset

**[Criteo Uplift Prediction Dataset](https://ailab.criteo.com/criteo-uplift-prediction-dataset/)**

- **Source:** Criteo AI Lab
- **Size:** About 13.9 million rows; compressed download is roughly 1 GB. Tabular text data with treatment, exposure, conversion, and feature columns.
- **Format:** Delimited text (CSV-like)
- **Good for:** Large-scale uplift and treatment-effect analysis; practicing data-quality checks, subgroup effects, and scalable pipelines. The treatment and outcome fields make it relevant to experimentation workflows.
- **Limits:** A first end-to-end A/B test project on a laptop; the dataset is large, and its advertising outcomes and design do not represent every product experiment.
- **Watch out for:** Treating the logged exposure or conversion fields as interchangeable, or ignoring the dataset’s treatment assignment and exposure structure when defining the analysis population.

## 1. Set up Python

Use Python 3.10 or newer. From this folder, create and activate a virtual environment, then install the project packages:

```bash
python -m venv .venv
# macOS or Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## 2. Get the data

Download the Criteo Uplift Prediction Dataset from https://ailab.criteo.com/criteo-uplift-prediction-dataset/ and place the extracted text/CSV-like file in `data/raw/`. The dataset is large, so it is intentionally not included here.

Check the downloaded file's delimiter and actual header before using it. The starter expects `treatment`, `conversion`, and `visit` columns; do not rename columns unless you have verified what they represent. If the file is tab-delimited, pass that delimiter when reading it or adjust the reader accordingly.

## 3. Run the app and tests

```bash
streamlit run app.py
pytest
```

In the app, enter the data file path relative to this project, such as `data/raw/criteo.csv`. The app reports a treatment-minus-control difference in conversion rate with a 95% confidence interval. It also checks basic group sizes and outcome values.

## What this starter does not claim

This first version uses a simple difference in proportions. It does not adjust for the dataset's features, prove randomization was successful, or calculate power yet. The Criteo uplift dataset is designed for uplift research; confirm its design before treating a result as a randomized A/B test. The conversion comparison uses all assigned rows, not only rows with `visit = 1`, because filtering on exposure can bias a causal comparison. Statistical significance alone does not establish practical value.

## Project structure

```text
├── data/
│   └── raw/
├── notebooks/
│   ├── 01_explore.ipynb
│   └── criteo_exploration.ipynb
├── reports/
├── src/
│   └── workbench.py
├── tests/
│   └── test_workbench.py
├── .gitignore
├── app.py
├── README.md
└── requirements.txt
```

## Progress

- [ ] **Set Up Files**: Create one project layout for the dataset, analysis code, tests, reports, and Streamlit app.
- [ ] **Load the Dataset**: Read the delimited dataset with Pandas, document its columns, and use DuckDB for repeatable data queries.
- [ ] **Check Data Quality**: Explore the data and check missing values, types, treatment assignment, outcome metrics, and group balance; record any limitations.
- [ ] **Check Randomization**: Test whether groups are comparable on available pre-treatment characteristics and flag imbalances or metric-quality concerns.
- [ ] **Measure Treatment Effects**: Estimate treatment effects for suitable outcomes with confidence intervals, using appropriate statistical methods and clearly stating assumptions.
- [ ] **Plan Experiment Power**: Calculate statistical power or required sample size for a chosen baseline rate, effect size, significance level, and power target.
- [ ] **Test the Analysis**: Add tests for data handling and statistical calculations, and verify that fixed inputs produce reproducible results.
- [ ] **Build the Dashboard**: Create a Streamlit interface with Plotly charts for group comparisons, effect estimates, uncertainty, power, and data-quality warnings.
- [ ] **Write the Decision Report**: Generate a concise report that separates statistical significance from practical impact, summarizes uncertainty and caveats, and supports a clear decision.
