<a id="top"></a>

<div align="center">

<a href="#dashboard-preview">
  <img src="banner.png" alt="Netflix Content Analysis Dashboard Banner" width="100%" />
</a>

<br /><br />

**[Dashboard Preview](#dashboard-preview)** &nbsp;·&nbsp; **[Global vs. India](#global-vs-india)** &nbsp;·&nbsp; **[Rankings Explorer](#rankings-explorer)** &nbsp;·&nbsp; **[Data Model](#data-model)** &nbsp;·&nbsp; **[Run Locally](#run-locally)** &nbsp;·&nbsp; **[Download .pbix](https://github.com/Abi-1429/netflix-powerbi-dashboard/raw/main/netflix.pbix)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/abi-data-analyst)**

</div>

---

An end-to-end **Power BI Desktop** portfolio dashboard analyzing **8,807 Netflix titles** across **122 producing nations** (`1925–2021`). Built with a dark visual identity, dynamic country-level slicers, auto-updating uppercase DAX chart titles, and live **Key Insights** narrative cards.

> **Interactive tip:** Hover over the **pie charts** for exact counts, click any **dashboard preview** to zoom full-size, and use the **`▶`** toggles below to explore Top 10 rankings and setup steps.

---

<a id="dashboard-preview"></a>
## Dashboard Preview

<table>
  <tr>
    <td width="50%" align="center">
      <b>Global Overview — All Countries</b><br /><br />
      <a href="all_countries.png">
        <img src="all_countries.png" alt="Global Overview - All Countries" width="100%" />
      </a><br />
      <sub><code>8,807</code> titles · <code>69.6%</code> Movies · Peak <b>2019</b> (<code>2,016</code> added)</sub>
    </td>
    <td width="50%" align="center">
      <b>Filtered View — India</b><br /><br />
      <a href="single_country_view.png">
        <img src="single_country_view.png" alt="Filtered View - India" width="100%" />
      </a><br />
      <sub><code>1,046</code> titles · <code>92.0%</code> Movies · Peak <b>2018</b> (<code>349</code> added)</sub>
    </td>
  </tr>
</table>

<details>
<summary><b>Open Full-Width Screenshots (100% Zoom)</b></summary>

<br />

**Global Overview (`All Countries`)**

<a href="all_countries.png">
  <img src="all_countries.png" alt="Netflix Dashboard - Global Full View" width="100%" />
</a>

<br />

**Dynamic Country View (`India`)**

<a href="single_country_view.png">
  <img src="single_country_view.png" alt="Netflix Dashboard - India Full View" width="100%" />
</a>

</details>

---

<a id="global-vs-india"></a>
## Global vs. India — Content Split

Hover over either chart to inspect the exact split interactively.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"pie1": "#E50914", "pie2": "#564D4D", "pieTitleTextColor": "#E50914", "pieSectionTextColor": "#FFFFFF", "pieLegendTextColor": "#777777", "pieStrokeColor": "#141414", "pieStrokeWidth": "2px"}}}%%
pie showData
    title Global Catalog Split (8,807 Titles)
    "Movies (69.6%)" : 6131
    "TV Shows (30.4%)" : 2676
```

```mermaid
%%{init: {"theme": "base", "themeVariables": {"pie1": "#E50914", "pie2": "#564D4D", "pieTitleTextColor": "#E50914", "pieSectionTextColor": "#FFFFFF", "pieLegendTextColor": "#777777", "pieStrokeColor": "#141414", "pieStrokeWidth": "2px"}}}%%
pie showData
    title India Catalog Split (1,046 Titles)
    "Movies (92.0%)" : 962
    "TV Shows (8.0%)" : 84
