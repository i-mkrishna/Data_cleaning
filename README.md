# 🧹 Data Cleaning with Power Query — *Practise_1*

## 📘 Project Overview
This project demonstrates a **data cleaning workflow** using **Power Query Editor** in **Microsoft Power BI**.  
The purpose of this practice is to transform messy, unstructured Excel data into a clean, ready-to-analyze dataset.

---

## 📂 Project Structure
```
practise_1/
│
├── applied_steps.png # Screenshot of all Power Query applied steps
├── clean_data.mp4 # Final output video
├── clean_data.pbix # Power BI file containing all transformations
└── messy_data_powerquery.xlsx # Raw dataset before cleaning
```

---

## ⚙️ Tools Used
- **Microsoft Power BI Desktop**
- **Power Query Editor**
- **Microsoft Excel**

---

## 🔁 Data Cleaning Process

Below are the key **Power Query steps** used to clean the dataset:

1. **Source** – Connected to the raw Excel file (`messy_data_powerquery.xlsx`).  
2. **Filtered Rows** – Removed blank and irrelevant rows.  
3. **Removed Other Columns** – Kept only essential columns for analysis.  
4. **Expanded Data** – Flattened any nested tables or records.  
5. **Promoted Headers** – Promoted the first row to become column headers.  
6. **Changed Type** – Adjusted data types (e.g., Text, Date, Number) to ensure consistency. 
7. **Replaced Errors** – Handled invalid or missing values.  
8. **Split Column by Position** – Split combined fields into separate columns for extracting phone number.  
9. **Removed Columns** – Dropped unnecessary columns.  
10. **Renamed Columns** – Applied consistent and descriptive column names.  
11. **Added Prefix** – Added prefixes to column names for clarity (+91- to the phone number).  
12. **Replaced Value** – Standardized specific data values for uniformity.  

📸 **Screenshot of Applied Steps:**


![Power Query Steps](https://github.com/i-mkrishna/Data_cleaning/blob/main/practise_1/applied_steps.png)

🎥 **Video Demo:**  


Watch the data cleaning process in action — [`clean_data.mp4`](https://github.com/i-mkrishna/Data_cleaning/blob/main/practise_1/clean_data.mp4)

---

## 📊 Output Summary
The final dataset (stored in `clean_data.pbix`) is:
- Free of duplicates and errors  
- Consistent in structure and data types  
- Ready for analysis or visualization in Power BI  

---

## 🧩 Key Learnings
- Power Query provides a **step-by-step**, **reproducible** approach to cleaning data.  
- Each transformation is logged, editable, and easy to automate.  
- Once the cleaning logic is defined, it can be applied to future datasets with minimal effort.
