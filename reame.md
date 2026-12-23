# Air Quality Data Analysis (2015–2020)

## Project Description
This project analyzes air pollution data from different Indian cities between 2015 and 2020 using Python. The main purpose is to understand PM2.5 pollution levels, identify the most polluted cities, visualize air quality patterns, and predict PM2.5 levels using machine learning.

## Dataset
Dataset: Air Quality Data in India (2015–2020)

Source: Kaggle

Link: https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india

File used: `city_day.csv`

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Git and GitHub

## Project Tasks

### Task 1: Open the Readings
- Load the CSV dataset.
- Display the number of rows and columns.
- Check column names and data types.
- Display the first five rows.
- Generate statistical summaries.

### Task 2: Fix the Gaps
- Identify missing values.
- Remove pollutant columns with more than 50% missing values.
- Fill missing PM2.5 values using the median.
- Confirm that PM2.5 has no missing values.

### Task 3: Crunch the Air
- Calculate average PM2.5.
- Find the highest PM2.5 reading.
- Calculate standard deviation.
- Count readings above 100 µg/m³.
- Apply Min-Max Scaling.

### Task 4: Find the Patterns
- Calculate average PM2.5 for each city.
- Identify the city with the highest average pollution.
- Find readings above 100 µg/m³.
- Categorize readings as Good, Moderate, or Hazardous.
- Sort readings from highest to lowest.

### Task 5: Data Visualization
Create four charts:
1. Line plot of daily PM2.5 levels.
2. Bar chart of the five most polluted cities.
3. Scatter plot of PM2.5 against PM10.
4. Histogram of PM2.5 readings.

### Task 6: Predict the Pollution
- Use PM10, NO2, CO, SO2, and O3 as input features.
- Use PM2.5 as the target variable.
- Split the dataset into training and testing sets.
- Train a Linear Regression model.
- Evaluate the model using R-squared and Mean Absolute Error.
- Identify the pollutant with the strongest model coefficient.

### Task 7: Publish Your Work
- Create a GitHub repository.
- Upload the completed Jupyter Notebook.
- Add this README file.
- Make at least three meaningful commits.
- Push the project to GitHub.

## How to Run the Project
1. Download or clone this repository.
2. Open the notebook in Google Colab.
3. Download `city_day.csv` from Kaggle.
4. Upload the dataset when prompted.
5. Run all notebook cells from beginning to end.
6. View the analysis, charts, and machine learning results.

## Project Structure

```text
india-air-quality-analysis/
│
├── air_quality_analysis.ipynb
├── README.md
└── city_day.csv
```

## Expected Outcomes
- Understand air pollution patterns.
- Identify cities with higher average PM2.5 levels.
- Explore relationships between pollutants.
- Predict PM2.5 using Linear Regression.
- Present findings through data visualizations.

## Conclusion
This project demonstrates how Python and machine learning can be used to analyze air quality data, discover pollution patterns, and predict PM2.5 levels. The techniques can also be applied to air quality data from Pakistan and other countries.

**Author:** Your Name
