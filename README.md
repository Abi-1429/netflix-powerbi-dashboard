# Netflix Content Analysis Dashboard (Power BI)

An interactive dark-themed Power BI portfolio dashboard exploring Netflix's global catalog (8,807 titles across 122 producing nations, spanning 1925–2021) with dynamic country-level filtering, automated DAX titles, and live executive insights.

## Dashboard Preview

### Global Overview (All Countries)
![Netflix Dashboard - All Countries](screenshots/all_countries.png)

### Dynamic Country View
![Netflix Dashboard - Single Country](screenshots/single_country_view.png)

## Key Highlights & Metrics
- **Total Catalog:** 8,807 titles (6,131 Movies — 69.6% share | 2,676 TV Shows — 30.4% share)
- **Global Footprint:** 122 producing nations
- **Content Timeline:** Release years 1925–2021; additions tracked from 2008–2021
- **Dynamic Insights Panel:** Auto-updating cards for Content Distribution, Content Growth, Top Contributor, and Genre Leader

## Data Model & Structure
- **Fact Table:** `Fact_Titles` (title metadata, release year, `date_added`, duration, rating)
- **Dimension Tables:** `Dim_Countries`, `Dim_Directors`, `Dim_Genres`

## Dynamic DAX Features
- **Dynamic Uppercase Chart Titles:** Automatically switch between global rankings and single-country titles (`TOP 10 GENRES IN ...`, `TOP 10 DIRECTORS IN ...`, `CONTENT ADDED OVER TIME (...)`) using `HASONEVALUE`, `SELECTEDVALUE`, and `UPPER`
- **Catalog Rank & Share Subtitles:** Calculates each country's catalog rank and filtered share dynamically with `REMOVEFILTERS` and `DIVIDE`
- **Edge-Case Handling:** Supports single-year countries and low-title nations cleanly

## Tools Used
- Power BI Desktop
- DAX (Dynamic Titles, Ranking, Share %, Conditional Formatting)
- Data Modeling (Star-schema-style fact and dimension tables)

## Author
**Abirami M** — Data Analyst  
LinkedIn: [linkedin.com/in/abi-data-analyst](https://www.linkedin.com/in/abi-data-analyst)
```[cite: 5, 14]

**Option A (browser upload)** pannaporinga, illa **Option B (Git commands)** use pannitu ethavathu error vantha screenshot anuppuringala?
