<a id="top"></a>

<div align="center">

<a href="#dashboard-preview">
  <img src="banner.png" alt="Netflix Content Analysis Dashboard Banner" width="100%" />
</a>

<br />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,40:1a1a1a,70:8B0000,100:E50914&height=150&section=header&text=THE%20NETFLIX%20CATALOGUE&fontSize=42&fontColor=ffffff&animation=twinkling&fontAlignY=40&desc=A%20Power%20BI%20Portfolio%20Monograph&descAlignY=62&descSize=15&descColor=E50914" width="100%" />

<br />

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Cormorant+Garamond&weight=600&size=26&pause=1400&color=E50914&center=true&vCenter=true&width=760&lines=8%2C807+titles.+122+nations.+One+catalogue.;A+study+in+streaming+geography.;1925+%E2%80%94+2021%2C+in+motion.)](https://git.io/typing-svg)

<br />

<img src="https://img.shields.io/badge/Issue-01-E50914?style=flat-square" />
<img src="https://img.shields.io/badge/Pages-8%2C807-1a1a1a?style=flat-square" />
<img src="https://img.shields.io/badge/Countries-122-1a1a1a?style=flat-square" />
<img src="https://img.shields.io/badge/Edition-2021-1a1a1a?style=flat-square" />
<img src="https://img.shields.io/badge/Built%20with-Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" />

<br /><br />

<sub>**Contents**</sub><br />
[🎬 The Feature](#dashboard-preview) · [🌐 The Comparison](#global-vs-india) · [🏆 The Rankings](#rankings-explorer) · [🧱 The Method](#data-model) · [🚀 The Setup](#run-locally) · [⬇️ The File](https://github.com/Abi-1429/netflix-powerbi-dashboard/raw/main/netflix.pbix)

</div>

---

<br />

## <sub>§ 01</sub> &nbsp; The Lead Story

<table>
<tr>
<td width="62%" valign="top">

### A catalogue, read as a map.

**Netflix's library is not a list. It is a geography** — 8,807 titles, 122 producing nations, and a century of release dates compressed into a single, filterable surface.

This dashboard treats that surface as a **narrative instrument**. Choose a country and the prose responds. The titles change. The insight cards rewrite themselves. The donut re-balances. What you are reading is not a report — it is an *argument about how streaming thinks*.

The design is deliberately quiet: charcoal ground, crimson signal, and enough whitespace to let the numbers speak.

</td>
<td width="38%" valign="top">

> ### “India is **92%** movies. The world is **69.6%**.”
>
> **+22.4 percentage points** of difference, hiding in plain sight between a global view and a single filter click.
>
> <sub>— from the Key Insights card, India view</sub>

<br />

> ### “The peak was **2019**.”
>
> **2,016 titles** added in one year — then a quiet, steady retreat.
>
> <sub>— from the Content Growth card, Global view</sub>

</td>
</tr>
</table>

<br />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:E50914,50:8B0000,100:0d0d0d&height=2&section=header" width="100%" />

<br />

<a id="dashboard-preview"></a>
## <sub>§ 02</sub> &nbsp; The Feature

<table>
  <tr>
    <td width="50%" align="center">
      <sub>PLATE I</sub><br />
      <b>🌍 Global Overview — All Countries</b><br /><br />
      <a href="all_countries.png">
        <img src="all_countries.png" alt="Global Overview - All Countries" width="100%" />
      </a><br />
      <sub><code>8,807</code> titles · <code>69.6%</code> Movies · Peak <b>2019</b> (<code>2,016</code> added)</sub>
    </td>
    <td width="50%" align="center">
      <sub>PLATE II</sub><br />
      <b>🇮🇳 Filtered View — India</b><br /><br />
      <a href="single_country_view.png">
        <img src="single_country_view.png" alt="Filtered View - India" width="100%" />
      </a><br />
      <sub><code>1,046</code> titles · <code>92.0%</code> Movies · Peak <b>2018</b> (<code>349</code> added)</sub>
    </td>
  </tr>
</table>

<details>
<summary><b>🔍 View the plates at full width</b></summary>

<br />

**🌍 Global Overview (`All Countries`)**

<a href="all_countries.png">
  <img src="all_countries.png" alt="Netflix Dashboard - Global Full View" width="100%" />
</a>

<br />

**🇮🇳 Dynamic Country View (`India`)**

<a href="single_country_view.png">
  <img src="single_country_view.png" alt="Netflix Dashboard - India Full View" width="100%" />
</a>

</details>

<br />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,50:8B0000,100:E50914&height=2&section=header" width="100%" />

<br />

<a id="global-vs-india"></a>
## <sub>§ 03</sub> &nbsp; The Comparison

<a href="content_split.png">
  <img src="content_split.png" alt="Global vs India Netflix Content Split Donut Comparison" width="100%" />
</a>

<br /><br />

<table>
<tr>
<td width="50%" align="center">
  <sub>GLOBAL — ALL COUNTRIES</sub><br /><br />
  <h2>69.6%</h2>
  <sub><b>Movies</b> · 6,131 titles</sub><br />
  <sub>TV Shows · 30.4% · 2,676 titles</sub>
</td>
<td width="50%" align="center">
  <sub>INDIA — FILTERED</sub><br /><br />
  <h2>92.0%</h2>
  <sub><b>Movies</b> · 962 titles</sub><br />
  <sub>TV Shows · 8.0% · 84 titles</sub>
</td>
</tr>
</table>

<br />

| Metric | Global (`All`) | India (`Filtered`) | Takeaway |
| :--- | :---: | :---: | :--- |
| **Total Titles** | `8,807` | `1,046` | India accounts for **~11.9%** of the catalog — #2 worldwide |
| **Movies** | `6,131` (**69.6%**) | `962` (**92.0%**) | **+22.4 pp** stronger movie skew in India |
| **TV Shows** | `2,676` (**30.4%**) | `84` (**8.0%**) | A movie-dominant licensing and originals footprint |
| **Producing Nations** | `122` | `1` | Multi-country titles split via a dimension table |
| **Addition Peak Year** | **2019** (`2,016`) | **2018** (`349`) | India peaked a year ahead of the global additions curve |
| **Leading Genre** | International Movies (`2,752`) | International Movies (`864`) | Dramas ranks #2 in both views (`2,427` / `662`) |

<br />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:E50914,50:8B0000,100:0d0d0d&height=2&section=header" width="100%" />

<br />

<a id="rankings-explorer"></a>
## <sub>§ 04</sub> &nbsp; The Rankings

<sub>Four tables, extracted from the dashboard. Expand to read.</sub>

<br />

<details>
<summary><b>🌍 Top 10 Producing Countries (Global)</b></summary>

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

*Co-productions are counted against each associated nation; the US share matches the dashboard's `41.9%` insight card.*

</details>

<details>
<summary><b>🎭 Top 10 Genres / Categories (Global)</b></summary>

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
| 10 | Romantic Movies | `███░░░░░░░` | `616` |

</details>

<details>
<summary><b>🎥 Top 10 Directors (Global)</b></summary>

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
<summary><b>🇮🇳 India Deep-Dive — Genres, Ratings & Directors</b></summary>

**🎭 Top 10 Genres in India**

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

**🔞 Content Ratings in India (Top 10 Shown)**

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

**🎬 Top Directors in India** *(including 6-title ties)*

- **9 titles:** Anurag Kashyap, David Dhawan
- **8 titles:** Umesh Mehra
- **7 titles:** Dibakar Banerjee, Priyadarshan, Ram Gopal Varma
- **6 titles:** Anees Bazmee, Ashutosh Gowariker, Imtiaz Ali, Karan Johar, Rajkumar Santoshi, Sooraj R. Barjatya, Zoya Akhtar

</details>

<br />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,50:8B0000,100:E50914&height=2&section=header" width="100%" />

<br />

<a id="data-model"></a>
## <sub>§ 05</sub> &nbsp; The Method

```text
  Dim_Countries ──┐
  Dim_Directors ──┼──► [ Fact_Titles ] ──► KPI Cards & Donut Split
  Dim_Genres    ──┘      Type · Country · Rating · date_added · Duration
                         │
                         ├──► Interactive Slicers (Country · Rating · Type · Year)
                         ├──► Top 10 & Trend Visuals  ◄── Chart_Axis
                         └──► Dynamic DAX Titles & Live Key Insights Cards
