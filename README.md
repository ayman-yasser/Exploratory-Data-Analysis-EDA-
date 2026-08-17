# Exploratory Data Analysis (EDA) Tutorial

A practical **Exploratory Data Analysis (EDA)** tutorial using Python, Pandas, NumPy, Matplotlib, and Seaborn.

This notebook demonstrates the main steps of exploring, validating, cleaning, transforming, and analyzing datasets before using them for further analysis or machine learning.

## Objectives

The main goals of this tutorial are to:

* Detect patterns and relationships in data
* Generate questions and hypotheses
* Understand and validate dataset structure
* Handle missing values and outliers
* Analyze categorical and numerical variables
* Work with date and time data
* Create meaningful features
* Use visualizations to discover patterns
* Prepare data for machine learning

## Technologies & Libraries

* Python 3
* Pandas
* NumPy
* Matplotlib
* Seaborn

## Datasets

The notebook works with two datasets:

### 1. Car Price Dataset

`CarPrice_Assignment.csv`

The dataset describes different car characteristics, including:

* Car name
* Fuel type
* Car body
* Drive wheel
* Engine type
* Engine size
* Horsepower
* City MPG
* Highway MPG
* Price
* And other vehicle specifications

### 2. Ethereum Historical Data

`ETH_1h.csv`

The dataset contains hourly Ethereum market data with:

* Date
* Symbol
* Open
* High
* Low
* Close
* Volume


## Topics Covered

### 1. Initial Data Exploration

The notebook introduces the basic steps for inspecting a dataset:

* Loading CSV files with `pd.read_csv()`
* Inspecting the first rows using `.head()`
* Understanding dataset structure using `.info()`
* Counting categorical values with `.value_counts()`
* Generating numerical statistics with `.describe()`

The car dataset is initially inspected to understand its columns, data types, number of observations, and basic statistics.

### 2. Data Visualization

Seaborn and Matplotlib are used to visualize numerical and categorical data.

Examples include:

* Histograms
* Distribution analysis
* Box plots
* Line plots

Visualizations are used to identify distributions, trends, and potential outliers.

### 3. Data Validation

The tutorial demonstrates how to validate:

#### Data Types

Using:

```python
df.dtypes
```

and converting types with:

```python
df["column"] = df["column"].astype(...)
```

#### Categorical Values

Using:

```python
df["column"].isin([...])
```

and:

```python
~df["column"].isin([...])
```

to identify invalid categories.

#### Numerical Ranges

Using:

```python
df["column"].min()
df["column"].max()
```

and box plots to investigate unusual values.

### 4. Grouping & Aggregation

The notebook demonstrates:

* `groupby()`
* `agg()`
* Named aggregations
* `transform()`

For example, car prices are grouped by fuel type to calculate statistics such as mean and standard deviation.

### 5. Missing Data

Different approaches for handling missing values are covered:

#### Dropping Missing Data

Using:

```python
df.dropna()
```

#### Simple Imputation

Using:

* Mean
* Median
* Mode

#### Group-Based Imputation

Missing values can also be filled using statistics calculated for specific groups.

### 6. Categorical Data Processing

The tutorial covers string manipulation and categorical feature creation using:

```python
.str.contains()
```

Regular expressions can also be used for more flexible pattern matching.

The notebook also demonstrates creating new categories using `np.select()`.

### 7. Feature Engineering

Feature engineering is introduced as the process of transforming raw data into more informative variables.

Good features can:

* Capture important patterns
* Reduce noise
* Improve model interpretability

The notebook demonstrates both date-based features and numerical binning.

#### Date-Based Features

Examples include extracting:

* Year
* Month
* Day
* Day of the week
* Month name

#### Binning

`pd.cut()` is used to convert continuous numerical values into categorical groups.

For example, car prices are divided into categories such as:

* Economy
* Premium
* Business

### 8. Outlier Detection

The tutorial introduces the **IQR (Interquartile Range)** method.

The process is:

1. Calculate Q1
2. Calculate Q3
3. Calculate the IQR

```text
IQR = Q3 - Q1
```

4. Calculate the boundaries:

```text
Upper = Q3 + 1.5 × IQR
Lower = Q1 - 1.5 × IQR
```

The notebook also emphasizes that an extreme value should not automatically be considered an error; it may represent a genuine observation.

### 9. Date & Time Analysis

The Ethereum dataset is used to demonstrate working with datetime data.

Topics include:

* Parsing datetime values
* Converting strings to datetime
* Extracting date components
* Filtering data by a specific time period
* Finding the earliest and latest dates
* Visualizing trends over time

The dataset contains hourly ETH/USD data from **July 2017 to March 2020**.

Datetime components can be extracted using:

```python
df["Date"].dt.year
df["Date"].dt.month
df["Date"].dt.day
```

The notebook also demonstrates:

```python
df["Date"].dt.day_name()
df["Date"].dt.month_name()
```

### 10. Generating Hypotheses

EDA is not only about visualization and statistics. It should help generate questions that can later be tested.

Examples of hypotheses from the notebook include:

* Cars with larger engine sizes may have higher prices.
* Some car brands may consistently have higher prices.
* Fuel-efficient cars may have different prices compared with less fuel-efficient cars.

### 11. Correlation Analysis

Correlation can help identify potential relationships between variables.

However:

> Correlation does not imply causation.

Relationships discovered through EDA should be validated using appropriate analysis and domain knowledge.


## Key Takeaways

This tutorial provides a practical workflow for EDA:

```text
Load Data
    ↓
Inspect Data
    ↓
Validate Data
    ↓
Clean Data
    ↓
Handle Missing Values
    ↓
Analyze Distributions
    ↓
Explore Relationships
    ↓
Detect Outliers
    ↓
Feature Engineering
    ↓
Generate Hypotheses
    ↓
Prepare for Further Analysis / ML
```

## Notes

The notebook is designed as a learning-oriented EDA tutorial and uses multiple examples to demonstrate different Pandas and visualization techniques rather than focusing on building a predictive machine learning model.

---

**Built with Python, Pandas, NumPy, Matplotlib, and Seaborn.**
