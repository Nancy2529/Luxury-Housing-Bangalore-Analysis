# Luxury-Housing-Bangalore-Analysis
Luxury Housing Bangalore Analysis Overview  This project focuses on analyzing luxury housing data in Bangalore using Python, Pandas, MySQL, and data visualization libraries. The notebook performs data cleaning, preprocessing, feature engineering, exploratory data analysis (EDA), and database integration.  
# Luxury Housing Bangalore Analysis

The project helps understand:

* Housing price trends
* Unit size distribution
* Micro market analysis
* Amenities impact on pricing
* Transaction type insights
* Price per square foot calculations

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* MySQL
* Jupyter Notebook

---

## Dataset Information

The dataset contains luxury housing information for Bangalore properties.

### Main Columns

* `Micro_Market`
* `Ticket_Price_Cr`
* `Unit_Size_Sqft`
* `Amenity_Score`
* `Configuration`
* `NRI_Buyer`
* `Buyer_Comments`
* `Transaction_Type`
* `Purchase_Quarter`

---

## Project Workflow

### 1. Data Loading

* Imported dataset using Pandas
* Loaded CSV file into DataFrame

### 2. Data Cleaning

* Removed extra spaces and standardized text columns
* Converted price column into numeric format
* Handled missing values
* Converted boolean fields
* Removed invalid records

### 3. Feature Engineering

Created:

* `Price_per_sqft`

Formula:

```python
Price_per_sqft = (Ticket_Price_Cr * 1e7) / Unit_Size_Sqft
```

### 4. Exploratory Data Analysis

Performed:

* Distribution analysis
* Price analysis
* Transaction type analysis
* Market-based comparisons

### 5. Data Visualization

Used:

* Matplotlib
* Seaborn

Example:

```python
sns.histplot(df['Unit_Size_Sqft'])
plt.show()
```

### 6. MySQL Integration

* Connected Python with MySQL using `mysql.connector`
* Created database and tables
* Inserted processed data into MySQL

---

## Installation

### Clone Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

### Install Required Packages

```bash
pip install pandas numpy matplotlib seaborn mysql-connector-python
```

---

## Running the Project

1. Open Jupyter Notebook
2. Run all cells step by step
3. Ensure MySQL/XAMPP server is running
4. Update database credentials if required

---

## MySQL Setup

Default XAMPP configuration used:

```python
host="localhost"
user="root"
password=""
port=3306
```

---

## Project Structure

```text
├── luxury.ipynb
├── README.md
├── dataset.csv
```

---

## Sample Insights

* Luxury property prices vary across micro markets
* Amenity scores influence property value
* Larger units generally have higher total prices
* Price per square foot gives better comparison across properties

---

## Future Improvements

* Build Streamlit dashboard
* Add machine learning price prediction
* Deploy project online
* Add interactive visualizations

---

## Author

Nancy

---

## License

This project is for educational and learning purposes.
