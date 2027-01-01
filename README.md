# Indian FMCG Retail Sales Analysis (2024)

A practical Data Analytics case study built with **Excel (PivotTables)**, **Power BI**, and a plain-English **Word/PDF report** to examine sales, profit margins, stock buffers, and loyalty program performance across 1,00,000 retail invoices.

## Project Snapshot
- **Dataset:** 2024 synthetic Indian FMCG retail dataset (1,00,000 invoices, 3,00,000 units, ₹3.93 Cr total revenue)
- **Scope:** 8 cities, 3 channels (Offline, Omnichannel, Online), 3 store formats (Hyper, Super, Express), 8 categories, and 8 brands
- **Tools:** Microsoft Excel, Power BI Desktop, Microsoft Word

## Repository Contents
- `excel/` — [Download Full 32 MB Excel Workbook (Google Drive)](https://docs.google.com/spreadsheets/d/1SOp8yEE5G95uc6hqLZ4OBQzizbA4wm-j/edit?usp=drive_link&ouid=112131997778949723619&rtpof=true&sd=true)
- `excel/` — Workbook with 4 PivotTable sheets (`1-Brand-Share`, `2-Channel-Profit`, `3-Inventory-Risk`, `4-Loyalty-Check`)
- `powerbi/` — 1-page interactive dashboard (FMCG_sales_Dashboard) and exported screenshot
- `report/` — Indian_FMCG_Retail_2024_Case_Study (and PDF version) 

## Key Findings
- **Brand & Category Share:** Fruits leads overall category revenue (~₹5.0M). In Beverages, Amul moves more units (4,879 units, 12.89% share), while ITC generates slightly higher revenue (₹6,35,310 vs. Amul's ₹6,32,424)—pointing to possible pack-size or pricing differences.
- **Channel & Store Format Profit:** Revenue is fairly even across channels (~₹1.31 Cr each), with Omnichannel slightly ahead overall (₹1,31,62,992; 19.36% average margin). Across channels, the **Super** store format consistently posts strong margin % (up to 19.41%).
- **Inventory & Lead Time:** City-level averages are tightly grouped around ~8.5 days lead time, ~274 stock on hand, and ~49 reorder level—so city averages alone do not flag store-level shortages.
- **Loyalty Check:** Only 29.72% of bills are from loyalty members, with the same average basket size (3 units), a ₹3.03 higher average bill (₹395.48 vs. ₹392.45), and slightly lower average margin % (19.31% vs. 19.35%).

## Important Data Notes & Caveats
- Kept the **2024** dataset label rather than renaming it to 2026/2027 so data provenance stays accurate.
- No `Customer_ID` column exists, so `Count of Invoice_ID` represents bills/invoices—not unique shoppers.
- `Margin_%` is aggregated as **Average** (19.34%), not Sum.
- Blank `Customer_Age` rows were kept so total revenue was not understated.

## Recommendations
1. Focus promotional attention on **Omnichannel Super** stores to protect margins without dropping existing channels.
2. Rework loyalty rewards toward larger baskets (for example, 5+ units) or higher-margin items instead of small repeat bills.
3. Add store- and SKU-level stock alerts below `Reorder_Level` rather than relying only on city roll-ups.
4. Collect `Customer_ID` and pack-size details in future tracking to measure repeat buyers and pack economics properly.

## Dashboard Preview
Add your final Power BI screenshot here:

<img width="574" height="325" alt="Screenshot 2027-01-01 135023" src="https://github.com/user-attachments/assets/5f1c8d11-a05d-4811-82e6-4750ec9c2711" />

<img width="939" height="389" alt="image" src="https://github.com/user-attachments/assets/61bc6fe3-9a14-40b4-9783-7bcbd5588fc1" />

<img width="959" height="350" alt="image" src="https://github.com/user-attachments/assets/4523492b-ad45-4dc0-8bde-8c6e60da7c06" />

<img width="946" height="416" alt="image" src="https://github.com/user-attachments/assets/4f7a2945-4886-4a98-8e7a-bbd1b3186c6f" />

<img width="659" height="391" alt="image" src="https://github.com/user-attachments/assets/979db1fb-9792-4afd-9f99-f6597ef30e4a" />





```[cite: 1, 2, 3, 4, 5, 6, 7, 8]
