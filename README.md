# 🎬 Film Locations in San Francisco — Data Analysis

An **exploratory data analysis (EDA) and geospatial visualisation project** analysing filming locations across San Francisco. The project uncovers spatial and temporal patterns in where famous films have been shot in the city — identifying hotspot neighbourhoods, top production companies, most-filmed distributors, and the actors and directors who shoot most frequently in SF.

The dataset comes from the official **San Francisco government open data portal (data.sfgov.org)** and spans films from the early 1900s to present day.

---

## 🎯 Research Questions

| Question | Analysis Type |
|----------|--------------|
| Which SF neighbourhoods have been used most as film locations? | Frequency analysis + interactive map |
| Which are the top 10 distributors with most SF film locations? | Categorical analysis |
| Which production companies concentrate most in SF? | Categorical analysis |
| Which actors shoot most frequently in San Francisco? | Actor frequency analysis |
| Which directors direct most frequently in San Francisco? | Director frequency analysis |
| What are the temporal trends in SF filming locations over time? | Time-series analysis |

---

## 📊 Dataset

**Source:** [SF Film Locations — San Francisco Open Data Portal](https://data.sfgov.org)  
**File:** `data/film-locations-sf.csv`  
**Size:** ~2,100 rows, 14 columns

| Column | Type | Description |
|--------|------|-------------|
| `Title` | String | Film title |
| `Release Year` | Numeric | Year of film release |
| `Locations` | String | Specific filming location in SF |
| `Fun Facts` | String | Trivia about the location |
| `Production Company` | String | Film production company |
| `Distributor` | String | Film distributor |
| `Director` | String | Film director |
| `Writer` | String | Film writer |
| `Actor 1` | String | Lead actor |
| `Actor 2` | String | Supporting actor |
| `Actor 3` | String | Supporting actor |
| `SF Find Neighborhoods` | Numeric | SF neighbourhood code |
| `Analysis Neighborhoods` | Numeric | Analysis neighbourhood code |
| `Current Supervisor Districts` | Numeric | SF supervisorial district |

---

## 🗺️ Interactive Map

Open `sf-film-locations-map.html` in any browser for an **interactive folium map** showing the geographic distribution of all filming locations across San Francisco.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| Pandas | Data loading, cleaning, and analysis |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Static visualisations |
| Folium | Interactive map generation |
| GeoPandas | Geospatial data handling |
| Geopy (Nominatim) | Geocoding location names to coordinates |
| Jupyter Notebook | Interactive analysis environment |

---

## 📁 Project Structure

```
sf-film-locations-analysis/
├── README.md
├── .gitignore
├── requirements.txt
├── sf-film-locations-map.html          # Interactive folium map (open in browser)
├── data/
│   └── film-locations-sf.csv           # SF filming locations dataset
└── notebooks/
    └── sf-film-locations-analysis.ipynb  # Full EDA notebook (33 cells)
```

---

## 🚀 Getting Started

### Install dependencies
```bash
pip install -r requirements.txt
```

### Run the notebook
```bash
jupyter notebook notebooks/sf-film-locations-analysis.ipynb
```

### View the interactive map
Open `sf-film-locations-map.html` directly in any web browser — no Python needed.

---

## 💡 Key Findings

- **Neighbourhood hotspots** — Certain SF neighbourhoods (Fisherman's Wharf, Financial District, etc.) appear significantly more often as film locations
- **Distributor concentration** — Major studios like Columbia, Paramount, and Warner Bros. dominate the SF filming scene
- **Temporal trends** — Film shoots in SF increased significantly from the 1980s onwards
- **Clean dataset** — No missing values across all 14 variables, enabling full analysis without imputation

---

## 👤 Author

**Hashir Tariq** — Data Science / Geospatial Analysis  
*Created: July 2023*

---

## 📄 License

MIT License — Open for educational and portfolio reference.
