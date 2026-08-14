# 🎬 Netflix Power BI Dashboard

An interactive **Power BI dashboard** built to analyze and visualize the Netflix titles dataset. The dashboard provides insights into Netflix's content library through KPIs, interactive filters, distribution charts, director analysis, and year-wise release trends.

---

## 📊 Dashboard Preview

![alt text](Results/Dashboard.png)

---

## 🎯 Project Objective

The objective of this project is to explore the Netflix content dataset and create an interactive dashboard that helps users understand:

- The total number of titles available on Netflix
- Distribution of content by type
- Number of unique ratings
- Number of titles associated with directors
- Netflix content additions over time
- Year-wise release trends
- Directors with the highest number of Netflix titles
- Changes in Netflix's content library across different years

---

## 🛠️ Tools & Technologies

- **Power BI** – Dashboard development and visualization
- **Power Query** – Data transformation and preparation
- **DAX** – Measures and calculated values
- **CSV** – Source dataset
- **Data Visualization** – Charts, KPI cards, slicers and tables

---

## 📁 Dataset

The project uses the **Netflix Titles Dataset**, containing information about movies and TV shows available on Netflix.

The dataset used in this project contains:

- **8,807 records**
- **10 columns**

### Dataset Columns

| Column | Description |
|---|---|
| `show_id` | Unique identifier for each title |
| `type` | Type of content – Movie or TV Show |
| `title` | Name of the movie or TV show |
| `director` | Director of the title |
| `cast` | Main cast members |
| `country` | Country associated with the title |
| `date_added` | Date the title was added to Netflix |
| `release_year` | Original release year |
| `rating` | Content rating |
| `duration` | Movie duration or number of seasons |

Dataset file:

```text
dataset/netflix_titles-selected-columns.csv
```

---

## 📌 Dashboard Features

### 1. KPI Cards

The dashboard provides high-level metrics including:

- **Total Shows Available:** 8.808K
- **Types of Rating:** 18
- **Director's Contents:** 4.527K
- **Content Types Available:** 3

These KPIs provide a quick overview of the dataset.

---

### 2. Content Distribution

A pie chart displays the distribution of Netflix content by type.

It helps compare:

- Movies
- TV Shows
- Other/blank records

The visualization makes it easy to understand the composition of Netflix's content library.

---

### 3. Top Directors

A table displays directors based on the number of titles associated with them.

This allows users to identify directors who have contributed significantly to the Netflix catalog.

---

### 4. Year-wise Addition to Netflix

The dashboard includes a year-wise visualization showing how many titles were added to Netflix over time.

The visualization indicates a significant increase in Netflix content additions in the later years, particularly from around **2015 onwards**.

---

### 5. Year-wise Releases

A column chart shows the number of Netflix titles by their original release year.

This provides an overview of how the Netflix catalog contains both older and newer content, with a substantial concentration of titles released during the late 2010s and early 2020s.

---

### 6. Release Period Slicer

An interactive date slicer allows users to filter the dashboard according to the **date content was added to Netflix**.

Users can select a specific date range and dynamically analyze the corresponding content.

---

## 🔍 Key Insights

Some observations from the dashboard include:

- Netflix has a significantly larger number of **Movies than TV Shows**.
- The Netflix catalog contains titles across a wide range of **content ratings**.
- The number of titles added to Netflix increased considerably during the **late 2010s**.
- **2018 and 2019** represent particularly strong years for Netflix content additions.
- The catalog contains content released across several decades, while the largest concentration is in more recent years.
- A relatively small number of directors are associated with a large number of titles.

---


## 📂 Project Structure

```text
Netflix-PowerBI-Dashboard/
│
├── README.md
│
├── dashboard/
│   └── Netflix_Dashboard.pbix
│
├── dataset/
│   └── netflix_titles-selected-columns.csv
│
├── screenshots/
│   ├── Dashboard.png
│   ├── KPI_Cards.png
│   ├── Slicer.png
│   ├── visual 1.png
│   └── visual 2.png 
│
└── docs/
    └── Dashboard_Insights.md
```

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open the `.pbix` file using **Microsoft Power BI Desktop**.
3. Explore the interactive dashboard.
4. Use the **Release Period** slicer to filter the analysis.
5. Interact with the charts and visualizations to explore different aspects of the Netflix catalog.

---

## 📈 Skills Demonstrated

This project demonstrates practical skills in:

- Data visualization
- Power BI dashboard development
- Power Query
- Data cleaning and transformation
- DAX
- KPI development
- Interactive filtering
- Data analysis
- Business intelligence
- Dashboard design
- Data storytelling

---

## 💡 Future Improvements

Potential improvements for future versions include:

- Add country-wise content analysis
- Add genre/category analysis
- Add movie vs TV Show comparison
- Add geographic visualizations
- Add rating-wise content trends
- Add duration analysis
- Add advanced drill-through pages
- Improve dashboard theme and accessibility
- Add more interactive navigation and tooltips

---

## 📜 Dataset Reference

The project uses the publicly available Netflix Titles dataset for educational and analytical purposes.

