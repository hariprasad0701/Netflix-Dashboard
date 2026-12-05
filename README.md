# Netflix Content Analysis

An end-to-end data analysis of Netflix titles using **Python (Pandas), SQL (SQLite) and Power BI**.

## Question
How has Netflix's catalogue grown over time, and what kind of content does it contain (movies vs TV shows, countries, ratings)?

## Data
- Source: Netflix Movies and TV Shows dataset from Kaggle. [https://www.kaggle.com/datasets/shivamb/netflix-shows]
- 8,807 raw rows and 12 columns (show_id, type, title, director, cast, country, date_added, release_year, rating, duration, listed_in, description).
- Final cleaned dataset: **8,790 titles**.

## Tools
Python 3.9, Pandas, SQLite, Jupyter Notebook (VS Code), Power BI Desktop.

## Cleaning steps (Pandas)
1. Checked missing values per column. Director (2,634), country (831) and cast (825) had the most.
2. Filled missing director, cast and country with "Unknown".
3. Checked for duplicate rows (none found).
4. Dropped the few rows with missing date_added, rating or duration.
5. Split `duration` (a mix of "90 min" and "2 Seasons") into `duration_num` and `duration_unit`.
6. Converted `date_added` to a date and created `year_added`.
7. Found and removed malformed rows where a stray quote character shifted values into the wrong columns. Pandas read them without error, but Power BI flagged them when I loaded the CSV.
8. Split the multi-country `country` column (e.g. "United States, India") into one row per country, so each country is counted correctly.

## SQL analysis
Loaded the cleaned data into SQLite and queried it from the notebook:
- Titles added per year (`GROUP BY year_added`)
- Top 10 countries by number of titles
- Average movie length in minutes (`WHERE duration_unit = 'min'`): ** 99.6 minutes **
- Rating counts split by type (Movie vs TV Show)

## Dashboard (Power BI)
![Dashboard](Netflix_Dashboard.png)

- Cards: 8,790 total titles, 6,126 movies, 2,664 TV shows
- Charts: titles added per year, top 10 countries, titles by rating
- Slicer: filter by type (Movie / TV Show)

## Findings
- The catalogue is mostly movies: 6,126 movies against 2,664 TV shows.
- Additions grew quickly from 2016 and peaked in 2019 at about 2,000 titles a year. [Add: whether 2021 is a full year. The latest date_added in the data is ** Timestamp('2021-09-25 00:00:00') **, so say whether the drop after 2019 is real or because the data stops part-way through the year.]
- The United States has the most titles by a wide margin, followed by India, the United Kingdom, Canada and France.
- TV-MA and TV-14 are the most common ratings.
- Then last we check which country has number of titles of every country and Order By top 10 and Limit only 10 and then I get the result of the UNITED STATES as a NO 1 has the total tiles of 3680   and the Least one was Mexico has the total count of 169

## Limitations
- The data covers only the titles in this Kaggle file, and it ends at **[latest date_added]**.
- A title with several countries is counted once for each country, so the country totals add up to more than the number of titles.
- Missing director, cast and country values were labelled "Unknown", not estimated.

## Files
- `analysis.ipynb`: cleaning and SQL queries
- `netflix_clean.csv`, `netflix_countries.csv`: cleaned data used in Power BI
- `netflix_dashboard.pbix`: Power BI file
- `dashboard/`: dashboard screenshot
