# Brookpoint Retail & E-commerce Demo (Power BI)

A Power BI portfolio project by **Malhar Pawar, Brookpoint Analytics**. Built as a Power BI Project (PBIP) with a TMDL semantic model and a PBIR report, so every table, measure and visual is plain text under Git.

> All data is **fictional**. "Larkfield Home & Living" is a made-up multi-channel home-goods retailer. No client data is used.

## What's inside
| | |
|---|---|
| **Data** | 9 CSV files in `data/`: ~268k order lines, Jan 2024 to Nov 2026, across 4 channels (Stores, Website, Marketplace, Mobile App), 5 US regions, 137 products in 6 categories, plus returns, month-end inventory and monthly targets |
| **Semantic model** | Star schema: 5 dimensions, 4 fact tables, 13 relationships, 42 DAX measures in 8 display folders (sales, profitability, time intelligence, targets, channels and customers, returns, inventory) |
| **Report** | 4 pages, 1280 x 720, Brookpoint theme: Executive Overview, Products & Categories, Channels & Customers, Inventory & Returns |

Headline numbers in the demo data (Jan to Nov 2026): net sales $21.3M, +16.5% year on year, 2.4% ahead of target, gross margin 48.6%, digital share 56.5% (up from 45.7% in 2024), unit return rate 4.1%.

## Folder layout
```
BrookpointRetail.pbip
BrookpointRetail.SemanticModel/   definition.pbism, .platform, definition/*.tmdl
BrookpointRetail.Report/          definition.pbir, .platform, definition/pages/..., StaticResources/ (theme)
data/                             CSV source files
```

## Publish from a Mac (no Power BI Desktop needed)
1. **Create a public GitHub repo** named `brookpoint-retail-demo` and upload this whole folder to it (the data is fictional, so public is fine).
2. **Data location.** The model reads the CSVs from this repo (`DataFolderUrl` in `expressions.tmdl`). If you fork or rename the repo, update it there or in the service under semantic model **Settings > Parameters**.
3. **Create a workspace** in the Power BI service on a Fabric trial, Fabric capacity, Premium Per User or Premium capacity (Git integration needs one of these).
4. **Connect the workspace to Git:** Workspace settings > Git integration > GitHub > choose the repo, branch `main`, folder `/` > Connect and sync. The semantic model and report appear in the workspace.
5. **Set credentials and refresh:** open the semantic model's Settings > Data source credentials > Web > Edit, choose **Anonymous** and privacy level **Public**, then select **Refresh now**.
6. **Open the report.** For a public portfolio link, use File > Embed report > **Publish to web** (if your tenant allows it), or take screenshots for Upwork.

On Windows, you can also open `BrookpointRetail.pbip` directly in Power BI Desktop.

## How it was built
Generated and validated from Claude Code on Linux/macOS: every report file is checked against Microsoft's published PBIR JSON schemas, and the TMDL model is parsed with Microsoft's Tabular Object Model library (0 errors).
