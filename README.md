# Sales & Trade Marketing Analytics Dashboard: Egg Category (Power BI)

An interactive Power BI dashboard that tracks sales and trade marketing performance of an egg product category across regions and sales channels. It answers three business questions:

1. **Which regions are growing, and which are declining?**
2. **Which channel contributes most to revenue?**
3. **How do General Trade and Modern Trade perform in each region?**

> **Data note:** [Choose one and delete the other: *The dataset is simulated for portfolio purposes and does not contain real company data.* / *Data source: ...*]

---

## Dashboard Preview

| Dashboard |
|---|
| ![Dashboard](Dashboard%20look.png) |

**Demo video:** [Link video demo]  
**PDF export:** [https://drive.google.com/file/d/1GB76TC5o943TeLC4yyw-9n4bimletK3K/view?usp=sharing]

---

## Key Insights

- **Sumatera is the only declining region** based on 3-month growth (Growth L3M %), while all other regions are growing.
- **General Trade contributes about 58% of total revenue**, with Modern Trade contributing about 42%.
- The channel-by-region matrix shows growth status per region and per channel, so declining areas can be pinpointed quickly for follow-up.

> Figures reflect the dashboard with no filters applied.

---

## Dashboard Features

| Component | Description |
|---|---|
| **Slicers** | Filter by Period (`Periode`) and Region (`Wilayah`) |
| **KPI Cards** | Total Revenue, Total Volume, Total Promo Cost, Active Outlets |
| **Bar Chart** | Growth L3M % by region, with an insight-style title highlighting the declining region |
| **Donut Chart** | Revenue contribution by channel (General Trade vs. Modern Trade), with a **dynamic title** written in DAX |
| **Matrix** | Growth L3M % and growth status per region, split by channel (General Trade, Modern Trade, Total) |

---

## Data Model (Star Schema)

Two fact tables and four dimension tables.

**Fact tables**

| Table | Columns |
|---|---|
| `Fact_Sales` | Date, Channel, RegionID, SKUID, Revenue_Rp_Juta, Volume_Ribu_Pak, PromoCost_Rp_Juta |
| `Fact_Outlet` | Date, Channel, RegionID, OutletAktif |

**Dimension tables**

| Table | Columns |
|---|---|
| `Dim_Date` | Date, Bulan, BulanNo, Kuartal, Tahun |
| `Dim_SKU` | SKUID, Produk, Kategori, HargaRataRata_Rp_Ribu |
| `Dim_Channel` | Channel, NamaKanal |
| `Dim_Region` | RegionID, Wilayah, Pulau |

**Relationships:** one-to-many from each dimension to the fact tables (`Dim_Date`, `Dim_Channel`, `Dim_Region` to both facts; `Dim_SKU` to `Fact_Sales`).

---

## DAX Measures

Main measures used in the report:

- **Growth L3M %**: 3-month revenue growth compared with the previous period.
- **Status Wilayah**: classifies growth as *Tumbuh* (growing), *Stabil* (stable), or *Perlu tindakan* (needs action).
- **Judul Donat Kanal**: dynamic chart title that picks the top channel and its share of total revenue.

```DAX
Judul Donat Kanal =
VAR TabelKanal =
    ADDCOLUMNS(
        VALUES(Dim_Channel[NamaKanal]),
        "Rev", CALCULATE(SUM(Fact_Sales[Revenue_Rp_Juta]))
    )
VAR Top1 = TOPN(1, TabelKanal, [Rev], DESC)
VAR NamaTop = MAXX(Top1, Dim_Channel[NamaKanal])
VAR RevTop = MAXX(Top1, [Rev])
VAR RevTotal = SUM(Fact_Sales[Revenue_Rp_Juta])
RETURN
    NamaTop & " menyumbang " & FORMAT(DIVIDE(RevTop, RevTotal), "0%") & " dari total revenue"
```

<!-- Add the DAX for Growth L3M % and Status Wilayah here exactly as written in your .pbix -->

---

## Data Preparation

[Fill in only what you actually did, for example: removed duplicates, standardized data types, trimmed text, built the date table, merged lookup tables. Mention Power Query only if you used it.]

---

## Tools

- Power BI Desktop
- DAX
- [Power Query, only if used]

## Repository Contents

```
├── Sales-Trade-Marketing-Dashboard.pbix   # Power BI file
├── images/
│   ├── dashboard.png                      # Dashboard screenshot
│   └── data-model.png                     # Data model screenshot
├── dashboard.pdf                          # PDF export
└── README.md
```

## How to Open

1. Download the `.pbix` file.
2. Open it with **Power BI Desktop** (free, Windows).
3. Use the Period and Region slicers to explore the data.

---

## Author

**Titania Aurera Nur Azima**  
Data Science graduate, Universitas Negeri Surabaya  
[LinkedIn](https://linkedin.com/in/titania-aurera) | [GitHub](https://github.com/Titaniaurera) | titaniaaureraazima@gmail.com
