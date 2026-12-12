# 🎵 Spotify Music Data Analysis Dashboard | Microsoft Excel

## 📌 Project Overview

This project analyses a Spotify song dataset using **Microsoft Excel** to understand what the music catalogue contains and how popularity varies.

A dashboard with KPI cards, charts and slicers turns 236,255 song records into clear insights about artists, genres, moods, popularity and release years.

## 🎯 Project Objectives

- Find the artists and genres with the most songs.
- Understand which moods songs carry.
- Compare popularity, energy and danceability.
- See how the number of songs changes by release year.

## 📂 Dataset Description

| Dataset Information | Details |
| --- | --- |
| Domain | Music Data Analytics |
| Total Records | 236,255 songs |
| Artists | 30,576 |
| Genre Labels | 2,562 |
| Release Years | 1900 – 2024 |
| Tool Used | Microsoft Excel |

### Columns

| Column | What it holds |
| --- | --- |
| artist, song | Performing artist and song title |
| emotion | Main mood of the song |
| Genre | Music genre |
| Release Date | Release year |
| Explicit | Explicit lyrics (Yes / No) |
| Popularity, Energy, Danceability | Scores from 0 to 100 |
| Positiveness, Instrumentalness | Mood and instrumental scores from 0 to 100 |

### Data Notes

- 50,019 songs (21%) have no usable genre.
- "Genius English Translations" (1,604 songs) is a translation account, not an artist.
- 10 songs have stray mood labels.

## 🛠️ Tools & Techniques Used

**Tool:** Microsoft Excel

- External data query and Excel Tables
- Excel formulas (COUNTA, AVERAGE)
- Pivot Tables and Pivot Charts
- Slicers
- Dashboard Design

## ⚙️ Methodology

1. **Import:** Loaded the song records into Excel through a data query.
2. **Prepare:** Built unique lists of artists and genres on helper sheets.
3. **Summarise:** Created 5 pivot tables for artists, genres, emotions, release years and popularity by genre.
4. **Calculate:** Used formulas for the KPI values.
5. **Visualise:** Built one dashboard with 5 KPI cards, 5 charts and 2 slicers (Artist and Release Date).

## 📊 Dashboard Overview

| Chart | What it shows |
| --- | --- |
| Top 10 Artists | Artists with the most songs |
| Genre Analysis | Share of songs by genre |
| Emotion Analysis | Mix of moods |
| Released Year Analysis | Songs per release year |
| Average Popularity | Popularity by genre, explicit vs clean |

## 📈 Key Performance Indicators

| KPI | Result |
| --- | --- |
| Total Songs | 236,255 |
| Total Artists | 30,576 |
| Total Genres | 2,562 |
| Average Energy | 62.4 |
| Average Danceability | 59.2 |
| Average Popularity | 40.0 |

## 🔍 Key Insights

1. **Joy and sadness dominate:** Joy (39%) and sadness (30%) make up most songs, followed by anger (20%).
2. **Pop and rap lead:** Pop (20%) and rap (14%) are the largest labelled genres.
3. **Releases peak in 2018:** It has 17,983 songs, and the 2010s hold 46% of the data.
4. **Explicit songs score slightly higher:** They average 41.5 popularity, compared with 39.3 for clean songs.
5. **Lil Wayne has the most songs:** He leads real artists with 749. The top 10 entries hold only 2.7% of songs.
6. **Genres sound different:** Among genres with 500+ songs, metal has the highest energy (85), reggae and rap are the most danceable (about 70), and jazz is the least popular (31).

## 💡 Recommendations

- Fill in the missing genres.
- Remove non-artist entries such as translation accounts.
- Clean the stray mood labels.
- Add stream counts to link popularity to actual listening.

## 🏁 Conclusion

The catalogue is led by pop, rap and alternative, shaped by joy and sadness, and centred on the 2010s. Average popularity is about 40 out of 100. The project shows how Excel can turn a large music dataset into a clear, visual summary.

## 👩‍💻 Project By

**Farsana**

Microsoft Excel | Data Visualization

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
