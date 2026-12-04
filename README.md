# BusinessPulse Retail Sales Analysis & 2026 Forecast (2022–2025)

End-to-end exploratory data analysis (EDA) and time-series forecasting of **38,000 retail transactions** totaling **₦414.49 million** across five major Nigerian cities (**Lagos, Abuja, Port Harcourt, Ibadan, and Kano**).

🔗 **[View Interactive HTML Report](https://github.io)**  
🌐 **[Visit My Portfolio](https://github.io)**

---

## Project Overview

This project audits, cleans, and analyzes four years of multi-branch retail transaction data to uncover revenue growth drivers, seasonal holiday surges, promotional margin impacts, and inventory stockout risks—followed by a 12-month time-series forecast for **2026**.

### Tech Stack
* **Language:** R
* **Data Wrangling & Dates:** `tidyverse` (`dplyr`, `tidyr`, `stringr`), `lubridate`
* **Time-Series Forecasting:** `forecast` (`ets`, `auto.arima`)
* **Visualization & Reporting:** `ggplot2`, `plotly`, `scales`, `R Markdown`

---

## Key Findings & 2026 Forecast

* **2026 Revenue Forecast (Seasonal ETS `MAM`):** Benchmarking `Seasonal ETS (MAM)` against `auto.arima()` achieved a **5.47% MAPE** (outperforming ARIMA's 6.98%), projecting **₦135.46 million** in total 2026 revenue (**+9.0%** growth over 2025).
* **Inflation-Driven Historical Growth:** Total annual revenue climbed **45.6%** from **₦85.36M** (2022) to **₦124.30M** (2025), driven almost entirely by **46.1% unit price inflation** (average unit price rose from ₦4,116 to ₦6,013) while order volume remained flat (~9,500 orders/year).
* **Regional Market Concentration:** **Lagos (₦138.68M)** and **Abuja (₦112.43M)** generate **60.6%** of total revenue and **56.8%** of transaction volume.
* **Weekend Basket Surge & Holiday Lift:** **Saturday (₦11,815)** and **Sunday (₦12,048)** baskets are **~15% larger** than weekday orders (~₦10,400). **Christmas** drives the highest daily sales spike (**₦373,724/day**, +34.6% above regular days), while **Ramadan** generates the largest total holiday revenue (**₦37.30M**).
* **Promotional Margin Trade-Off:** Promotional transactions (`14.9%` average discount) lift units per basket by **18.4%** (`2.77` vs. `2.34` units) but leave net revenue per order nearly unchanged (`₦10,983` vs. `₦10,891`).
* **Staple Revenue & Stockout Risk:** Bulk food staples—**Rice 10kg (₦70.86M)**, **Rice 5kg (₦53.72M)**, and **Beans 5kg (₦46.12M)**—lead revenue, while **Cooking Oil 1L** (23 stockouts) and **Rice 5kg** (17 stockouts) experience the most frequent zero-stock events.

---

## Strategic Recommendations

1. **Shift from Flat Discounts to Volume Bundles:** Pair high-traffic beverages with staple groceries and use tiered thresholds (*"Buy 3+, get 10% off"*) to protect margins while growing net order value.
2. **Automate Reorder Alerts for High-Risk Staples:** Set safety-stock triggers for **Cooking Oil 1L**, **Rice 5kg**, and **Beans 5kg** ahead of **Christmas** and **Ramadan** demand spikes.
3. **Optimize Weekend & Digital Payment Operations:** Schedule full shelf restocking every Friday evening and ensure peak POS/Bank Transfer uptime ahead of the Saturday–Sunday basket surge.
4. **Standardize Inventory Logging:** Enforce opening-stock scans and consistent unit-of-measure tracking (single items vs. cartons) to eliminate zero-stock logging gaps.

---

## Repository Structure

```text
├── businessPulseAI-Report.Rmd   # Full R Markdown pipeline (cleaning, EDA, Plotly charts & ETS forecast)
├── Retail_sales_data.csv        # Cleaned dataset with imputed values and engineered date features
└── README.md                    # Project summary, forecast metrics, and business recommendations
```

---

## Author

**Adeleke Christopher Olumide**  
Data Analysis • Machine Learning • R & Shiny  
* [Portfolio](https://github.io)  
* [GitHub](https://github.com)
