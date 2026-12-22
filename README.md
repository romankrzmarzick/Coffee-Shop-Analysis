# Coffee Sales Dashboard

An Excel dashboard built from a coffee shop's raw order data. Pick a date range, roast type, bag size, or loyalty card status and every chart updates at once.

![Coffee sales dashboard](images/dashboard.png)

## What it shows

- **Total sales over time** for each coffee type (Arabica, Excelsa, Liberica, Robusta)
- **Sales by country** (United States, Ireland, United Kingdom)
- **Top 5 customers** by money spent

## The data

Three sheets: **orders** (1,000 rows, Jan 2019 to Aug 2022), **customers**, and **products**.
The orders sheet started out with just IDs, so most of the work was pulling the rest of the info in.

## How it was built

1. **Filled in the orders sheet.** `XLOOKUP` pulls each customer's name, email, country, and loyalty card status. `INDEX` + `MATCH` pulls the coffee type, roast, size, and price for each product.
2. **Cleaned it up.** `IF` formulas turn short codes like `Ara` and `M` into `Arabica` and `Medium`. Missing emails show as blank instead of `0`. The range became an Excel table so new rows get picked up.
3. **Summarized it.** Three pivot tables: sales by month and coffee type, sales by country, and top 5 customers.
4. **Built the dashboard.** Pivot charts, plus a timeline and three slicers that control all three pivot tables.

## What the data says

- **$45,134** in total sales
- The **US makes up 79%** of sales ($35,639)
- **Excelsa** sold the most ($12,306), just ahead of Liberica ($12,054)
- Top customer: **Allis Wilmore**, $317

## Try it

Download [`Coffee Orders.xlsx`](Coffee%20Orders.xlsx) and open the **Dashboard** tab.

**Built with:** Excel (XLOOKUP, INDEX/MATCH, IF, tables, pivot tables, pivot charts, slicers, timeline)
