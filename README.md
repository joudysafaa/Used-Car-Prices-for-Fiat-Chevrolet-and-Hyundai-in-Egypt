# 🚗 Used Car Prices for Fiat, Chevrolet, and Hyundai in Egypt
A data analysis project exploring the relationship between car features and used car pricing in the Egyptian market.

## 📋 Project Overview
This project was conducted as part of the **Data Analysis Course** at **Egypt University of Informatics** (Computer and Information Systems department). The study investigates how factors such as transmission type, manufacturing year, mileage, and brand influence used car prices in Egypt, focusing specifically on Fiat, Chevrolet, and Hyundai.

**Submitted by:**  
Joudy Mohamed El Bakry — 24-101547  
Amal Tarek Samy — 25-101190  
Salma Wagdi El Sisi — 24-101410  
Hya Mohamed Atia — 24-101286  

**Date:** May 2, 2026

---

## ❓ Research Question
Is there a relationship between car features (transmission type, manufacturing year, and brand) and used car prices in Egypt?

**Hypothesis:** Cars with automatic transmission and newer manufacturing years are more likely to have higher prices.

---

## 🗂️ Repository Contents

| File | Description |
|------|-------------|
| `Used_Car_Prices_for_Fiat_Chevrolet_and_Hyundai_in_Egypt_NOTEBOOK.ipynb` | Jupyter Notebook containing all data cleaning, analysis, and visualizations |
| `Cars.csv` | Raw dataset of used car listings in Egypt |
| `Cars_csv.zip` | Compressed version of the dataset |
| `Used_Car_Prices_for_Fiat_Chevrolet_and_Hyundai_in_Egypt_REPORT.pdf` | Full written report (PDF format) |
| `Used_Car_Prices_for_Fiat_Chevrolet_and_Hyundai_in_Egypt_POSTER.pdf` | Project poster summarizing findings |
| `Proposal_and_dataset.pdf` | Initial project proposal |
| `Egypt_s_Used_Car_Price_Puzzle.mp4` | Video presentation of the project |
| `Contribution_Sheet.docx` | Team contribution breakdown |

---

## 📊 Dataset
- **Source:** [Kaggle — Used Cars in Egypt](https://www.kaggle.com/code/y0usef/used-cars-prediction-in-egypt/input)
- **Sample size:** 14,741 car records
- **Sampling method:** Convenience sampling from online car listings

**Variables Analyzed:**
- Manufacturing Year
- Mileage
- Fuel Type
- Transmission Type (Automatic / Manual)
- Brand (Fiat, Chevrolet, Hyundai)
- Price (in thousands EGP)

---

## 📈 Key Findings
- Average used car price: Mean = 116.6K EGP, Median = 110K EGP
- Automatic cars averaged ~197.8K EGP vs ~76.4K EGP for manual cars
- Hyundai had the highest average price (~155K EGP), followed by Chevrolet (~145K EGP), then Fiat (~50K EGP)
- Strong positive correlation between manufacturing year and price (r ≈ 0.77) — newer cars are significantly more expensive
- 66.9% of cars in the dataset are manual; despite being fewer, automatic cars command nearly 2.6× the price
- T-test p-value ≈ 0.000 → transmission type has a statistically significant effect on price
- ANOVA p-value ≈ 0.000 → brand has a statistically significant effect on price

---

## 🧪 Analysis
The notebook includes:
- Descriptive statistics (mean, median, mode of car prices and manufacturing years)
- Histogram of car price distribution (right-skewed)
- Histogram of manufacturing year distribution
- Bar chart comparing average prices by transmission type
- Bar chart comparing average prices by brand
- Scatter plot of manufacturing year vs. price (key hypothesis chart)
- Pie chart of transmission type distribution
- Hypothesis testing (t-test for transmission, ANOVA for brand, Pearson correlation for year vs. price)

---

## ⚠️ Limitations
- Convenience sampling from online listings only — cars sold offline are not captured
- Listed prices are set by sellers and may not reflect final transaction prices
- Only three brands analyzed — results may not represent the broader Egyptian used car market
- Important factors such as car condition, accident history, and maintenance record were not included in the dataset
- The study identifies association, not causation — other variables may also influence pricing

---

## 🛠️ Tools Used
- Python (Pandas, Matplotlib, Seaborn, SciPy)
- Jupyter Notebook

---

## 📄 License
This project was created for academic purposes at Egypt University of Informatics. All rights reserved by the authors.
