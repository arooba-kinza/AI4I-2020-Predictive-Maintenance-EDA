# Industrial Machine Predictive Maintenance — Exploratory Data Analysis

## About the Project

This project explores the **AI4I 2020 Predictive Maintenance Dataset**, which contains operational data from industrial manufacturing machines. The aim is to investigate machine operating conditions, identify patterns in failure observations, assess data quality, and explore relationships between machine measurements and failures.

Using Python, I performed Exploratory Data Analysis (EDA) to understand the dataset before any predictive modeling.

## Key Findings

- **Data quality:** Investigated missing values, duplicate records, and invalid measurements to assess the dataset's quality.
- **Machine failures:** Examined the distribution of machine failure observations and individual failure-mode indicators.
- **Operating conditions:** Analyzed air temperature, process temperature, rotational speed, torque, and tool wear to understand their distributions and variability.
- **Outliers:** Identified potential outliers using the Interquartile Range (IQR) method and investigated whether they represented unusual but plausible operating conditions.
- **Relationships:** Explored correlations between operating measurements and compared machine operating conditions between failure and non-failure observations.

> Detailed findings and visualizations are available in the notebook.

## Dataset

**AI4I 2020 Predictive Maintenance Dataset**

The dataset includes:

- Product type
- Air temperature
- Process temperature
- Rotational speed
- Torque
- Tool wear
- Machine failure labels
- Failure-mode indicators

Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Project Notebook

📓 [AI4I_2020_EDA.ipynb](AI4I_2020_EDA.ipynb)

The notebook includes data exploration, data quality checks, statistical analysis, visualizations, outlier investigation, and comparisons between machine failure groups.

## Future Work

- Investigate failure rates across product types.
- Analyze failure patterns at different tool-wear levels.
- Explore operating conditions associated with machine failure.
- Develop a machine failure prediction model.

---

*An exploratory data analysis project developed as part of my journey in Python, data analysis, and machine learning.*
