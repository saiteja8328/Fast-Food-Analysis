# Fast-Food-Analysis
# Fast Food Nutritional Analysis & McDonald's Diagnostic

## Introduction
- This is a Power BI-based data analytics project (`CDACL-004`) designed to evaluate the nutritional profile of eight major fast-food chains using the `project_food` MySQL dataset.
- The dashboard gives a clear overview of average calories, sodium, protein, fat calorie share, and high-sodium items across chains, followed by a deep-dive diagnostic focused on **McDonald's** (57 menu items).
- It breaks down menu items using clean visuals, KPI cards, a Top 10 highest-calorie bar chart, and a formatted item-level nutritional breakdown table.
- We have used an interactive **Restaurants** slicer on both pages to dynamically filter visuals and explore specific chains.

## Key Metrics
- **All-Chain Averages (Executive Overview):**
  - Average Calories: 530.91
  - Average Sodium: 1,250 mg (1.25K)
  - Average Protein: 27.89 g
  - Fat Calorie Share: 45%
  - High Sodium Item Share: 60%
- **McDonald's Diagnostic (57 Menu Items):**
  - Total Items: 57
  - Average Calories: 640.35
  - Average Sodium: 1,440 mg (1.44K)
  - Fat Calorie Share: 45%

## Key Insights
- Across all eight chains, **McDonald's** has the highest average calories per item (640), followed by Sonic (632) and Burger King (609), while Chick-fil-A averages the lowest (384).
- **Arby's** carries the highest average sodium (1,515 mg), followed closely by McDonald's (1,438 mg) and Sonic (1,351 mg), while Taco Bell averages the lowest (1,014 mg).
- Sonic and Burger King show high average fat and carbohydrates, Subway leads in average carbohydrates with relatively lower fat, and McDonald's maintains the highest average protein across the dataset.
- Inside McDonald's menu, multi-piece shareable packs heavily pull averages upward—led by the *20 piece Buttermilk Crispy Chicken Tenders* (2,430 calories, 141 g fat, 186 g protein, 6,080 mg sodium) and *40 piece Chicken McNuggets* (1,770 calories, 107 g fat, 3,370 mg sodium).
- Among single-serving entrées, bacon-heavy crispy chicken sandwiches and double burgers (such as the *Double Bacon Smokehouse Burger* at 1,130 calories and 1,920 mg sodium) are the top drivers of calories, fat, and sodium.

## Interactive Slicers & Dashboard Overview
- **Interactive Slicers:** We have used a **Restaurants** slicer on both pages so users can click any chain to filter KPI cards and charts dynamically.
- **Page 1 — Executive Overview (`Page 1 Executive Overview.png`):** Displays five top KPI cards (Average Calories, Average Sodium, Average Protein, Fat Calorie Share %, High Sodium Item %), the Restaurants slicer, an Avg Calories by Restaurant bar chart, an Avg Sodium (mg) by Restaurant column chart, and a clustered column chart comparing Fat, Carbs, and Protein across chains.
- **Page 2 — Company Diagnostic Report (`Page 2 Company Diagnostic.png`):** Filtered to McDonald's with four KPI cards (Total Items, Average Calories, Average Sodium, Fat Calorie Share %), a Top 10 Highest-Calorie Items bar chart, a styled Item-Level Nutritional Breakdown table, and a Data Limitation Note.

## Files Included
- `Fast Food Analysis.pbix` — Two-page interactive Power BI dashboard
- `Fast Food Nutritional Analysis & McDonald's Diagnostic.pptx` — Summary presentation deck
- `Fast Food Nutritional Analysis & McDonald's Diagnostic.pdf` — Written diagnostic report
- `Fast Food Analysis Explanation 1.mp4` — 2-minute walkthrough video
- `Page 1 Executive Overview.png` — Screenshot of Page 1 dashboard
- `Page 2 Company Diagnostic.png` — Screenshot of Page 2 dashboard (filtered to McDonald's)

## Data Cleaning & Limitations
- **Database Connection:** Connected Power BI Desktop directly to the `project_food` table in MySQL Workbench.
- **Column Removal:** Dropped the `salad` column due to lack of usable variation.
- **Null Handling:** Kept missing micronutrient values (`vit_a`, `vit_c`, `calcium`) as `null` rather than zero to keep averages accurate.
- **No Pricing Data:** The source dataset does not include a price column, so average dish price cannot be calculated.

## Practical Recommendations
- **Separate Shareable Packs:** Tag multi-piece packs (such as 20-piece tenders and 40-piece nuggets) separately from single entrées on nutritional summaries so customers can judge single-meal calories more accurately.
- **Reduce Sodium in Glazes & Breadings:** Target seasoning and sauce formulations in crispy tenders and smokehouse burgers to bring single-serving sodium closer to the 1,000–1,200 mg range.
- **Highlight Protein-to-Calorie Options:** Promote grilled chicken sandwiches and lower-fat menu items that maintain McDonald's protein strength while reducing fat calorie share below 40%.
