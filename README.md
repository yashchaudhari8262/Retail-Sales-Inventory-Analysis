# 🛍️ Retail Sales & Inventory Analysis

A Python data analysis project that explores retail transaction data to understand sales performance across product categories, shopping malls, payment methods, customer demographics and time.

---

## 📌 Project Overview

This project analyses **99,457 retail transactions** from multiple shopping malls (2021–2023). Using Python, the data is cleaned, explored and visualised to uncover business insights that can help with marketing, customer targeting and product planning.

> **Note:** The dataset contains no stock-in or closing-stock information, so the "inventory" side of the analysis is limited to **quantity sold**. A full inventory analysis would need separate stock data.

---

## 📂 Dataset

**File:** `retail_store_sales.csv`

| Column | Description |
|---|---|
| `invoice_no` | Unique invoice number |
| `customer_id` | Customer identifier |
| `gender` | Customer gender |
| `age` | Customer age |
| `category` | Product category |
| `quantity` | Number of items sold |
| `price` | Price per item |
| `payment_method` | Payment method used |
| `invoice_date` | Date of the transaction (DD/MM/YYYY) |
| `shopping_mall` | Mall where the purchase was made |

- **Rows:** 99,457
- **Columns:** 10
- **Missing values:** 0
- **Duplicate records:** 0

---

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

---

## 🔍 Analysis Steps

1. Import libraries and load the dataset
2. Inspect data (head, tail, shape, info, missing and duplicate values)
3. Convert `invoice_date` to datetime format
4. Statistical summary using `describe()`
5. Create a `total_sales` column (`quantity × price`)
6. Category-wise sales analysis
7. Monthly and yearly sales trends
8. Payment method analysis
9. Shopping mall-wise sales
10. Gender-wise sales analysis
11. Age group analysis
12. Category-wise sales by gender
13. Average purchase value
14. Correlation analysis
15. Top customers by spending

---

## 📊 Key Insights

- **Top category:** Clothing is the highest revenue-generating category (about 114 million in sales).
- **Best mall:** Mall of Istanbul leads with about 50.87 million in total sales.
- **Payment method:** Cash is the most used payment method, accounting for 44.7% of transactions.
- **Gender:** Female customers contribute 59.7% of total sales.
- **Age group:** The 56+ age group is the highest-spending segment.
- **Sales trend:** Sales were stable between 2021 (~114.56M) and 2022 (~115.44M). 2023 shows lower sales (~21.51M) because the dataset covers only part of that year.

---

## ✅ Conclusion

Clothing, Mall of Istanbul, cash payments and female customers drive the largest share of sales in this dataset. These findings can help the business improve marketing, target the right customer groups and plan product promotions. With additional stock-in and closing-stock data, the project could be extended into a complete inventory analysis.

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/yashchaudhari8262/-Retail-Sales-Inventory-Analysis.git
   ```
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Keep `retail_store_sales.csv` and the notebook in the same folder.
4. Open the notebook in Jupyter Notebook, VS Code or Google Colab and run the cells from top to bottom.

---

## 📁 Repository Structure

```
├── README.md
├── retail_store_sales.csv
├── Retail_Sales_Analysis.ipynb
└── Retail_Sales_Analysis.html
```

---

## 🔮 Future Improvements

- Add real stock-in / closing-stock data for full inventory analysis
- Build an interactive Power BI dashboard
- Add customer segmentation and sales forecasting

---

## 👤 Author

**Yash Chaudhari**

- GitHub: [yashchaudhari8262](https://github.com/yashchaudhari8262)
- LinkedIn: [Yash Chaudhari](https://www.linkedin.com/in/yash-chaudhari-078b41375)
