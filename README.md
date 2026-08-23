# 🏨 Sunset Haven Hotels — Booking Analytics Dashboard

A multi-page interactive Power BI solution providing a comprehensive view of hotel performance across finance, branches, customers, and room services.

**Developed by:** [Sameh Elaraby](https://github.com/samehmohamed2610)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=flat)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=flat)
![Star Schema](https://img.shields.io/badge/Star%20Schema-5C2D91?style=flat)

---

## 📌 Overview

Sunset Haven Hotels operates three branches — Beachfront, Airport, and Downtown — across six US cities. This report consolidates booking, revenue, guest, and room-service data into a single navigable model so management can answer four questions in one place: how is revenue trending, which branch performs best, who are the guests, and which room types deliver the most value.

The report is built on a star schema, cleaned and shaped in Power Query, with all metrics calculated in DAX.

---

## 📈 Headline Numbers

| Metric | Value |
| --- | --- |
| Total revenue | $3.94M |
| Revenue YTD | $374.57K |
| Revenue growth YoY | 23.52% |
| Revenue per booking | $1.97K |
| Total bookings | 2,000 |
| Cancellation rate | 14.65% |
| Avg. guest satisfaction | 5.47 |
| Repeat guests | 595 |
| High satisfaction rate | 31.95% |

---

## 🖥️ Report Pages

### 🧭 Navigation Page

A clean landing page with four buttons linking to the main dashboard pages: Financial and Operational Performance, Branch Performance Analysis, Customer Insights and Loyalty, and Services and Room Analysis.

![Navigation Page](screenshots/0.png)

### 💰 Financial and Operational Performance

Tracks overall financial health through four core KPIs: total revenue, revenue YTD, YoY growth, and revenue per booking.

- **Monthly trend** — separate line charts per branch; Airport peaked at 135K and Beachfront at 143K.
- **Quarterly revenue** — Q2 leads at 1.06M, followed by Q1 (1.04M), Q4 (0.93M), and Q3 (0.91M).
- **Branch comparison table** — revenue, bookings, cancellation rate, and average satisfaction side by side across the three branches.
- **Goal tracking** — monthly revenue area chart shows current performance at 46.20K against a 61.08K goal.
- **Cancellation gauge** — overall rate of 14.65%.

![Financial and Operational Performance](screenshots/1.png)

### 🏨 Branch Performance Analysis

Compares the three branches on revenue, average extras cost (149.41), bookings, and satisfaction.

| Branch | Revenue | Share |
| --- | --- | --- |
| Beachfront | $1.39M | 35.20% |
| Airport | $1.32M | 33.51% |
| Downtown | $1.23M | 31.29% |

An interactive US map plots each branch by location, sized on revenue and colored by average satisfaction.

![Branch Performance Analysis](screenshots/2.png)

### 👥 Customer Insights and Loyalty

Analyzes guest behavior through repeat guest count (595) and high satisfaction rate (31.95%).

- **Repeat guests by month** — combo chart of count and rate, peaking in September at 31.3%.
- **Bookings by gender and age group** — female vs male across five bands (18–25, 26–35, 36–45, 46–55, 56+).
- **Revenue by city** — treemap led by New York ($705.56K), Miami ($660.71K), Orlando ($657.02K), Las Vegas ($655.73K), Chicago ($636.90K), and Los Angeles ($621.50K).

![Customer Insights and Loyalty](screenshots/3.png)

### 🔍 Decomposition Tree

Drill-down analysis of the full $3,937,417.96 in revenue, broken down hierarchically by age group, then gender, then location.

- **Age groups are remarkably even:** 56+ leads at 827K, followed by 18–25 (792K), 46–55 (788K), 36–45 (767K), and 26–35 (762K).
- Within the 18–25 segment, female guests account for 405K against 387K for male guests.
- At city level, Las Vegas (83.4K) and Orlando (81.8K) are the top locations for female 18–25 guests.

![Decomposition Tree](screenshots/4.png)

### 🛏️ Services and Room Analysis

Evaluates room type performance across satisfaction, cancellation, loyalty, and pricing.

| Room type | Avg. satisfaction | Avg. room rate | Avg. extras |
| --- | --- | --- | --- |
| Double | 5.49 | $286 | $152 |
| Suite | 5.48 | $297 | $148 |
| Single | 5.47 | $303 | $152 |
| Penthouse | 5.44 | $291 | $146 |

- Single rooms carry the highest cancellation rate at **16.36%**.
- Suite rooms show the highest loyalty member rate at **38.14%**.

![Services and Room Analysis](screenshots/5.png)

---

## 💡 Key Takeaways

**01 · Branch performance is tight** — the gap between the strongest and weakest branch is under four percentage points of total revenue, so branch-level differences are less useful for targeting than room type or cancellation behavior.

**02 · Cancellations concentrate in single rooms** — at 16.36% against an overall 14.65%, single rooms are the clearest operational lever for recovering lost bookings.

**03 · Suites drive loyalty** — a 38.14% loyalty member rate makes suite guests the natural target for a retention or upgrade program.

**04 · Q3 is the weak quarter** — at 0.91M against Q2's 1.06M, Q3 is the obvious window for promotional pricing.

**05 · Demand is demographically flat** — revenue splits almost evenly across all five age groups, which argues for segmenting by behavior and city rather than by age.

---

## 🛠️ Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Power Query | Data cleansing, shaping, and transformation |
| Power BI | Star-schema data modeling and report design |
| DAX | KPIs, YoY growth, rates, and goal measures |
| Bookmarks & Buttons | Page navigation from the landing page |
| Decomposition Tree | Hierarchical drill-down analysis |

---

## 📁 Repository Structure

```
Sunset-Haven-Hotels-Analytics/
├── data/                          # Raw and cleaned dataset
├── screenshots/                   # Dashboard page exports
├── Sunset_Haven_Hotels.pbix       # Power BI report file
└── README.md
```

---

## ▶️ How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/samehmohamed2610/Sunset-Haven-Hotels-Analytics.git
   ```
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. Open the `.pbix` file.
4. If the data source path differs on your machine, update it under **Transform data → Data source settings**, then refresh.

---

## 👤 Author

**Sameh Elaraby**
GitHub: [@samehmohamed2610](https://github.com/samehmohamed2610)

If this project was useful to you, consider giving the repository a ⭐.
