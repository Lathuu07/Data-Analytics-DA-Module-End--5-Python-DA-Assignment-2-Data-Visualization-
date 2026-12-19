# 🚕 Taxi Data Analytics – Exploratory Data Analysis & Data Visualization

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) and data visualization on a Taxi Trips dataset using Python.

The objective was to understand taxi trip patterns, analyse payment preferences, explore fare and distance relationships, identify trends, and generate meaningful business insights through data analysis and visualization.

The entire assignment was completed using **Google Colab Notebook** with Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn.

## 🎯 Project Objectives

- Understand and explore the taxi trips dataset.
- Identify and handle missing values.
- Clean and prepare the dataset for analysis.
- Perform exploratory data analysis.
- Analyse numerical and categorical variables.
- Understand relationships between trip distance, fare, tips, tolls, and total amount.
- Explore payment preferences and pickup location patterns.
- Create meaningful visualisations using Matplotlib and Seaborn.
- Interpret analytical findings and communicate business insights.

## 🛠️ Tools and Technologies Used

| Tool / Library | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| GitHub | Project documentation and version control |

## 📂 Dataset Description

The project uses a Taxi Trips dataset containing information about taxi journeys, payment methods, trip distances, fares, tips, tolls, and pickup and drop-off locations.

Important columns analysed include:

| Column | Description |
|---|---|
| pickup | Date and time when the trip started |
| dropoff | Date and time when the trip ended |
| passenger_count | Number of passengers |
| distance | Total trip distance |
| fare | Base fare amount |
| tip | Tip amount |
| tolls | Toll charges |
| total | Total trip amount |
| payment | Payment method used |
| pickup_borough | Borough where the trip started |
| pickup_zone | Pickup zone of the trip |

## 🔄 Project Workflow

### 1. Importing Libraries and Loading Data

- Imported Pandas, NumPy, Matplotlib, and Seaborn.
- Loaded the taxi dataset into a Pandas DataFrame.
- Inspected the dataset using `head()`, `tail()`, `shape`, `columns`, and `info()`.

### 2. Data Understanding

- Examined the number of rows and columns.
- Identified numerical and categorical variables.
- Checked data types.
- Used descriptive statistics to understand the numerical columns.
- Explored the structure and contents of the dataset.

### 3. Data Cleaning and Preprocessing

Performed data cleaning to improve the quality of the dataset.

- Checked missing values using `isnull()` and `isnull().sum()`.
- Created a copy of the original dataset for cleaning.
- Identified rows containing missing values.
- Handled missing payment values using the mode.
- Removed rows with missing location details.
- Checked and handled duplicate records.
- Converted the pickup column into datetime format.
- Sorted the dataset based on pickup date and time.
- Prepared the cleaned dataset for further analysis.

**Final cleaned dataset:** 6,383 rows and 14 columns.

### 4. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand:

- Distribution of taxi trips.
- Payment method preferences.
- Trip distance patterns.
- Fare amount distribution.
- Tip distribution.
- Differences between pickup boroughs.
- Relationships between numerical variables.

## 📊 Data Visualization

Created multiple visualisations using Matplotlib and Seaborn.

### A. Matplotlib Visualizations

**1. Pie Chart – Payment Method Distribution**

- Analysed the distribution of payment methods.
- Compared credit card and cash transactions.
- Identified the most frequently used payment method.

**2. Histogram – Trip Distance Distribution**

- Visualised the distribution of taxi trip distances.
- Examined how frequently different distance ranges occurred.
- Identified common trip-distance patterns.

**3. Box Plot – Tip Distribution by Pickup Borough**

- Compared tip amounts across pickup boroughs.
- Examined medians, quartiles, spread, and potential outliers.

### B. Seaborn Visualizations

**4. Count Plot – Trips by Pickup Borough**

- Counted taxi trips across different pickup boroughs.
- Compared trip frequency by location.

**5. Scatter Plot – Distance vs Fare**

- Used distance on the X-axis and fare on the Y-axis.
- Coloured data points according to pickup borough.
- Examined the relationship between trip distance and fare.

**6. Heatmap – Correlation Analysis**

- Created a correlation matrix using numerical columns.
- Analysed relationships between distance, fare, tip, tolls, and total.
- Used colour intensity and correlation values to identify relationships.

**7. Pair Plot – Pairwise Relationships**

- Compared distance, fare, tip, and total.
- Used pickup_zone to differentiate observations through colours.
- Examined pairwise relationships and individual variable distributions.

**8. Violin Plot – Fare Distribution by Payment Method**

- Compared fare distributions for cash and credit card payments.
- Examined distribution shapes and concentrations.
- Used an internal box plot to understand medians and quartiles.

## 📈 Key Findings

- Analysed 6,383 cleaned taxi trip records.
- Credit card payments accounted for 4,588 trips (71.9%).
- Cash payments accounted for 1,795 trips (28.1%).
- Explored the distribution of trip distances using a histogram.
- Examined the relationship between trip distance and fare using a scatter plot.
- Compared tip distributions across pickup boroughs.
- Analysed correlations among distance, fare, tip, tolls, and total.
- Compared fare distributions across payment methods.
- Explored differences between pickup zones through pairwise visualisation.

## 💡 Business Insights

The analysis demonstrates how taxi trip data can help understand customer payment preferences, journey patterns, fare behaviour, and location-based differences.

The visualisations provide a way to identify frequently used payment methods, understand how trip distance relates to fare amounts, and compare customer tipping and fare distributions across different categories.

These insights can support better understanding of taxi operations and data-driven business decisions.

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Python programming for data analysis.
- Pandas DataFrame operations.
- NumPy numerical operations.
- Data inspection and understanding.
- Missing-value treatment.
- Duplicate identification and removal.
- Datetime conversion and sorting.
- Descriptive statistics.
- Exploratory Data Analysis (EDA).
- Correlation analysis.
- Matplotlib visualisation.
- Seaborn statistical visualisation.
- Interpreting charts and communicating analytical findings.

## 🏁 Conclusion

This project provided hands-on experience in the complete data analytics workflow, starting from raw data loading and understanding to data cleaning, exploratory analysis, visualization, and interpretation of findings.

By using Python, Pandas, NumPy, Matplotlib, and Seaborn in Google Colab, I developed a better understanding of how raw datasets can be transformed into meaningful insights through data analysis and visualization.

This assignment strengthened my analytical thinking, Python skills, and ability to communicate data-driven findings.

---

**Project Platform:** Google Colab  
**Project Type:** Python Data Analytics Assignment  
**Author:** Latha Ramesh
