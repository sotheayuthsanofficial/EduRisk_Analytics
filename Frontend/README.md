# Lab 05: Visualization and Interactivity

## Project Theme

EduRisk Analytics

## Description

This Streamlit app is a student academic monitoring prototype. It continues the
Lab 04 project and adds interactive dashboard filters, grouped summary
statistics, Streamlit charts, and Plotly visualizations.

The app loads student records from `students.csv` and provides a filtered view
of course performance and risk levels. Risk indicators are intended to support
students and guide academic support, not to label or punish them.

## Features

- Sidebar navigation for Home, Dashboard, Student Data, Risk Checker, and About
- CSV data loading with missing-file handling
- Risk level calculation
- Dashboard filters for course, risk level, and minimum attendance
- Filtered dashboard metrics
- Grouped course summary and risk level summary
- Streamlit charts and interactive Plotly charts
- Filtered student records table and empty-filter handling
- Risk Checker form with input validation
- Session-state risk-check history and Clear History button
- Ethical visualization reminders

## Tools Used

- Python
- Streamlit
- Pandas
- Plotly
- VS Code

## Required Files

- `app.py`
- `students.csv`
- `requirements.txt`
- `README.md`

## How to Run

From the project directory, run:

```bash
streamlit run app.py
```

## Student Information

Name: San sotheayuth

Student ID: 000073137

Class: M2
