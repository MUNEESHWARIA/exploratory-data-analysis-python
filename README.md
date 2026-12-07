# Exploratory Data Analysis Using Python

I worked on these five case studies during my first semester of MSc Data Science at SASTRA University. I used pandas to check for missing values and duplicates, filter rows, and compare groups. I used Matplotlib and Seaborn to plot distributions and look at correlations.

## Case studies

### 1. [Student Academic Performance Analysis](01.Student%20Academic%20Performance%20Analysis/01.Student%20Academic%20Performance%20Analysis.ipynb)

I used the math records for 395 students and compared final grades by school, sex, and study-time category. The second-period grade had a strong correlation with the final grade (`r = 0.905`). Absences had a much weaker correlation (`r = 0.034`). Data comes from the [UCI Student Performance dataset](https://archive.ics.uci.edu/dataset/320/student%2Bperformance).

### 2. [Healthcare Data Analysis](2.%20Healthcare%20Data%20Analysis/02.%20Healthcare%20Data%20Analysis.ipynb)

I selected five columns from the 2015 BRFSS survey data and compared BMI by diabetes status and high blood pressure. The diabetes group had the highest mean BMI of the three diabetes-status groups. Among the five columns, high blood pressure had the strongest correlation with the coded diabetes status (`r = 0.272`). I used the [Diabetes Health Indicators dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset), based on the [CDC’s 2015 BRFSS survey](https://www.cdc.gov/brfss/annual_data/annual_2015.html).

### 3. [Sales and Customer Analysis](3.%20Sales%20and%20Customer%20Analysis/03.%20Sales%20and%20Customer%20Analysis.ipynb)

I grouped Sample Superstore sales and profit by product category and customer segment, plotted monthly sales, and compared discounts with profit. Technology had the highest total sales and profit of the three categories. Tables brought in about 208,020 in sales but recorded a total loss of about 17,753. The notebook cites [Superstore Sales Analysis on Kaggle](https://www.kaggle.com/datasets/divyjain28/superstore-sales) for the sample data.

### 4. [Employee Salary and Performance Analysis](4.%20Employee%20Salary%20and%20Performance%20Analysis/04.%20Employee%20Salary%20and%20Performance%20Analysis.ipynb)

I compared monthly income and performance ratings by department and job role, and counted how many employees left each role. Total working years and monthly income had a correlation of about 0.773. Average experience was similar for performance ratings 3 and 4 (11.26 and 11.40 years). I used the [IBM HR Analytics Employee Attrition & Performance sample dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset).

### 5. [Economic and Employment Data Analysis](5.%20Economic%20and%20Employment%20Data%20Analysis/05%20%20Economic%20and%20Employment%20Data%20Analysis.ipynb)

I removed 24 duplicate rows and filled missing workclass, occupation, and native-country values with the most common value in each column. I compared income brackets by education, occupation, and sex. After cleaning, 24,698 records were in the `<=50K` bracket and 7,839 were in the `>50K` bracket. I used `adult.data` from the [UCI Adult dataset](https://archive.ics.uci.edu/dataset/2/adult), which was extracted from the 1994 U.S. Census database.

## Run locally

From the repository folder, install the libraries and start Jupyter Notebook:

```bash
python -m pip install -r requirements.txt
python -m pip install notebook
python -m notebook
```

Open a notebook in its case study folder and run the cells in order. Each notebook uses the data bundled alongside it. If you run it in another editor, set the working directory to that case study folder.

Muneeshwari N · MSc Data Science, SASTRA University
