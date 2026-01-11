📊 Netflix Content Trends Analysis
Strategic Insights from Netflix Global Catalog Data
🔍 Overview

This project performs an end-to-end Exploratory Data Analysis (EDA) on the Netflix titles dataset to understand streaming trends, user preferences, platform evolution, and regional content strategies. Insights generated from this analysis help identify growth patterns, dominant genres, leading content-producing countries, and the shift between Movies and TV Shows over time.

🎯 Objectives

Analyze Movies vs TV Shows growth trend

Identify Top contributing countries

Extract and evaluate dominant genres

Visualize regional distribution using Choropleth mapping

Track genre popularity trends over time

Provide strategic recommendations based on insights

📁 Dataset

Dataset used: Netflix Titles Dataset

Total Records: 7,789

Columns: 11

Span: 2008 – 2021

Source: Public Netflix Dataset (Kaggle)

Key Features Used:

  Title
  
  Category / Type
  
  Country
  
  Release Date
  
  Genre / Listed In
  
  Rating & Description

🛠 Tech Stack

  Python

  Pandas

  NumPy

  Matplotlib

  Seaborn

Plotly (Interactive Visualizations)

✔️ Key Steps Performed
1️⃣ Data Loading & Inspection

Imported dataset

Checked shape, columns, missing values

2️⃣ Data Cleaning

  Trimmed column formatting
  
  Converted dates → datetime
  
  Extracted release year
  
  Filled missing values
  
  Derived main genre

3️⃣ EDA & Visualization

  Movies vs TV Shows over years (Line Chart)
  
  Top 10 Genres (Bar Plot)
  
  Country-wise content contribution (Stacked Bar)
  
  Global content distribution (Choropleth Map)
  
  Genre popularity trend (Time Trend Line)

📈 Visual Insights Generated

  Netflix catalog is dominated by Movies over TV Shows
  
  United States & India are the highest content contributors
  
  Dataset covers 13 years of streaming content expansion

Certain genres show consistent growth trends over years

Interactive world map highlights regional streaming dominance

🚀 How to Run
1️⃣ Clone Repository
git clone https://github.com/<your-username>/<repo-name>.git

2️⃣ Install Dependencies
pip install pandas numpy matplotlib seaborn plotly

3️⃣ Run Script
python netflix_analysis.py


Ensure dataset path is correctly updated in the script.

📂 Project Structure
📁 Netflix-Analysis
 ├── netflix_analysis.py
 ├── Netflix Dataset.csv
 ├── README.md
 └── outputs/ (optional for charts)

🧠 Interpretation & Strategic Impact

This analysis supports:

Business intelligence for streaming platforms

Content acquisition & production strategy

Regional expansion planning

Consumer behavior understanding

Genre investment prioritization
