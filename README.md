# 🎬 Netflix Movie Analysis Project

A data analysis project exploring movie trends, genres, popularity, and voting patterns on Netflix.  
This project provides insights into the types of movies that perform best, the highest-voted films, popularity distributions, and yearly content production trends.

---

## 📌 Table of Contents
- [Project Overview](#project-overview)
- [Dataset Description](#dataset-description)
- [Data Cleaning](#data-cleaning)
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
- [Data Visualization](#data-visualization)
- [Insights](#insights)
- [Conclusion](#conclusion)
- [How to Run](#how-to-run)
- [Requirements](#requirements)

---

## 📢 Project Overview
This project analyzes a Netflix movie dataset to understand:
- Which genres are most common  
- Which movies received the highest votes  
- Which movies are most/least popular  
- Year-wise film production trends  
- Patterns in movie popularity categories  

The goal is to extract meaningful insights that reflect user preferences and platform trends.

---

## 📊 Dataset Description
The dataset includes:
- Movie titles  
- Genres  
- Popularity scores  
- Vote counts & vote averages  
- Release years  
- Additional metadata  

The dataset was provided as a CSV file (`mymoviedb.csv`).

---

## 🧹 Data Cleaning
The following steps were performed:
- Removed null or missing values  
- Corrected inconsistent genre formatting  
- Converted data types (e.g., release year, vote counts)  
- Created additional columns (e.g., popularity categories)  
- Filtered out incomplete records  

---

## 🔍 Exploratory Data Analysis (EDA)
EDA involved:
- Identifying top genres  
- Finding highest voted and most/least popular films  
- Visualizing year-wise film production  
- Understanding vote average and popularity distributions  

---

## 📈 Data Visualization
Visualizations included:
- Genre frequency bar charts  
- Popularity distribution plots  
- Highest-voted movie comparison  
- Year-wise movie production graph  

(All visualizations available in the Jupyter notebook.)

---

## 💡 Insights
- **Drama, Comedy, Action, and Thriller** are the most dominant genres.  
- **Western** is the least common genre, followed by *Documentary*, *TV Movies*, and *Music*.  
- **Spider-Man: No Way Home** has the highest votes, belonging to **Action, Adventure, Science Fiction** genres.  
- Popularity distribution:  
  - **Average** movies appear most frequently  
  - Followed by **Popular**, **Below Average**, and **Not Popular**  
- The least popular movie is **The United States vs Billie Holiday** (Music, Drama, History).  
- **2020** recorded the highest number of movies (~14,000).

---

## 🏁 Conclusion
The analysis reveals strong viewer inclination toward story-driven and action-packed genres. Popular movies are mostly mainstream productions, while niche genres remain limited in exposure. High engagement for movies like *Spider-Man: No Way Home* proves the continued popularity of franchise films. The year 2020 saw an unprecedented rise in movie production, driven by streaming demand.

This project demonstrates how data analytics can provide actionable insights into content performance and platform trends.

---

## ▶ How to Run
1. Clone the repository:  
   ```bash
   git clone https://github.com/mubasher142/netflix-movie-analysis.git
