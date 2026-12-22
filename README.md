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

## What the data says

- **$45,134** in total sales
- The **US makes up 79%** of sales ($35,639)
- **Excelsa** sold the most ($12,306), just ahead of Liberica ($12,054)
- Top customer: **Allis Wilmore**, $317

## Try it

Download [`Coffee Orders.xlsx`](Coffee%20Orders.xlsx) and open the **Dashboard** tab.

**Built with:** Excel (XLOOKUP, INDEX/MATCH, IF, tables, pivot tables, pivot charts, slicers, timeline)
