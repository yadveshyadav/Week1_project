Exploratory Data Analysis of Weather and Power Datasets
1. Overview
This project contains a Python script designed to perform a preliminary exploratory data analysis (EDA) on weather and power generation data from multiple locations. The script iterates through a set of CSV files, loads them using the pandas library, and prints a summary of each dataset directly to the console.

It serves as a first step in a data analysis workflow, providing a quick overview of data quality, structure, and statistical properties.

2. Script Functionality
The script automates the following initial analysis steps for each dataset:

Data Loading: Loads data from multiple specified CSV files (Location1.csv, Location2.csv, etc.).

Data Glimpse: Displays the first 5 rows of each dataset to provide a quick sample of the data structure and values.

Technical Summary: Prints a technical summary of the DataFrame, including column names, data types, and non-null counts using the .info() method.

Descriptive Statistics: Calculates and displays key descriptive statistics (mean, standard deviation, min, max, quartiles, etc.) for all numerical columns using the .describe() method.

Missing Value Check: Performs a comprehensive check for missing values in each column and reports the total count of nulls.

3. Dataset Requirements
The script is configured to look for four specific CSV files:

Location1.csv

Location2.csv

Location3.csv

Location4.csv

These files must be located in the same directory as the Python script.

Each file is expected to contain time-series data, with columns similar to Time, temperature_2m, relativehumidity_2m, windspeed_10m, winddirection_10m, and Power.

4. How to Use
Prerequisites
Python 3 installed on your system.

The pandas library.

Installation
If you do not have pandas installed, open your terminal or command prompt and run the following command:

pip install pandas

Execution
Place your data files (Location1.csv, etc.) in the same folder as the Python script.

Navigate to that folder in your terminal.

Run the script using the following command:

python your_script_name.py

(Replace your_script_name.py with the actual name of the file).

The script will then execute and print the analysis for each location's dataset sequentially to the console.
