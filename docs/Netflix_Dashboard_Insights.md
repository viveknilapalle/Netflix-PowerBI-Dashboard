# 📊 Netflix Dashboard Insights

This document summarizes the major findings and observations identified from the Netflix titles dataset using the Power BI dashboard.

---

## 1. Dataset Overview

The dataset contains information about movies and TV shows available on Netflix, including their type, title, director, country, date added, release year, rating, and duration.

The dataset contains approximately **8,807 titles** across different content types, ratings, release years, and directors.

---

## 2. Content Type Distribution

The dashboard shows that **Movies make up the majority of Netflix's content catalog**, while TV Shows represent a smaller proportion.

### Observation

- Movies account for approximately **69.61%** of the catalog.
- TV Shows account for approximately **30.38%**.
- This indicates that Netflix's catalog is more heavily focused on movie content than television series.

### Insight

The large proportion of movies suggests that movie content has historically been a major component of Netflix's content library, while TV Shows form a significant but smaller portion.

---

## 3. Content Ratings

The dataset contains **18 different rating categories**.

### Observation

Netflix titles are distributed across multiple audience and age-rating categories.

### Insight

The presence of a wide variety of ratings indicates that Netflix provides content targeted at different audience groups, ranging from children and families to mature audiences.

---

## 4. Director Analysis

The dashboard shows approximately **4.527K director-related records**.

The Top Directors table identifies directors who are associated with multiple titles in the dataset.

### Observation

A relatively small group of directors has contributed multiple titles to the Netflix catalog.

### Insight

This indicates that some directors have a stronger presence in the Netflix content library than others. Director-level analysis can therefore be useful for understanding recurring creators and content production patterns.

---

## 5. Year-wise Addition of Content

One of the most noticeable patterns in the dashboard is the increase in the number of titles added to Netflix over time.

### Key observations

| Year | Approx. Titles Added |
|---|---:|
| 2015 | 0.08K |
| 2016 | 0.43K |
| 2017 | 1.19K |
| 2018 | 1.65K |
| 2019 | 2.02K |
| 2020 | 1.88K |
| 2021 | 1.50K |

### Insight

Content additions increased rapidly between **2015 and 2019**, reaching a peak around **2019**.

After 2019, the number of additions decreased during 2020 and 2021.

This pattern shows the rapid expansion of Netflix's content catalog during the late 2010s.

---

## 6. Year-wise Release Analysis

The Yearwise Releases chart shows the number of titles according to their original release year.

### Observation

The number of titles increases substantially in the later years, with particularly high concentrations around the **2010s and early 2020s**.

### Insight

The catalog contains both older and newer content, but Netflix has a strong representation of relatively recent releases.

The sharp increase in titles around the late 2010s indicates the rapid growth of streaming-oriented content production and acquisition during this period.

---

## 7. Release Period Analysis

The dashboard includes a **date-added slicer** that allows users to select a specific period.

### Insight

The interactive date filter makes it possible to analyze how Netflix's catalog changed over different periods.

For example, users can select a particular range and investigate:

- Number of titles added
- Content type distribution
- Directors
- Release-year patterns
- Other dashboard metrics

This makes the dashboard useful for interactive exploratory analysis rather than only static reporting.

---

## 8. Major Findings

Based on the dashboard, the major findings are:

1. **Movies dominate the Netflix catalog**, representing approximately 69.61% of the available titles.
2. **TV Shows represent approximately 30.38%** of the catalog.
3. Netflix contains content across **18 different rating categories**.
4. The catalog contains titles associated with thousands of directors.
5. Netflix experienced significant growth in content additions between **2015 and 2019**.
6. **2019 recorded the highest number of additions** among the years shown in the dashboard.
7. Content additions declined after 2019, with lower values in 2020 and 2021.
8. The catalog contains content released across several decades, but newer releases form a substantial portion of the dataset.
9. Interactive date filtering allows users to analyze Netflix's catalog across different addition periods.

---

## 9. Business Perspective

From a business intelligence perspective, the dashboard demonstrates how Netflix's content library can be analyzed from multiple dimensions.

### Content Strategy

The dominance of movies suggests that movies have historically represented a major component of Netflix's content offering.

### Content Expansion

The rapid increase in titles added between 2015 and 2019 demonstrates a period of significant catalog expansion.

### Audience Segmentation

The presence of multiple content ratings indicates that Netflix serves a broad range of audience segments.

### Creator Analysis

Analyzing directors can help identify creators with repeated contributions to the platform and potentially support further analysis of creator partnerships and content performance.

---

## 10. Limitations

The analysis has some limitations:

- The dataset does not contain information about **views, watch time, revenue, or user engagement**.
- The number of titles associated with a director does not necessarily indicate the success or popularity of those titles.
- Missing director and country information exists for some records.
- The dataset represents a snapshot of Netflix's catalog rather than continuously updated platform data.
- The analysis focuses primarily on descriptive statistics rather than predictive modeling.

Therefore, the insights should be interpreted as **content-catalog analysis**, rather than a measure of Netflix's business or financial performance.

---

## 11. Possible Future Analysis

The dashboard can be extended with additional analysis such as:

- Country-wise content distribution
- Genre-wise analysis
- Rating-wise trends
- Movie duration analysis
- TV Show season analysis
- Country vs. content type comparison
- Director vs. content type analysis
- Content additions by month
- Top countries producing Netflix content
- Trend analysis using DAX
- Drill-through pages for individual titles

---

## 12. Conclusion

The Power BI dashboard provides an interactive overview of Netflix's content catalog and highlights important trends in content type, ratings, directors, release years, and content additions.

The most significant trend is the rapid expansion of Netflix's catalog during the late 2010s, particularly between **2015 and 2019**.

Overall, this project demonstrates the use of **data cleaning, data transformation, DAX, visualization, KPI creation, interactive filtering, and business intelligence techniques** to transform a raw dataset into an interactive analytical dashboard.