# Data Analysis Prompt Pack

## 1. Dataset Explorer
```
Analyze this dataset and provide: column descriptions, data types, missing values count, unique values per column, basic statistics (mean/median/mode/std for numerics), potential data quality issues, suggested cleaning steps.
Dataset (first 20 rows): {paste data}
```

## 2. SQL Query Builder
```
Write a SQL query for: {describe what you want}
Tables: {table names and key columns}
Database: {PostgreSQL/MySQL/SQLite}
Include: query, explanation of each clause, optimization notes, index suggestions
```

## 3. Data Visualization Recommender
```
I have data about: {describe your data}
Columns: {list columns with types}
Goal: {what insight I want to show}
Recommend: chart type, axis mapping, color scheme, title, and provide Python code using {matplotlib/seaborn/plotly}
```

## 4. Statistical Test Selector
```
I want to test: {hypothesis}
Data: {describe your data}
Sample size: {n}
Help me: choose the right statistical test, check assumptions, write Python/R code, interpret results
```

## 5. Pandas Code Generator
```
Write pandas code to: {describe the transformation}
Input DataFrame columns: {list}
Expected output: {describe}
Include: code with comments, error handling, performance notes for large datasets
```

## 6. A/B Test Analyzer
```
Analyze this A/B test:
Control: {n} users, {conversions} conversions
Treatment: {n} users, {conversions} conversions
Metric: {conversion rate/revenue/engagement}
Calculate: conversion rates, lift, p-value, confidence interval, statistical significance, sample size adequacy, recommendation
```

## 7. Dashboard Design Prompt
```
Design a {executive/operational/analytical} dashboard for: {business/team}
KPIs to track: {list metrics}
Data sources: {list}
For each widget: chart type, data source, refresh frequency, drill-down options
Suggest layout (2x3 grid or similar)
```

## 8. Data Cleaning Pipeline
```
Create a data cleaning pipeline for: {describe the dataset}
Known issues: {list problems - missing values, duplicates, outliers, formatting}
Language: {Python pandas / R / SQL}
Include: step-by-step code, validation checks after each step, logging, before/after row counts
```

## 9. Regular Expression for Data Extraction
```
Write a regex to extract: {what you want to extract}
From text like: {paste examples}
Language: {Python/JavaScript/etc}
Include: the regex, explanation of each part, test cases, edge cases
```

## 10. Excel/Sheets Formula Builder
```
Build a formula for: {describe the calculation}
Data layout: {describe columns/rows}
Platform: {Excel/Google Sheets}
Include: formula, explanation, handling of edge cases (empty cells, errors), alternative approaches
```

## 11. ETL Pipeline Designer
```
Design an ETL pipeline for:
Source: {data source}
Destination: {data warehouse/database}
Transform: {what transformations needed}
Schedule: {frequency}
Include: architecture diagram (text), tool recommendations, error handling strategy, monitoring
```

## 12. Cohort Analysis Setup
```
Set up a cohort analysis for: {product/service}
Cohort definition: {signup month/first purchase/etc}
Metric: {retention/revenue/engagement}
Time periods: {weekly/monthly}
Provide: SQL query, interpretation guide, visualization recommendation
```

## 13. Anomaly Detection
```
Help me detect anomalies in: {describe the data/metric}
Normal range: {if known}
Data frequency: {daily/hourly/etc}
Suggest: detection method, threshold setting, Python code, alerting logic
```

## 14. Report Template Generator
```
Create a {weekly/monthly/quarterly} report template for: {team/stakeholder}
Metrics: {list KPIs}
Include: executive summary section, KPI table with trend indicators, charts to include, commentary prompts, action items section, appendix
```

## 15. Machine Learning Model Selector
```
I have a {classification/regression/clustering} problem.
Data: {describe features and target}
Dataset size: {rows}
Goal: {accuracy/interpretability/speed}
Recommend: algorithm options (3), pros/cons of each, feature engineering suggestions, evaluation metrics, Python code skeleton
```
