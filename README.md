# Superstore Europe: sales monitoring dashboard and marketing budget story (Tableau)

> **Sintesi in italiano:** una dashboard interattiva per monitorare vendite, profitti e spedizioni di Superstore in Europa (2019-2022) e una Tableau Story che indica dove spostare il budget marketing. Risultato principale: i profitti crescono ogni anno, ma 5 paesi su 15 sono in perdita, con sconti medi intorno al 50%, e 401 prodotti su 1.856 perdono denaro.

Course project, Data Analytics master at ProfessionAI. Built and published with Tableau Public.

**View it online**

- [Overview dashboard](https://public.tableau.com/views/ProjectAndreaPinamonte/Overview)
- [Budget Allocation story](https://public.tableau.com/views/ProjectAndreaPinamonte/BudgetAllocation)

![Overview dashboard](images/overview.png)

## Business question

Superstore wants to replace static spreadsheets with a data-driven way to run its European business:

1. A dashboard to monitor sales over time, profit by country and quantity shipped by delivery mode.
2. A story to decide where to allocate the marketing budget: which products to push, which to reduce, which to drop.

## Data

Order lines of Superstore's European business, provided by the course: 10,000 order lines, 4,596 orders, 15 countries, from 1 January 2019 to 31 December 2022. Fields used: order date, delivery mode, country, category, product, sales, quantity, discount, profit. The data are inside the published Tableau workbook and are not stored in this repository.

| Total | Value |
| --- | --- |
| Sales | 2,938,089 |
| Profit | 372,830 (margin 12.7%) |
| Quantity | 37,773 units |

## Tools

Tableau Public: dashboard with filters, profit map, bar charts, trend line, and a Tableau Story with annotations.

## What the dashboard shows

- **Sales performance over time** with a trend line.
- **Profit by country** on a map.
- **Quantity shipped** by delivery mode and product category.
- **Filters:** year, product category and delivery mode (check boxes). Clicking a country on the map, or a bar in the shipping chart, filters the other charts; a click on an empty area clears it.

## Key findings

**1. Growth.** Sales and profit grow every year: profit goes from 61,376 in 2019 to 128,944 in 2022. The margin does not follow: it stays at 12.9% from 2019 to 2021 and falls to 12.4% in 2022.

**2. Three markets make most of the profit.** United Kingdom (111,900), France (109,029) and Germany (107,323) together generate 88% of the total profit.

**3. Five countries lose money in every year.** Netherlands (-41,070), Sweden (-17,519), Portugal (-8,703), Ireland (-7,392) and Denmark (-4,282). The Netherlands has the worst result in all three categories (furniture, office supplies, technology).

**4. Many products lose money.** 401 of 1,856 products have a negative total profit, for a combined loss of 109,306. The largest losses are Hoover Stove, White (-4,958), Office Star Executive Leather Armchair, Black (-3,067) and Fellowes File Cart, Single Width (-2,431). The most profitable product is Hoover Stove, Red (10,346 profit).

**5. Small markets with high margins.** Austria (26%), Belgium (24%) and Switzerland (29%) have low sales but high margins, so they are candidates for more marketing budget. Italy has sizeable sales (289,710) but a margin of only 7%.

### Extra check, not in the dashboard

The five loss-making countries also have an average discount of about 50% (Denmark, Sweden, Ireland, Portugal, Netherlands: 48% to 51%). Countries with no discount (Austria, Belgium, Finland, Norway, Switzerland) are all profitable, and Italy, at 12%, has the low 7% margin. This is an association found in the data, not proof of cause, but it suggests reviewing the discount policy before interrupting sales in those countries.

## Recommendations of the story

| Action | Where |
| --- | --- |
| Push marketing | United Kingdom, France, Germany; Hoover Stove, Red; products with positive profit and low sales |
| Improve sales | Austria, Belgium, Switzerland (high margins, small volumes) |
| Improve the margin | Italy (sales of 289,710 but margin of 7%) |
| Reduce activity or review conditions | Netherlands, Sweden, Portugal, Ireland, Denmark |
| Stop selling | Hoover Stove, White; Office Star Executive Leather Armchair, Black; Sauder Classic Bookcase, Metal; Barricks Conference Table, Adjustable Height |

![Story: countries comparison](images/story_countries.png)
![Story: negative profit and low sales](images/story_negative_profit.png)

## Limitations

- The dashboard has no filter by product. Filtering by country is done by clicking the map, not with a filter box.
- The five loss-making countries have few orders, so single large orders weigh a lot.
- Data are a course dataset: results describe this dataset, not the real company.
- The discount check is an association; discounts, product mix and shipping costs are not separated.

## Repository structure

```text
images/    screenshots of the dashboard and of the story
README.md
```

The Tableau workbook is not included because it contains a path on a personal computer; use the links above to explore it.

## Author

Andrea Pinamonte - Junior Data Analyst - [GitHub](https://github.com/andreapinamonte) - [Tableau Public](https://public.tableau.com/app/profile/andrea.pinamonte)
