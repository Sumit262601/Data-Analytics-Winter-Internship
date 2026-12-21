# Netflix Content Catalog Analysis
 
A structured analysis of the Netflix content catalog using Google Sheets formulas, Pivot Tables and a dynamic title lookup.
 
- **Data file:** `netflix_titles.csv` (8,807 records)
- **Spreadsheet:** [Netflix Catalog Google Sheet](PASTE_SHEET_LINK_HERE)
 
## Catalog Overview
 
| Metric | Value | Share | Insight |
|---|---|---|---|
| Total titles | 8,807 | 100.0% | Complete dataset |
| Movies | 6,131 | 69.6% | Dominant content type |
| TV Shows | 2,676 | 30.4% | Secondary format with multi-season depth |
| Mean release year | 2014.18 | N/A | Skewed toward the modern era |
| Release span | 1925–2021 | 96 years | Classic to recent titles |
 
## Formulas Used
 
Ten core formulas are in the **Analyse with Formulas** tab. They query `netflix_titles.csv!A2:L8808`.
 
| Function | Cell(s) | Purpose and output |
|---|---|---|
| `COUNTA` | C6 | Counts Show IDs (8,807) |
| `COUNTIF` | C7, C8 | Counts Movies (6,131) and TV Shows (2,676) |
| `SUM` | G8, C23 | Totals formats (8,807) and top 8 ratings (8,447) |
| `AVERAGE` | C9, C24 | Mean release year (2014) and mean titles per rating (1,056) |
| `MIN` | C10 | Earliest release year (1925) |
| `MAX` | C11 | Latest release year (2021) |
| `SUMIF` | C25 | Titles in high-volume ratings (5,367) |
| `XLOOKUP` | H16, H19, H21 | Title, Country and Rating by Show ID |
| `VLOOKUP` | H17, H18, H20 | Type, Director and Release Year by Show ID |
| `IF` | D7, E15:E22, H22 | Labels volume tiers and release eras |
 
### Syntax
 
```
=COUNTA(netflix_titles.csv!A2:A8808)
=COUNTIF(netflix_titles.csv!B2:B8808, "Movie")
=SUM(G6:G7)
=AVERAGE(netflix_titles.csv!H2:H8808)
=MIN(netflix_titles.csv!H2:H8808)
=MAX(netflix_titles.csv!H2:H8808)
=SUMIF(E15:E22, "High Volume", C15:C22)
=IFERROR(XLOOKUP($H$15, netflix_titles.csv!$A$2:$A$8808, netflix_titles.csv!$C$2:$C$8808, "Not Found"), "Not Found")
=IFERROR(VLOOKUP($H$15, netflix_titles.csv!$A$2:$L$8808, 2, FALSE), "Not Found")
=IF(C15>=1000, "High Volume", "Standard")
```
 
## Interactive Title Lookup
 
Enter a Show ID in cell **H15** to retrieve its details. Example for `s1`:
 
| Field | Result |
|---|---|
| Title | Dick Johnson Is Dead |
| Type | Movie |
| Director | Kirsten Johnson |
| Country | United States |
| Release year | 2020 |
| Rating | PG-13 |
| Release era | Recent (2020+) |
 
<!-- Add formula sheet screenshot: ![Formula sheet](Images/formulas.png) -->
 
## Pivot Table Analysis
 
Two Pivot Tables are in the **Pivot Tables** tab, built on `netflix_titles.csv!A1:L8808`.
 
### Q1. How many titles were released by year and content type?
 
**Setup:** Rows = release year (descending), Columns = type, Values = COUNTA of Show ID.
 
| Release year | Movies | TV Shows | Total |
|---|---|---|---|
| 2021 | 277 | 315 | 592 |
| 2020 | 517 | 436 | 953 |
| 2019 | 633 | 397 | 1,030 |
| 2018 | 767 | 380 | 1,147 |
| 2017 | 767 | 265 | 1,032 |
| 2016 | 658 | 244 | 902 |
| 2015 | 398 | 162 | 560 |
 
Releases peaked in **2018** (1,147 titles), followed by 2017 (1,032) and 2019 (1,030).
 
### Q2. How are titles distributed across maturity ratings and content types?
 
**Setup:** Rows = rating, Columns = type, Values = COUNTA of Show ID.
 
| Rating | Movies | TV Shows | Total | Volume tier |
|---|---|---|---|---|
| TV-MA | 2,062 | 1,145 | 3,207 | High Volume |
| TV-14 | 1,427 | 733 | 2,160 | High Volume |
| TV-PG | 540 | 323 | 863 | Standard |
| R | 797 | 2 | 799 | Standard |
| PG-13 | 490 | 0 | 490 | Standard |
| TV-Y7 | 139 | 195 | 334 | Standard |
| TV-Y | 131 | 176 | 307 | Standard |
| PG | 287 | 0 | 287 | Standard |
 
**TV-MA** is the largest category with 3,207 titles (36.4% of the catalog), followed by **TV-14** with 2,160 (24.5%). Together they make up 60.9% of all titles, or 63.5% of the top eight ratings.
 
<!-- Add pivot table screenshot: ![Pivot tables](Images/pivot-tables.png) -->
 
## Key Insights
 
1. **Movies dominate.** They make up nearly 70% of the catalog (6,131 vs. 2,676 TV Shows).
2. **Content is mostly recent.** The mean release year is 2014.18, and title counts peak for release years 2017–2019.
3. **Adult focus.** About 61% of titles are rated TV-MA or TV-14, pointing to a young adult and adult audience.
 