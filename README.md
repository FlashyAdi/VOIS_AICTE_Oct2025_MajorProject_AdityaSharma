# 🎬 Netflix Data Analysis

## 📖 Overview
This project analyzes the **Netflix Dataset** to explore global content trends such as **Movies vs TV Shows distribution**, **popular genres**, **country-wise contributions**, and **release trends** over the years.  
The goal is to uncover insights about Netflix’s catalog that help understand its content diversity and evolution.

---

## 🎯 Objectives
The main objectives of this project are:

1. Compare the number of **Movies vs TV Shows** released on Netflix each year.  
2. Identify the **most popular genres** available on the platform.  
3. Analyze **country-wise content distribution** and highlight top contributing countries.  
4. Visualize **global Netflix content spread** using an interactive choropleth map.  
5. Observe **trends of popular genres** over time.

---

## 🧩 Dataset Information
- **File:** `Netflix Dataset.csv`  
- **Rows:** Varies (~8,000 records)  
- **Columns:**
  - `Title` – Name of the movie or TV show  
  - `Director` – Director’s name (if available)  
  - `Cast` – Main actors involved  
  - `Country` – Country of origin  
  - `Release_Date` – Date when content was released on Netflix  
  - `Category` – Type of content (Movie / TV Show)  
  - `Type` – Genre list  
  - `Rating` – Age rating (e.g., TV-MA, PG-13, etc.)

---

## ⚙️ Technologies Used
- **Python 3**
- **Libraries:**  
  `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly.express`
- **Environment:** Google Colab / Jupyter Notebook

---

## 🧹 Data Cleaning
Steps performed before analysis:
- Converted `Release_Date` to datetime format.  
- Extracted `Year` from release date.  
- Filled missing values in columns like `Director`, `Cast`, `Country`, and `Rating` with `"Unknown"`.  
- Created a new column **`Main_Genre`** (first genre from the `Type` column).  

---

## 📊 Exploratory Data Analysis (EDA)
The following visualizations were created:

1. **Movies vs TV Shows per Year**  
   – Line chart showing annual content growth by category.

2. **Top 10 Genres on Netflix**  
   – Bar chart of the most frequent genres.

3. **Movies vs TV Shows by Country (Top 10)**  
   – Stacked bar chart comparing content distribution among leading countries.

4. **Choropleth Map**  
   – Interactive Plotly world map highlighting total content per country.

5. **Genre Trends Over Time**  
   – Line chart tracking growth of top 5 popular genres across years.

---

## 🧠 Key Insights
- Netflix’s catalog is dominated by **Movies**, though **TV Shows have grown rapidly** in recent years.  
- **Documentaries, Dramas, and Comedies** are the most frequent genres.  
- **United States, India, United Kingdom, Canada, and Japan** are top content-producing countries.  
- The global content spread visualization shows Netflix’s strong presence across multiple regions.  
- Genre trend analysis reveals a **steady increase in TV Shows and Documentary content** over the years.

---

## 💡 Conclusion
This analysis provides a clear picture of Netflix’s global content landscape.  
It helps understand how the platform has expanded its catalog over time, diversified genres, and strengthened its international presence.

---

## 🚀 How to Run
1. Open [Google Colab](https://colab.research.google.com/).  
2. Upload the notebook file **`Netflix_Analysis.ipynb`**.  
3. Upload the dataset **`Netflix Dataset.csv`** when prompted.  
4. Run all cells sequentially to generate the charts and insights.

---
