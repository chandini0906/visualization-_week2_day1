# Data Cleaning Log

## Dataset

Practice customer dataset created for Week 2 Day 4 data-cleaning tasks.

## Cleaning decisions

1. Missing values were identified using isnull().sum().
2. Missing age values were filled with the median.
3. Missing income values were filled with the median.
4. Missing rating values were filled with the mean.
5. Missing city values were filled using forward-fill and mode fallback.
6. Customer names were stripped and standardised to title case.
7. City names were standardised, including Bengaluru to Bangalore and Mysuru to Mysore.
8. Outliers were detected using the IQR method.
9. Age and income outliers were capped instead of removed.

## Outliers detected before capping

- Age outliers: 1
- Income outliers: 1

## Before/after data quality comparison

          stage   column  missing_values  missing_percentage  unique_values
Before cleaning     date               0                 0.0             10
Before cleaning customer               0                 0.0             10
Before cleaning      age               2                20.0              8
Before cleaning   income               2                20.0              8
Before cleaning     city               1                10.0              8
Before cleaning   rating               2                20.0              4
 After cleaning     date               0                 0.0             10
 After cleaning customer               0                 0.0              4
 After cleaning      age               0                 0.0              9
 After cleaning   income               0                 0.0              9
 After cleaning     city               0                 0.0              2
 After cleaning   rating               0                 0.0              5

## Final result

- Rows before cleaning: 10
- Rows after cleaning: 10
- Missing values before cleaning: 7
- Missing values after cleaning: 0
- Rows removed: 0
