# Global Happiness Report Analysis (2015)

## Project Overview
This project analyzes the World Happiness Report 2015 dataset to explore happiness scores across countries and understand how selected factors relate to happiness. The program summarizes the data, identifies the 10 happiest countries, compares GDP per capita with happiness scores, and visualizes correlations between happiness and other factors.

## Dataset
- Filenames: `2015.csv` and `2_Global_Happiness_2015.xlsx`
- Source: World Happiness Report 2015 dataset available on Kaggle

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Features
1. Load and Preview Data
2. Explore Dataset (shape and missing-value counts)
3. Happiness Score Statistics using NumPy
4. Top 10 Happiest Countries (table and bar chart)
5. Explore Happiness Factors (GDP per capita, Family, Health, Freedom) and scatter plot
6. Correlation Heatmap (`YlGn`)

## Assumptions
- All 158 countries from the 2015 report are included.
- Missing values (if any) are dropped prior to NumPy calculations.

## Expected Output
Dataset preview, shape and missing-value counts, happiness score statistics, top 10 happiest countries bar chart, factor summaries, GDP-vs-happiness scatter plot, correlation heatmap, and the highest-scoring country (`Switzerland`).

## Conclusion
This project demonstrates basic data analysis with Pandas and NumPy, and visualization with Matplotlib and Seaborn. Correlation does not prove causation.
