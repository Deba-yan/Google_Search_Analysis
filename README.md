# 🌍 Google Search Trend Analysis using PyTrends

A Python project that analyzes **Google Search Trends** using the **PyTrends API**. This project visualizes search interest across countries, tracks keyword popularity over time, and compares multiple search terms using interactive and static charts.


---

## 📌 Features

- 🌎 Analyze search interest by country
- 📈 Track keyword popularity over the last 12 months
- 🔍 Compare multiple keywords
- 📊 Interactive world map visualization
- 📉 Beautiful charts using Matplotlib and Seaborn

---

## 🛠️ Technologies Used

- Python
- PyTrends
- Pandas
- Matplotlib
- Seaborn
- Plotly Express

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/google-search-analysis.git
cd google-search-analysis
```

Install the required libraries:

```bash
pip install pytrends pandas matplotlib seaborn plotly
```

---

## ▶️ How It Works

### 1. Import Libraries

The project imports the required libraries for data collection, processing, and visualization.

```python
from pytrends.request import TrendReq
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px
```

---

### 2. Connect to Google Trends

```python
pytrends = TrendReq(hl='en-US', tz=360)
```

---

### 3. Choose a Keyword

Example:

```python
keyword = "cloud computing"
```

You can replace this with any keyword.

---

### 4. Build the Search Request

```python
pytrends.build_payload([keyword], timeframe='today 12-m')
```

This fetches Google Trends data from the last **12 months**.

---

### 5. Country-wise Interest

The project retrieves search interest from different countries and displays the **Top 15 countries** using a Seaborn bar chart.

Output:
- Top countries searching for the keyword
- Horizontal bar graph

---

### 6. World Map Visualization

Using Plotly Express, the project displays an **interactive choropleth world map** showing search popularity across countries.

---

### 7. Interest Over Time

The project plots a line graph showing how the keyword's popularity changes throughout the last year.

Output:
- Date vs Search Interest
- Line chart with markers

---

### 8. Compare Multiple Keywords

Example:

```python
kw_list = [
    "cloud computing",
    "data science",
    "machine learning"
]
```

The project compares multiple keywords on the same graph, making trend comparison easy.

---

## 📊 Visualizations

- ✅ Country-wise Bar Chart
- ✅ Interactive World Map
- ✅ Search Interest Over Time
- ✅ Multiple Keyword Comparison

---

## 📁 Project Structure

```
google-search-analysis/
│
├── Google_Search_Analysis.ipynb
├── README.md
└── requirements.txt
```

---

## 📋 Requirements

```
pytrends
pandas
matplotlib
seaborn
plotly
```

or install manually:

```bash
pip install pytrends pandas matplotlib seaborn plotly
```

---

## 📌 Project Summary

This project uses the **PyTrends** library to access Google Trends data and analyze search behavior. Users can enter any keyword to discover which countries search for it the most, observe how interest changes over time, and compare multiple keywords using informative visualizations. The project combines **Pandas** for data processing, **Matplotlib** and **Seaborn** for statistical plots, and **Plotly** for interactive geographic visualization, making it a useful tool for market research, trend analysis, and educational purposes.

---

## 🚀 Future Improvements

- Search category selection
- Region-specific analysis
- Real-time dashboard using Streamlit
- Download results as CSV
- Monthly/Yearly trend reports

---

## 👨‍💻 Author

**Debayan Kundu**

GitHub: https://github.com/Deba-yan

---
