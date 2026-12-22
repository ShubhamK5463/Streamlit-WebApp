# Global Military Power Analysis

A Streamlit web app that compares the military strength of countries side by side, using data scraped live from [Global Firepower](https://www.globalfirepower.com/).

## Features

- Select any number of countries and metrics
- Fetches current figures from Global Firepower when you click **Generate Table**
- Displays a comparison table in a custom military-themed UI
- Exports the results as CSV

## Metrics

Power Index, Defense Budget, GDP (PPP), Total Manpower, Active Personnel, Total Aircraft, Naval Assets, Tanks, External Debt

## Tech Stack

Python, Streamlit, Requests, BeautifulSoup, pandas

## Getting Started

You need Python 3 and an internet connection.

```bash
git clone https://github.com/<your-username>/Global-Military-Power-Analysis.git
cd Global-Military-Power-Analysis
pip install -r requirements.txt
streamlit run app.py
```

The app opens at http://localhost:8501. Run the command from the project folder, because the images are loaded by relative path.

## Project Structure

```
.
├── app.py             # Streamlit app: UI, scraper and table
├── background.jpg     # Page background
├── side.png           # Side overlay image
├── requirements.txt   # Python dependencies
└── .gitignore
```

## Limitations

- The scraper depends on Global Firepower's page layout. If the site changes or blocks requests, the country list or values may come back empty.
- Data is not cached, so each table generation makes one request per selected country.

## Disclaimer

This project is for educational purposes. It is not affiliated with Global Firepower. The data belongs to its source, so check the site's terms before reusing it.
