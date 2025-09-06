# GTC ML Project 1 - Hotel Bookings Data Cleaning & Preprocessing

## 📌 Project Overview
This project is part of the Genius Technology Center ML Course.  
The dataset used is **hotel_bookings.csv**, which contains information about hotel reservations.

The main objective is **data cleaning and preprocessing** to prepare the dataset for future analysis and machine learning tasks.

---

## 🔧 Steps Performed
1. **Data Exploration**
   - Checked dataset shape, columns, and types.
   - Identified missing values and duplicates.

2. **Data Cleaning**
   - Removed duplicate rows.
   - Filled missing values:
     - `children`: replaced with median.
     - `country`: replaced with "Unknown".
     - `agent`: replaced with 0.
     - `company`: replaced with 0.
   - Converted `reservation_status_date` to datetime format.

3. **Preprocessing**
   - One-Hot Encoding for categorical variables.
   - Normalization for numeric columns.

4. **Visualizations**
   - Missing values heatmap.
   - Distribution of guests (adults, children, babies).
   - Hotel types count.
   - Reservation cancellations.
   - Top 10 countries with most reservations.

---

## 📂 Files in Repository
- `hotel_bookings.csv` → Original dataset. 
 
- `Project_Notebook.ipynb` → Google Colab notebook with full code.  
- `README.md` → Project description.  

---

## 🚀 How to Use
1. Open the notebook in Google Colab or Jupyter.  
2. Run all cells to reproduce cleaning and visualizations.  
3. Dataset is ready for further ML projects.  

---

## ✅ Author
**Heba Allah Ibrahim**  
GTC ML Project 1
