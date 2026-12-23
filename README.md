# Executive KPI Dashboard | Tableau & SQL

**Tableau Desktop · SQL · Excel**

Where should a manager investigate when sales rise but profit falls? This sample dashboard connects annual KPIs to weekly trends, regional sales, product rankings and fulfilment.

[Open the full dashboard image](Dashboard%203.png) · [Sales data](Sale%20Report.csv)

[![Executive dashboard showing sales, profit, quantity, state rankings and fulfilment](Dashboard%203.png)](Dashboard%203.png)

## Reading the 2021 view

The sample shows **sales up 15.9%** and **quantity up 5.25%** versus the previous year, while **profit fell 11.5%**. Maharashtra leads the state revenue ranking.

| Question | Where to look |
| --- | --- |
| When did the trends diverge? | Compare the weekly sales and profit charts for the selected year. |
| Which products drove revenue? | Review the top five categories and top ten SKUs alongside the regional breakdown. |
| Could fulfilment be a factor? | Compare courier status with fulfilment method, then check costs and returns at order level. |

## Validation before making a decision

The sample displays a higher profit total than sales. Reconcile both measures against their source files and confirm units, filters and aggregation before interpreting margin. The dashboard alone cannot establish why profit changed.

This repository provides a static preview and source files. The year selector is shown in the preview and is not interactive on GitHub.
