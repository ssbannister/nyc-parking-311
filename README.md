# The Right People for the Job: Fixing NYC's Parking Complaint Response

[![Website](https://img.shields.io/badge/Website-live-6a51a3?style=for-the-badge&logo=githubpages&logoColor=white)](https://ssbannister.github.io/nyc-parking-311/)
[![Full analysis](https://img.shields.io/badge/Read%20the-full%20analysis-54278f?style=for-the-badge&logo=jupyter&logoColor=white)](https://ssbannister.github.io/nyc-parking-311/nyc_parking_311.html)

New Yorkers file hundreds of thousands of 311 complaints about illegal parking each year, and every one is routed to the NYPD. The workforce that writes nearly all of the city's parking tickets, **Traffic agents**, isn't part of that response. Using every human-issued parking ticket and every 311 parking complaint from 2025, this project maps **where and when complaints and enforcement don't meet**.

[![NYC traffic enforcement](images/cover.jpg)](https://ssbannister.github.io/nyc-parking-311/)

<sub>Cover photo: Metropolitan Transportation Authority, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0), via Wikimedia Commons</sub>

## Key findings

- **Traffic agents wrote 97%** of the 8.1 million human-issued parking tickets in 2025. Police officers, who answer every 311 parking complaint, wrote 3%.
- **Place:** Manhattan receives over 40% of human-issued tickets but generates less than 12% of parking complaints. Precincts **75, 76, 50 and 45** rank high on complaints and low on enforcement.
- **Time:** complaints continue every evening and weekend, after Traffic agents' shifts end. **Saturday and Sunday evenings** are the clearest gap.
- **Outcomes:** only **23%** of 311 parking complaints end in a summons, and **56%** end with no result.

## Project structure

```
nyc-parking-311/
├── nyc_parking_311.ipynb   ← the full analysis (run and saved with outputs)
├── data/                   ← small saved summaries the charts load from
├── images/
│   └── map_preview.png
├── docs/                   ← the built website (GitHub Pages serves this)
├── _quarto.yml             ← website settings
├── styles.scss             ← website styles
├── requirements.txt
└── README.md
```

The full ticket and 311 files (about 5 GB) are **not** in this repository. They are too large for GitHub, and the notebook downloads them from NYC Open Data when needed (see below).

## Run it yourself

1. Clone or download this repository.
2. Install the packages (Python 3.11+):
   ```
   pip install -r requirements.txt
   ```
3. Open `nyc_parking_311.ipynb` and run all cells. With the default settings, every chart loads from the small summaries in `data/`.
4. To rebuild everything from scratch, set these in the notebook's settings cell:
   ```python
   RUN_API = True        # download the ticket and 311 data from NYC Open Data
   REBUILD_CLEAN = True  # re-run the cleaning and all summaries
   ```
   This downloads several GB into `data_large/` and takes about an hour. A free A free Socrata app token from NYC Open Data, saved as the `SOCRATA_APP_TOKEN` environment variable, makes the download faster.

## Data sources

All data comes from [NYC Open Data](https://opendata.cityofnewyork.us/):

| Dataset | ID | Used for |
|---|---|---|
| Parking Violations Issued, Fiscal Year 2025 | `m5vz-tzqv` | T + P tickets, January–June 2025 (plus stragglers) |
| Parking Violations Issued, Fiscal Year 2026 | `9mwx-gamw` | T + P tickets, July–December 2025 (plus late June) |
| 311 Service Requests from 2010 to Present | `erm2-nwe9` | 2025 "Illegal Parking" complaints |
| DOF Parking Violation Codes | `ncbg-6agr` | Violation names and base fine amounts |
| Police Precincts | `y76i-bdw7` | Precinct boundaries |

Fine values are fines **issued** at base amounts, not fines collected.

## Credits

Stefanie Bannister · Final project, Statistics and Urban Data Analysis · Hunter College, Fall 2026

Built with Python (pandas, GeoPandas, Plotly, folium, matplotlib, seaborn) and [Quarto](https://quarto.org).

Developed with assistance from [Claude](https://www.anthropic.com/claude), an AI model made by Anthropic, which helped write the data-cleaning, analysis and visualization code and build the website. The research question, analytical decisions, interpretation and conclusions are the author's.