# MSc Data Science — Semester 1

## Data Science for Marketing · Group Project

Analysis of **Europe's Top 100 Tourist Attractions** using TripAdvisor review data (Jan 2019 – Aug 2021). The project follows the **CRISP-DM** methodology to extract marketing insights for the tourism sector.

---

### 📂 Project Structure

```
02__ds__data_understanding/
├── ds_data_understading_data_preparation.ipynb    # Data preparation & feature engineering
├── 01__ds__data_understanding_CompetitorAnalysis.ipynb  # Competitor analysis (EDA)
└── 01__ds__data_understanding_EuropeTop100Attractions_ENG_20190101_20210821 (1).ipynb  # Full EDA on reviews & attractions
```

### 📊 Dataset

- **92,120 reviews** across **100 European attractions**
- Features include: ratings, user location, trip type, review dates, review text, attraction category, country, and COVID period flag
- Data period: **January 2019 – August 2021**

### 🔍 Notebooks Overview

| Notebook | Description |
|----------|-------------|
| **Data Preparation** | Constants, imports, data loading, cleaning, and feature engineering (climate zones, language roots, EPI scores, holidays) |
| **Competitor Analysis** | Exploratory analysis of merged review data with interactive visualizations (hvplot/Bokeh) |
| **EDA – EuropeTop100Attractions** | Comprehensive EDA on the raw dataset including both Reviews and Attractions sheets |

### 🛠️ Tech Stack

- **Python** · Pandas · NumPy · Scikit-learn · SciPy
- **Visualization** · Matplotlib · Seaborn · hvPlot · Bokeh · HoloViews
- **Data Quality** · missingno
