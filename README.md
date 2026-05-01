# Project 06: Financial Analysis Dashboard
### World Bank Economic Indicators: Growth, Debt, Inflation and Trade Across 50+ Countries

---

## Business Brief

Investors, policymakers, and analysts rely on macroeconomic data to make decisions worth billions of dollars. But raw World Bank data is dense, wide, and difficult to interpret without structure.

This project builds a full financial analysis dashboard answering:

1. Which economies are growing fastest and most consistently?
2. Which economies look attractive but carry hidden volatility risk?
3. What does a composite economic health score reveal that simple GDP rankings miss?

---

## Dataset

| Property | Detail |
|----------|--------|
| **Name** | World Bank Global GDP Data |
| **Direct Link** | https://www.kaggle.com/datasets/sazidthe1/world-gdp-data |
| **Coverage** | 190+ countries, 2010 onwards |
| **Format** | Wide format (years as columns) - requires reshaping |

---

## What Makes This Different

- Handles wide-format World Bank data and reshapes it into a clean long-format structure
- Uses SQL for multi-country aggregation queries
- Builds a composite economic health score across three dimensions
- Introduces the Growth Risk Matrix with four quadrants
- Interactive choropleth world map

---

## Project Structure

```
financial-analysis-dashboard/
├── project_06_financial_analysis.ipynb
└── README.md
```

---

## Kaggle Setup

1. Search **"world-gdp-data"** by *sazidthe1* on Kaggle and attach it
2. Upload `project_06_financial_analysis.ipynb`
3. Run the path finder cell first
4. Update `DATA_PATH` in Cell 3 if needed
5. Run all cells

---

## Notebook Walkthrough

### Section 1: Setup
Libraries, colour system. Green = growth, red = risk, amber = warning, indigo = analytical.

### Section 2: Load and Reshape
Loads the wide-format dataset. Identifies year columns automatically. Melts from wide to long format. Standardises column names.

### Section 3: Data Preparation
Normalises column names. Drops null values. Filters to 2010 onwards. Calculates year-on-year GDP growth rate if not already present. Pivots to wide format with one row per country per year.

### Section 4: SQL Economic Analysis
Three SQL queries:
- Top 15 countries by average GDP growth
- Bottom 10 countries by average GDP growth
- Most volatile economies by growth swing range

### Section 5: Financial Analysis Charts
Four visualisations:
- Top 10 and bottom 10 performers horizontal bar chart
- GDP growth trend lines for top 6 countries
- Volatility vs growth scatter (size = years of data)
- Growth distribution histogram and year-by-year global median bar chart

### Section 6: World Map
Interactive Plotly choropleth using RdYlGn colour scale centred at zero growth. Hover shows country name and exact average growth rate.

### Section 7: Economic Health Score
Composite score built from three normalised dimensions:
- Average growth rate (50% weight)
- Growth stability / low volatility (30% weight)
- Resilience / worst single year (20% weight)

Top 15 and bottom 15 ranked with horizontal bar charts.

### Section 8: The Growth Risk Matrix
Four-quadrant classification of every country:
- Ideal: high growth, low volatility
- Growth Trap: high growth, high volatility
- Stable Low Growth: low growth, low volatility
- Volatile Low Growth: low growth, high volatility

Interactive scatter with threshold lines at global average growth and volatility. Prints the Growth Trap and Ideal lists.

### Section 9: Executive Summary Dashboard
Dark-theme KPI cards: countries analysed, global average growth, fastest growing economy, top health score country, growth trap count, latest data year.

### Section 10: Findings and Recommendations
Five findings with evidence. Four analytical conclusions.

---

## Key Findings

| Finding | Evidence |
|---------|----------|
| Headline growth is misleading without volatility context | Risk Matrix |
| A distinct Growth Trap group exists | Quadrant analysis |
| Health score ranking differs meaningfully from simple growth ranking | Score vs growth comparison |
| Global median growth shows clear cyclical patterns | Year-by-year median chart |
| Ideal economies (high growth, low risk) are a distinct and identifiable group | Risk Matrix |

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Python (Pandas, NumPy) | Wide-to-long reshaping, growth rate calculation |
| SQLite3 | Country aggregation queries |
| Plotly | Choropleth map, scatter plots, trend lines |
| Matplotlib + Seaborn | Bar charts, distributions |

---

*Built by Jessica Dan-Odhomo - [LinkedIn](https://www.linkedin.com/in/jessica-dan-odhomo) - [GitHub](https://github.com/Teekaayyy)*
