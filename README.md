#  🎥IMDB Movie Analytics — Power BI Dashboard

An end-to-end movie analytics project built **exclusively in Power BI Desktop**, covering **Power Query data cleaning, transformation, DAX calculations, and a 2-page interactive visual report** using the `IMDB_Movies_Dataset.csv` dataset.

## 📌 Project Overview
This project explores **5,043 movies** in the IMDB dataset to uncover trends across ratings, release volume, genres, budgets, box office gross revenue, and director performance.

## 🔍 Key Metrics 
| Metric | Value |
| :--- | :--- |
| **Total Movies** | 5.043K (5,043) |
| **Average IMDB Score** | 6.44 |
| **Average Budget** | $35.87M |
| **Total Profit** | $20.67bn |
| **Total Gross Revenue** | $201.58bn |

## 🚀Key Business Insights
- **Top Genres by Volume:** **Comedy** (1,329), **Action** (1,153), and **Drama** (972) dominate total movie releases, followed by Adventure (453), Crime (349), and Biography (252).
- **IMDB Score Distribution:** Ratings peak around **6–7** (223 movies at the modal peak), with an overall average score of **6.44** and very few extremes at the low (1) or high (1) ends.
- **Top Directors by Avg. Score:** **John Blanchard** (9.5), **Cary Bell** (8.7), **Mitchell Altieri** (8.7), **Sadyk Sher-Niyaz** (8.7), **Charles Chaplin** (8.6), and **Mike Mayhall** (8.6) lead director ratings.
- **Top Movies by IMDB Score:** **Dekalog** (9.1), **Snatch** (8.3), **Godzilla Resurgence** (8.2), **Halloween** (7.9), and **King Kong** (7.2) top the leaderboard.
- **Global Reach:** The filled map highlights heavy movie production concentration in **North America**, **Europe**, and parts of **Asia** and **Australia**.

## 🛠️Tech Stack
- **Tool:** Power BI Desktop (100% end-to-end workflow)
- **Data Cleaning & Transformation:** Power Query Editor
- **Calculations & Metrics:** DAX (Data Analysis Expressions)

## Data Cleaning & Preparation (Power Query)
All data preparation was performed directly in **Power Query Editor** inside Power BI:
- Removed duplicate records and unnecessary/empty columns.
- Handled missing/null values across numeric and text fields.
- Standardized data types (dates, currency, decimals, text) and trimmed whitespace.
- Created profit calculations (`Gross - Budget`) and formatted categorical columns (`Genre`, `Country`, `Content_rating`, `Director`) for clean cross-filtering.


## 📊Dashboard Preview

## Page 1 : Executive Overview
![Executive Overview](https://github.com/Rakshiitha23/IMDB-Movies-PowerBI-Analysis/blob/main/Executive%20Overview%20.png)

## Page 2 : Performance & Ranking
![Performance & Ranking](https://github.com/Rakshiitha23/IMDB-Movies-PowerBI-Analysis/blob/main/Performance%20%26%20Ranking.png)
