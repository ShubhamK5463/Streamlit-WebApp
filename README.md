<h1 align="center">🌍 Global Military Power Analysis 🌍</h1>

<p align="center">
  <b>Explore. Compare. Analyze Global Military Strength.</b>
</p>

<p align="center">
  A Python-based interactive web application that allows users to compare the military strength of countries using real-time data scraped from
  <a href="https://www.globalfirepower.com/" target="_blank">Global Firepower</a>.
</p>

---
## ✨ Features

- **Country Selection:** Select multiple countries for comparison.
- **Custom Metrics:** Choose specific military parameters to analyze.
- **Live Data Fetching:** Scrapes the latest available figures from Global Firepower when generating a comparison.
- **Military Statistics:** Compare defence budgets, manpower, aircraft, tanks, naval assets, and more.
- **Comparison Table:** View selected country statistics in an organized table.
- **CSV Export:** Download comparison results for further analysis.
- **Custom UI:** Military-themed interface with background visuals, animations, and interactive elements.

---

## 🖥️ Application Preview

<p align="center">
  <img src="output.png" width="85%" alt="Application Homepage">
</p>

---

## 📊 Available Metrics

The application supports the following military parameters:

| Metric | Description |
|---|---|
| Power Index | Military strength index |
| Defense Budget | National defence expenditure |
| GDP (PPP) | Gross Domestic Product (Purchasing Power Parity) |
| Total Manpower | Available military manpower |
| Active Personnel | Active military personnel |
| Total Aircraft | Total military aircraft |
| Naval Assets | Total naval assets |
| Tanks | Total military tanks |
| External Debt | Country's external debt |

---
## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Web Framework | Streamlit |
| Web Scraping | BeautifulSoup |
| HTTP Requests | Requests |
| Data Processing | Pandas |
| Frontend Styling | HTML, CSS |
| Data Export | CSV |

---

## ⚙️ Getting Started

```bash
git clone https://github.com/<your-username>/Global-Military-Power-Analysis.git
cd Global-Military-Power-Analysis
pip install -r requirements.txt
streamlit run app.py
```

The app opens at http://localhost:8501. 

---

## ⚙️ Project Structure

```
.
├── app.py             # Streamlit app: UI, scraper and table
├── background.jpg     # Page background
├── side.png           # Side overlay image
├── requirements.txt   # Python dependencies
└── .gitignore
```
---

## ⚠️ Limitations

- The scraper depends on Global Firepower's page layout. If the site changes or blocks requests, the country list or values may come back empty.
- Data is not cached, so each table generation makes one request per selected country.

---

## 🎯 Conclusion

Global Military Power Analysis provides an interactive way to explore and compare military capabilities across countries. It combines web scraping, data processing, and Streamlit to turn publicly available military statistics into meaningful comparisons.

---

<p align="center">
  <i>Explore Global Defence Capabilities Through Data.</i>
</p>