```

| Metric | Global (`All`) | India (`Filtered`) | Takeaway |
| :--- | :---: | :---: | :--- |
| **Total Titles** | `8,807` | `1,046` | India accounts for **~11.9%** of catalog (#2 worldwide) |
| **Movies** | `6,131` (**69.6%**) | `962` (**92.0%**) | **+22.4 pp** stronger movie skew in India |
| **TV Shows** | `2,676` (**30.4%**) | `84` (**8.0%**) | Movie-dominant licensing & originals footprint |
| **Producing Nations** | `122` | `1` | Multi-country titles split via dimension table |
| **Addition Peak Year** | **2019** (`2,016`) | **2018** (`349`) | India peaked a year ahead of global additions |
| **Leading Genre** | International Movies (`2,752`) | International Movies (`864`) | Dramas ranks #2 in both views (`2,427` / `662`) |

---

<a id="rankings-explorer"></a>
## Rankings Explorer

Click any section below to expand visual bar rankings extracted directly from the dashboard.

<details>
<summary><b>Top 10 Producing Countries (Global)</b></summary>

| # | Country | Visual Share | Titles | Share |
| :---: | :--- | :--- | :---: | :---: |
| 1 | **United States** | `███████████████` | `3,690` | `41.9%` |
| 2 | **India** | `████░░░░░░░░░░░` | `1,046` | `11.9%` |
| 3 | **United Kingdom** | `███░░░░░░░░░░░░` | `806` | `9.2%` |
| 4 | Canada | `██░░░░░░░░░░░░░` | `445` | `5.1%` |
| 5 | France | `██░░░░░░░░░░░░░` | `393` | `4.5%` |
| 6 | Japan | `█░░░░░░░░░░░░░░` | `318` | `3.6%` |
| 7 | Spain | `█░░░░░░░░░░░░░░` | `232` | `2.6%` |
| 8 | South Korea | `█░░░░░░░░░░░░░░` | `231` | `2.6%` |
| 9 | Germany | `█░░░░░░░░░░░░░░` | `226` | `2.6%` |
| 10 | Mexico | `█░░░░░░░░░░░░░░` | `169` | `1.9%` |

*Co-productions are counted against each associated nation; US share matches the dashboard's `41.9%` insight card.*

</details>

<details>
<summary><b>Top 10 Genres / Categories (Global)</b></summary>

| # | Genre / Category | Volume | Titles |
| :---: | :--- | :--- | :---: |
| 1 | **International Movies** | `████████████` | `2,752` |
| 2 | **Dramas** | `███████████░` | `2,427` |
| 3 | **Comedies** | `███████░░░░░` | `1,674` |
| 4 | International TV Shows | `██████░░░░░░` | `1,351` |
| 5 | Documentaries | `████░░░░░░░░` | `869` |
| 6 | Action & Adventure | `████░░░░░░░░` | `859` |
| 7 | TV Dramas | `███░░░░░░░░░` | `763` |
| 8 | Independent Movies | `███░░░░░░░░░` | `756` |
| 9 | Children & Family Movies | `███░░░░░░░░░` | `641` |
| 10 | Romantic Movies | `███░░░░░░░░░` | `616` |

</details>

<details>
<summary><b>Top 10 Directors (Global)</b></summary>

| # | Director | Titles |
| :---: | :--- | :---: |
| 1 | **Rajiv Chilaka** | `22` |
| 2 | **Jan Suter** | `21` |
| 3 | **Raúl Campos** | `19` |
| 4 | Marcus Raboy | `16` |
| 5 | Suhas Kadav | `16` |
| 6 | Jay Karas | `15` |
| 7 | Cathy Garcia-Molina | `13` |
| 8 | Jay Chapman | `12` |
| 9 | Martin Scorsese | `12` |
| 10 | Youssef Chahine | `12` |

</details>

<details>
<summary><b>India Deep-Dive (Genres, Content Ratings & Directors)</b></summary>

**Top 10 Genres in India**

| # | Genre | Volume | Titles |
| :---: | :--- | :--- | :---: |
| 1 | **International Movies** | `████████████` | `864` |
| 2 | **Dramas** | `█████████░░░` | `662` |
| 3 | Comedies | `████░░░░░░░░` | `323` |
| 4 | Independent Movies | `██░░░░░░░░░░` | `167` |
| 5 | Action & Adventure | `██░░░░░░░░░░` | `137` |
| 6 | Romantic Movies | `██░░░░░░░░░░` | `120` |
| 7 | Music & Musicals | `█░░░░░░░░░░░` | `96` |
| 8 | Thrillers | `█░░░░░░░░░░░` | `92` |
| 9 | International TV Shows | `█░░░░░░░░░░░` | `66` |
| 10 | Horror Movies | `█░░░░░░░░░░░` | `35` |

**Content Ratings in India (Top 10 Shown)**

| Rating | Distribution | Titles |
| :--- | :--- | :---: |
| **TV-14** | `████████████` | `572` |
| **TV-MA** | `██████░░░░░░` | `266` |
| **TV-PG** | `███░░░░░░░░░` | `144` |
| TV-Y7 | `█░░░░░░░░░░░` | `17` |
| PG-13 | `█░░░░░░░░░░░` | `11` |
| TV-G | `█░░░░░░░░░░░` | `10` |
| NR | `█░░░░░░░░░░░` | `7` |
| PG | `█░░░░░░░░░░░` | `7` |
| TV-Y | `█░░░░░░░░░░░` | `6` |
| R | `█░░░░░░░░░░░` | `5` |

**Top Directors in India** *(includes 6-title ties)*

- **9 titles:** Anurag Kashyap, David Dhawan
- **8 titles:** Umesh Mehra
- **7 titles:** Dibakar Banerjee, Priyadarshan, Ram Gopal Varma
- **6 titles:** Anees Bazmee, Ashutosh Gowariker, Imtiaz Ali, Karan Johar, Rajkumar Santoshi, Sooraj R. Barjatya, Zoya Akhtar

</details>

---

<a id="data-model"></a>
## Data Model & Architecture

```mermaid
flowchart LR
    C["Dim_Countries"] --> F["Fact_Titles<br/>Type · Country · Rating<br/>date_added · Duration"]
    D["Dim_Directors"] --> F
    G["Dim_Genres"] --> F
    AX["Chart_Axis"] --> V["Top 10 & Trend<br/>Visuals"]
    F --> S["Slicers<br/>Country · Rating · Type · Year"]
    F --> KPI["KPI Cards &<br/>Donut Split"]
    F --> V
    F --> INS["Dynamic Titles &<br/>Key Insights Cards"]

    classDef dim fill:#242429,stroke:#666666,color:#FFFFFF,stroke-width:1px
    classDef fact fill:#B81D24,stroke:#E50914,color:#FFFFFF,stroke-width:2px
    classDef ui fill:#141418,stroke:#E50914,color:#FFFFFF,stroke-width:1px

    class C,D,G,AX dim
    class F fact
    class S,KPI,V,INS ui
