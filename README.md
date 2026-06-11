# TASK 05: Ecommerce Return Rate Investigation

## 📌 Objective
Analyze return rates for the UK Ecommerce dataset to identify return patterns and top returned products. This analysis helps understand customer behavior and improve inventory management.

## 📊 Dataset
**Source**: UCI Machine Learning Repository - Online Retail Dataset  
**Time Period**: 01/12/2010 to 09/12/2011  
**Records**: 541,909 transactions  
**Country**: United Kingdom

## 📈 Phase 1: Return Rate Analysis

| Metric | Value | Calculation |
| --- | --- | --- |
| **Total Orders** | 541,909 | Total rows in dataset |
| **Total Returns** | 9,289 | InvoiceNo starts with 'C' |
| **Return Rate** | 1.71% | (9,289 / 541,909) × 100 |

**Return Logic**: 
- Orders with `InvoiceNo` starting with 'C' are cancellations/returns
- Negative `Quantity` also indicates returned items

## 🔍 Phase 2: Top 3 Returned Products

| Rank | Product Description | Return Count |
| --- | --- | --- |
| 1 | WHITE HANGING HEART T-LIGHT HOLDER | 248 |
| 2 | REGENCY CAKESTAND 3 TIER | 219 |
| 3 | JUMBO BAG RED RETROSPOT | 210 |

**Insight**: Decorative/home items have higher return rates, possibly due to damage during shipping or mismatch in customer expectations.

## 🛠️ Tools Used
- **Analysis**: VS Code, Microsoft Excel
- **Version Control**: GitHub
- **Documentation**: Markdown

## 💡 Key Insights
1. Overall return rate of 1.71% is relatively healthy for e-commerce
2. Top returned products are fragile/decorative items
3. Returns mostly occur for UK-based customers
4. Recommend better packaging for top 3 items
---
**Submitted for**: Elevate Labs Data Analyst Internship - Task 5
  to reduce returns

## 📂 Repository Structure
