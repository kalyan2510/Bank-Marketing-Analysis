# Bank Marketing Campaign & Customer Segmentation Analysis

## 1. Project Overview
This project explores the UCI Bank Marketing dataset to understand customer and campaign characteristics associated with subscribing to a bank term deposit.

## 2. Problem Statement
A Portuguese banking institution wants to improve the effectiveness of direct marketing campaigns promoting term deposits. This project uses exploratory data analysis (EDA) to identify patterns in customer demographics, contact channels, campaign activity and previous campaign outcomes.

## 3. Dataset
- Source: UCI Machine Learning Repository — Bank Marketing (Dataset ID 222)
- File used: `bank-full.csv`
- Records: 45,211
- Input attributes: 16
- Target: `y` (yes/no)
- Dataset page: https://archive.ics.uci.edu/dataset/222/bank+marketing
- DOI: https://doi.org/10.24432/C5K306
- License: CC BY 4.0

Download and place `bank-full.csv` inside `dataset/`. The notebook can also download and extract it automatically if internet access is available.

## 4. Project Structure
```text
Bank_Marketing_Analysis/
├── Bank_Marketing_Analysis.ipynb
├── dataset/
│   └── README.md
├── visualizations/
│   └── README.md
├── EDA_Report.pdf
├── Project_Presentation.pptx
├── requirements.txt
└── README.md
```

## 5. EDA Workflow
1. Data Understanding — dimensions, data types, descriptive statistics and data dictionary.
2. Data Cleaning — missing values, duplicates, data types, invalid values and documented cleaning decisions.
3. Exploratory Analysis — univariate, bivariate, multivariate, numerical, categorical, correlation and outlier analysis.
4. Data Visualisation — histograms, box plots, bar charts, count plots, scatter plots, correlation heatmap and additional charts.
5. Insights & Recommendations — evidence-based patterns, recommendations and limitations.

## 6. Visualization Checklist
- 3 histograms
- 3 box plots
- 3 bar charts
- 2 count plots
- 2 scatter plots
- 1 correlation heatmap
- 1 time-series chart where applicable (not applicable as a true date-based series in this legacy file; monthly category summary is provided)
- 2 additional meaningful visualizations

Every chart should be interpreted in the notebook: what it shows, why it was created and what insight it provides.

## 7. Installation
```bash
python -m pip install -r requirements.txt
```

## 8. Run the Notebook
```bash
jupyter notebook
```
Open `Bank_Marketing_Analysis.ipynb` and run all cells from top to bottom.

## 9. Important Interpretation Notes
- `unknown` is a recorded category in this dataset; do not automatically treat it as a blank.
- `pdays = -1` means the customer was not previously contacted.
- `duration` is measured after the call. It should not be used as a pre-call targeting feature.
- Associations in this observational dataset do not prove causation.
- The data is historical and reflects a Portuguese bank campaign context.

## 10. Dataset Citation
Moro, S., Rita, P., & Cortez, P. (2014). Bank Marketing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306
