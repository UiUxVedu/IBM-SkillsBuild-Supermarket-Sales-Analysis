# Supermarket Sales Analysis

**IBM SkillsBuild Data Analytics with AI Internship 2026 — Project Submission**

## Project overview
I analyzed the supermarket transaction dataset supplied for the internship project. The work covers basic data checking, monthly sales, product categories, customer type, city, products and a few practical business recommendations.

## Dataset
The source dataset is the supplied Excel file: **[SUPER MARKET DATA.xlsx](./SUPER%20MARKET%20DATA.xlsx)**.

It contains 500 transaction records and these 13 columns:
`Invoice ID`, `Date`, `Branch`, `City`, `Customer Type`, `Gender`, `Product`, `Category`, `Quantity`, `Unit Price`, `Payment`, `Rating`, `Sales`.

## Files in this submission
- `VedangRaut_SupermarketSalesAnalysis.ipynb` — complete Python/Jupyter Notebook with code, calculations and charts
- `requirements.txt` — Python packages needed to run the notebook
- `VedangRaut_SupermarketSalesAnalysis_ProjectReport.docx` — project report
- `README.md` — project overview and run instructions
- `SUPER MARKET DATA.xlsx` — source dataset included for reproducibility

## How to run
### Google Colab
1. Open Google Colab.
2. Upload `VedangRaut_SupermarketSalesAnalysis.ipynb`.
3. Upload `SUPER MARKET DATA.xlsx`.
4. Run the cells from top to bottom.

### Local Jupyter
1. Install Python 3.
2. Run `pip install -r requirements.txt`.
3. Keep the Excel file and notebook in the same folder.
4. Run `jupyter notebook` and open the notebook.

## Main results
- Total sales: **₹244,411.08**
- Transactions: **500**
- Highest observed monthly sales: **April 2026 — ₹52,569.77**
- Highest-sales category: **Beverages — ₹56,108.24**
- Highest-sales city: **Mumbai — ₹72,469.45**
- Top product by sales: **Cheese — ₹27,906.30**
- Member transaction sales share: **58.51%**

## Important limitation
The dataset ends on July 1, 2026 and contains only seven July transactions. The July total should therefore not be used as proof of a seasonal decline. The analysis is limited to the supplied sample.

There is also no Customer ID, so repeat-customer rate and customer lifetime value cannot be calculated. The dataset does not contain cost, profit, inventory or marketing-spend fields.

## Analysis approach
The notebook keeps observations separate from hypotheses. The three hypotheses are possible explanations only; they are not presented as facts. Recommendations are based on the patterns visible in the supplied data.