```

### What's Built In
- [x] **Multi-slicer interactivity:** Country dropdown, Rating dropdown, `Movie` / `TV Show` buttons, Release Year slider (`1925–2021`)
- [x] **Dynamic uppercase DAX titles:** Auto-switch wording per selection (`Title Top Countries`, `Title Top Genres`, `Title Top Directors`, `Title Content Growth`) using `HASONEVALUE`, `SELECTEDVALUE`, and `UPPER`
- [x] **Automated executive insight cards:** Content Distribution, Content Growth, Top Contributor, and Genre Leader refresh live on every filter change
- [x] **Netflix-inspired dark UI:** Clean charcoal palette with crimson accents and clutter-free visual spacing
- [ ] **Next up:** Drill-through title details page & AI-assisted summary visuals

---

<a id="run-locally"></a>
## Run Locally

<details>
<summary><b>How to open <code>netflix.pbix</code> in Power BI Desktop (3 Steps)</b></summary>

1. Download [`netflix.pbix`](https://github.com/Abi-1429/netflix-powerbi-dashboard/raw/main/netflix.pbix) from this repository.
2. Open it in **Power BI Desktop** (free on Windows via Microsoft Store).
3. Use the left **Filters** panel to slice by Country, Rating, Type, or Release Year and watch KPIs, titles, and **Key Insights** cards update dynamically.

</details>

| File | Purpose |
| :--- | :--- |
| [`netflix.pbix`](netflix.pbix) | Interactive Power BI Desktop report file |
| [`banner.png`](banner.png) | Dark-themed README hero banner |
| [`all_countries.png`](all_countries.png) | Full global dashboard snapshot |
| [`single_country_view.png`](single_country_view.png) | Filtered India dashboard snapshot |

---

<div align="center">

**Abirami M** — Data Analyst  
<sub>SQL · Python · Advanced Excel · Power BI · Tableau</sub>

[Download .pbix](https://github.com/Abi-1429/netflix-powerbi-dashboard/raw/main/netflix.pbix) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/abi-data-analyst) &nbsp;·&nbsp; [GitHub](https://github.com/Abi-1429) &nbsp;·&nbsp; [Back to Top ↑](#top)

</div>
