# 🍷 Red Wine Quality — Data Analysis Project

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

> A comprehensive exploratory data analysis (EDA) of physicochemical properties of red wine and their relationship to human-rated quality scores — uncovering the science behind what makes a great bottle of wine.

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset Description](#-dataset-description)
- [Features](#-features)
- [Project Structure](#-project-structure)
- [Installation & Setup](#-installation--setup)
- [Analysis Workflow](#-analysis-workflow)
- [Key Findings](#-key-findings)
- [Technologies Used](#-technologies-used)
- [Contributing](#-contributing)
- [Author](#-author)

---

## 🔍 Project Overview

Data analysis is the systematic process of **inspecting, cleaning, transforming, and interpreting data** to extract meaningful information and support decision-making. This project applies that process end-to-end on the well-known Red Wine Quality dataset.

The goal is to:

- Understand how physicochemical properties (acidity, alcohol, sulphates, etc.) influence wine quality
- Identify patterns, correlations, and trends in the data
- Clean and prepare the dataset for reliable analysis
- Visualize relationships between features and the target variable (`quality`)
- Lay the groundwork for predictive modelling

---

## 📊 Dataset Description

**File:** `data.csv file`  
**Rows:** 1,601 wine samples  
**Columns:** 13 (12 features + 1 target)  
**Source:** Based on the classic [UCI Wine Quality Dataset](https://archive.ics.uci.edu/ml/datasets/wine+quality) (red wine variant)

### Column Reference

| Column | Type | Description |
|--------|------|-------------|
| `ID` | Integer | Unique row identifier |
| `fixed acidity` | Float | Tartaric acid concentration (g/dm³) — the dominant fixed acid in wine |
| `volatile acidity` | Float | Acetic acid level (g/dm³) — high values lead to a vinegar taste |
| `citric acid` | Float | Citric acid (g/dm³) — adds freshness and flavour complexity |
| `residual sugar` | Float | Sugar remaining after fermentation (g/dm³) |
| `chlorides` | Float | Salt content (g/dm³) |
| `free sulfur dioxide` | Float | Free form of SO₂ in wine — prevents microbial growth and oxidation (mg/dm³) |
| `total sulfur dioxide` | Float | Total SO₂ (free + bound) (mg/dm³) |
| `density` | Float | Density of the wine (g/cm³) — influenced by alcohol and sugar content |
| `pH` | Float | Acidity scale (0–14); most wines fall between 3–4 |
| `sulphates` | Float | Wine additive that contributes to SO₂ levels (g/dm³) |
| `alcohol` | Float | Alcohol content (% volume) |
| `quality` | Integer | **Target variable** — sensory score rated by human tasters (scale: 0–10) |

### Quality Score Distribution

The `quality` scores in this dataset range from **3 to 8**, with the majority of wines rated **5 or 6** — a moderately imbalanced distribution:

```
Quality 3 → rare (very poor)
Quality 4 → below average
Quality 5 → average        ← most common
Quality 6 → above average  ← most common
Quality 7 → good
Quality 8 → very good (rare)
```

### Data Quality Notes

The dataset contains a small number of **missing values** in select columns (e.g., `pH`, `citric acid`, `total sulfur dioxide`, `free sulfur dioxide`). These are addressed during the cleaning phase of the notebook.

---

## ✨ Features

- ✅ **Data Loading & Inspection** — shape, dtypes, null counts, and summary statistics
- ✅ **Data Cleaning** — handling missing values and duplicate records
- ✅ **Exploratory Data Analysis** — distribution plots, correlation matrix, and boxplots per quality class
- ✅ **Feature Correlation** — identifying which chemical properties most strongly predict quality
- ✅ **Visualizations** — histograms, heatmaps, scatter plots, and pair plots
- ✅ **Insights & Conclusions** — human-readable takeaways from the analysis

---

## 📁 Project Structure

```
Data-Analysis-/
│
├── PROJECT 1.ipynb       # Main Jupyter Notebook — all analysis and visualizations
├── data.csv file         # Raw dataset (1,601 red wine samples, 13 columns)
└── README.md             # Project documentation (this file)
```

---

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have the following installed:

- Python 3.7+
- pip (Python package manager)
- Jupyter Notebook or JupyterLab

### Step 1 — Clone the Repository

```bash
git clone https://github.com/albertdarko0214-glitch/Data-Analysis-.git
cd Data-Analysis-
```

### Step 2 — Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Or install from a requirements file if provided:

```bash
pip install -r requirements.txt
```

### Step 3 — Launch Jupyter Notebook

```bash
jupyter notebook
```

Then open `PROJECT 1.ipynb` in your browser.

---

## 🔬 Analysis Workflow

The notebook follows this structured pipeline:

```
1. Import Libraries
        ↓
2. Load Dataset (data.csv file)
        ↓
3. Initial Inspection
   - .head(), .info(), .describe()
   - Check shape and column types
        ↓
4. Data Cleaning
   - Identify and handle missing values
   - Remove duplicate rows
        ↓
5. Exploratory Data Analysis (EDA)
   - Distribution of each feature
   - Target variable (quality) distribution
   - Correlation heatmap
        ↓
6. Feature-Quality Relationships
   - Boxplots per quality class
   - Scatter plots of key features vs. quality
        ↓
7. Insights & Summary
```

---

## 💡 Key Findings

Based on the dataset and standard findings from this type of analysis:

| Finding | Detail |
|---------|--------|
| **Alcohol is the strongest positive predictor of quality** | Higher alcohol content is consistently linked to higher quality ratings |
| **Volatile acidity hurts quality** | High levels of acetic acid strongly correlate with low quality scores |
| **Sulphates have a positive effect** | Wines with moderate-to-high sulphate levels tend to score better |
| **Citric acid improves freshness** | Small amounts contribute positively to quality perception |
| **Most wines score 5 or 6** | The dataset is concentrated around the middle of the quality scale |
| **Density is inversely related to quality** | Higher-density wines tend to score lower, partly due to lower alcohol |

---

## 🛠️ Technologies Used

| Tool | Purpose |
|------|---------|
| **Python 3** | Core programming language |
| **Pandas** | Data loading, cleaning, and manipulation |
| **NumPy** | Numerical operations |
| **Matplotlib** | Base visualizations |
| **Seaborn** | Statistical visualizations (heatmaps, boxplots) |
| **Jupyter Notebook** | Interactive analysis environment |
| **Scikit-learn** *(if applicable)* | Preprocessing and predictive modelling |

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

---

## 👤 Author

**albertdarko0214-glitch**

- GitHub: [@albertdarko0214-glitch](https://github.com/albertdarko0214-glitch)
- Repository: [Data-Analysis-](https://github.com/albertdarko0214-glitch/Data-Analysis-)

---

## 📄 License

This project is open source. Feel free to use, modify, and distribute it.

---

> *"Without data, you're just another person with an opinion."* — W. Edwards Deming
