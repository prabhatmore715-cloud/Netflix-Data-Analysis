# Netflix Data Analysis Using SQL

# Overview
This project delivers an end-to-end SQL exploration of Netflix's Movies and TV Shows catalog, translating raw metadata into practical programming and regional insights. Across 20 SQL queries, it handles multi-value fields (country, director, casts, listed_in), release-to-ingestion lag, season and runtime depth, cross-market cast lookups, and genre-specific splits. This README documents the table schema, analytical goals, SQL solutions, key takeaways, and overall conclusions.

# Objectives
- Evaluate catalog composition and maturity rating patterns across movies and TV shows.

- Analyze regional production volume, release trends, and cross-market content distribution.

- Measure catalog freshness, ingestion lag, and recent addition recency.

- Assess runtime and episodic depth across formats using numeric duration parsing.

- Explore talent footprints, genre concentrations, and multi-value metadata normalization for reliable reporting.

# Schema

```sql
DROP TABLE IF EXISTS netflix;
CREATE TABLE netflix
(
    show_id      VARCHAR(5),
    type         VARCHAR(10),
    title        VARCHAR(250),
    director     VARCHAR(550),
    casts        VARCHAR(1050),
    country      VARCHAR(550),
    date_added   VARCHAR(55),
    release_year INT,
    rating       VARCHAR(15),
    duration     VARCHAR(15),
    listed_in    VARCHAR(250),
    description  VARCHAR(550)
);
```

# Business Problems and Solutions

# 1. Find the Top 5 Countries with the Most Content on Netflix.

```sql
SELECT * 
FROM
(
    SELECT 
        UNNEST(STRING_TO_ARRAY(country, ',')) AS country,
        COUNT(*) AS total_content
    FROM netflix
    GROUP BY 1
) AS t1
WHERE country IS NOT NULL
ORDER BY total_content DESC
LIMIT 5;
```
**Objective:** Normalize comma-separated country values and rank the top 5 markets by total catalog volume.

# 2. Identify the Longest Movie.

```sql
SELECT 
    *
FROM netflix
WHERE type = 'Movie'
ORDER BY SPLIT_PART(duration, ' ', 1)::INT DESC;
```
**Objective:** Parse numeric runtime minutes from duration to identify the longest movies in the catalog.

# 3. List All TV Shows with More Than 5 Seasons.

```sql
SELECT *
FROM netflix
WHERE type = 'TV Show'
  AND SPLIT_PART(duration, ' ', 1)::INT > 5
  ```
**Objective:** Filter multi-season TV shows exceeding 5 seasons to isolate long-running franchises.

# 4. Find each year and the average numbers of content release in United States on netflix.

```sql
SELECT 
    country,
    release_year,
    COUNT(show_id) AS total_release,
    ROUND(
        COUNT(show_id)::numeric /
        (SELECT COUNT(show_id) FROM netflix WHERE country = 'United States')::numeric * 100, 2
    ) AS avg_release
FROM netflix
WHERE country = 'United States'
GROUP BY country, release_year
ORDER BY avg_release DESC;
```
**Objective:** Quantify each release year's percentage contribution to US-labeled Netflix titles.

# 5. Identify Titles Tagged as Both Horror and Thriller

```sql
SELECT
    type,
    title,
    release_year,
    listed_in
FROM netflix
WHERE listed_in ILIKE '%Horror%'
  AND listed_in ILIKE '%Thriller%'
ORDER BY type, release_year DESC;
```
**Objective:** Surface crossover titles that combine both Horror and Thriller genre tags.

# 6. Calculate Average Lag Time Between Original Release Year and Date Added.

```sql
SELECT
    type,
    ROUND(
        AVG(EXTRACT(YEAR FROM TRIM(date_added)::DATE)::INT - release_year),
        2
    ) AS avg_lag_years
FROM netflix
WHERE date_added IS NOT NULL
GROUP BY type;
```
**Objective:** Measure catalog freshness by calculating the average gap between release_year and ingestion year per format.

# 7. Find the Movies and TV Shows of "Andrea Libman".

```sql
SELECT
    type,
    title,
    release_year,
    listed_in,
    "casts"
FROM netflix
WHERE "casts" ILIKE '%Andrea Libman%'
ORDER BY
    type ASC,
    release_year DESC,
    title ASC;
```
**Objective:** Retrieve all catalog titles featuring Andrea Libman across movies and TV shows.

# 8. Find the total Movies and TV Shows of Actresses in "United States" and "United Kingdom".

```sql
WITH cast_us_uk AS (
    SELECT
        TRIM(UNNEST(STRING_TO_ARRAY("casts", ','))) AS actress,
        COUNT(DISTINCT show_id) AS total_titles,
        COUNT(DISTINCT CASE WHEN country ILIKE '%United States%' THEN show_id END) AS us_titles,
        COUNT(DISTINCT CASE WHEN country ILIKE '%United Kingdom%' THEN show_id END) AS uk_titles,
        COUNT(DISTINCT CASE WHEN type = 'Movie' THEN show_id END) AS movies,
        COUNT(DISTINCT CASE WHEN type = 'TV Show' THEN show_id END) AS tv_shows
    FROM netflix
    WHERE "casts" IS NOT NULL
      AND country IS NOT NULL
    GROUP BY 1
    HAVING COUNT(DISTINCT CASE WHEN country ILIKE '%United States%' THEN show_id END) > 0
       AND COUNT(DISTINCT CASE WHEN country ILIKE '%United Kingdom%' THEN show_id END) > 0
)
SELECT
    actress,
    total_titles,
    us_titles,
    uk_titles,
    movies,
    tv_shows
FROM cast_us_uk
WHERE actress IN (
    'Tara Strong',
    'Priyanka Chopra',
    'Kristen Stewart',
    'Andrea Libman',
    'Radhika Apte',
    'Helen Mirren',
    'Maya Rudolph',
    'Laura Linney',
    'Joan Cusack',
    'Kathryn Hahn'
)
ORDER BY total_titles DESC, us_titles DESC, uk_titles DESC;
```
**Objective:** Identify cross-market format counts for a curated list of actresses with credits in both the US and UK.

# 9. List all movies that are Documentaries.

```sql
SELECT
    title,
    release_year,
    duration,
    country
FROM netflix
WHERE type = 'Movie'
  AND listed_in ILIKE '%Documentaries%'
ORDER BY release_year DESC;
```
**Objective:** Extract documentary films ordered from most recent to oldest release year.

# 10. Count the number of content items in each Genre.

```sql
SELECT
    TRIM(UNNEST(STRING_TO_ARRAY(listed_in, ','))) AS genre,
    COUNT(show_id) AS total_content
FROM netflix
GROUP BY 1
ORDER BY total_content DESC;
```
**Objective:** Explode multi-genre strings to rank overall content volume by genre.

# 11. Find the Movies and TV Shows directed by "Cathy Garcia-Molina".

```sql
SELECT
    type,
    title,
    release_year,
    country,
    rating,
    duration,
    listed_in
FROM netflix
WHERE director ILIKE '%Cathy Garcia-Molina%'
ORDER BY
    type ASC,
    release_year DESC,
    title ASC;
```
**Objective:** Audit all movies and TV shows credited to director Cathy Garcia-Molina.

	
# 12. Find the content released in last 5 years.

```sql
SELECT
    type,
    title,
    date_added,
    release_year
FROM netflix
WHERE date_added IS NOT NULL
  AND TRIM(date_added)::DATE >= (
      SELECT MAX(TRIM(date_added)::DATE) - INTERVAL '5 years'
      FROM netflix
      WHERE date_added IS NOT NULL
  )
ORDER BY TRIM(date_added)::DATE DESC;
```
**Objective:** Retrieve recent catalog additions within a 5-year window anchored to the dataset's maximum date_added.

# 13. Find the Most Common Rating for Movies and TV Shows.

```sql
WITH rating_counts AS (
    SELECT
        type,
        rating,
        COUNT(*) AS total_count,
        RANK() OVER (PARTITION BY type ORDER BY COUNT(*) DESC) AS rnk
    FROM netflix
    WHERE rating IS NOT NULL
    GROUP BY type, rating
)
SELECT type, rating, total_count
FROM rating_counts
WHERE rnk = 1;
```
**Objective:** Use window ranking to determine the dominant maturity rating for movies and TV shows separately.

# 14. Find TV shows of "Grey Griffin".

```sql
SELECT
    title,
    release_year,
    country,
    rating,
    duration,
    listed_in
FROM netflix
WHERE type = 'TV Show'
  AND "casts" ILIKE '%Grey Griffin%'
ORDER BY release_year DESC, title ASC;
```
**Objective:** List TV series credits featuring Grey Griffin sorted by release year and title.

# 15. Find TV Shows with Highest Seasons.

```sql
SELECT
    title,
    release_year,
    country,
    duration,
    SPLIT_PART(duration, ' ', 1)::INT AS season_count
FROM netflix
WHERE type = 'TV Show'
  AND duration IS NOT NULL
ORDER BY season_count DESC, title ASC;
```
**Objective:** Rank TV shows numerically by season count to highlight the deepest episodic libraries.

# 16. Find the TV Shows which have only one season.

```sql
SELECT
    show_id,
    title,
    director,
    "casts",
    country,
    release_year,
    rating,
    duration,
    listed_in
FROM netflix
WHERE type = 'TV Show'
  AND duration = '1 Season'
ORDER BY release_year DESC, title ASC;
```
**Objective:** Isolate single-season TV shows (such as limited series) for retention and completion analysis.

# 17. Find all TV Shows in the "Sci-Fi" genre.

```sql
SELECT
    show_id,
    title,
    release_year,
    country,
    rating,
    duration,
    listed_in
FROM netflix
WHERE type = 'TV Show'
  AND listed_in ILIKE '%Sci-Fi%'
ORDER BY release_year DESC, title ASC;
```
**Objective:** Filter TV shows tagged with Sci-Fi to inspect speculative/genre programming supply.

# 18. Find the genre which has highest TV Shows.

```sql
SELECT
    TRIM(UNNEST(STRING_TO_ARRAY(listed_in, ','))) AS genre,
    COUNT(DISTINCT show_id) AS tv_show_count
FROM netflix
WHERE type = 'TV Show'
  AND listed_in IS NOT NULL
GROUP BY 1
ORDER BY tv_show_count DESC, genre ASC;
```
**Objective:** Rank genres strictly within TV shows using distinct title counts to prevent duplicate inflation.

# 19. Find the total Movies and TV Shows in "Horror" and "Thriller" genre.

```sql
SELECT 'Horror Movies' AS category, COUNT(DISTINCT show_id) AS total_titles
FROM netflix
WHERE type = 'Movie' AND listed_in ILIKE '%Horror%'

UNION ALL

SELECT 'Horror TV Shows' AS category, COUNT(DISTINCT show_id) AS total_titles
FROM netflix
WHERE type = 'TV Show' AND listed_in ILIKE '%Horror%'

UNION ALL

SELECT 'Thriller Movies' AS category, COUNT(DISTINCT show_id) AS total_titles
FROM netflix
WHERE type = 'Movie' AND listed_in ILIKE '%Thriller%'

UNION ALL

SELECT 'Thriller TV Shows' AS category, COUNT(DISTINCT show_id) AS total_titles
FROM netflix
WHERE type = 'TV Show' AND listed_in ILIKE '%Thriller%'

ORDER BY total_titles DESC;
```
**Objective:** Break out Horror and Thriller counts into separate movie and TV show rows for direct comparison.

# 20. Find the total Movies and TV Shows from "Australia" and "Germany".

```sql
SELECT 'Australia - Movies' AS category, COUNT(DISTINCT show_id) AS total_titles
FROM netflix
WHERE type = 'Movie' AND country ILIKE '%Australia%'

UNION ALL

SELECT 'Australia - TV Shows' AS category, COUNT(DISTINCT show_id) AS total_titles
FROM netflix
WHERE type = 'TV Show' AND country ILIKE '%Australia%'

UNION ALL

SELECT 'Germany - Movies' AS category, COUNT(DISTINCT show_id) AS total_titles
FROM netflix
WHERE type = 'Movie' AND country ILIKE '%Germany%'

UNION ALL

SELECT 'Germany - TV Shows' AS category, COUNT(DISTINCT show_id) AS total_titles
FROM netflix
WHERE type = 'TV Show' AND country ILIKE '%Germany%'

ORDER BY total_titles DESC;
```
**Objective:** Compare movie versus TV show output for Australia and Germany, capturing international co-productions.

# Findings and Conclusion

**Content Distribution:** The catalog spans movies and TV shows with distinct durations, season depths, and maturity ratings across formats.

**Catalog Freshness:** Release-to-ingestion lag and 5-year relative windows show how recent additions compare against older catalog titles.

**Geographical Insights:** Top producing countries, US yearly release shares, and Australia/Germany format splits highlight regional supply and co-production patterns.

**Talent & Genre Segmentation:** Targeted director, cast, cross-market actress, and Horror/Thriller/Sci-Fi breakdowns reveal where catalog depth is concentrated.

This analysis turns Netflix's raw catalog schema into a structured set of SQL benchmarks for content audits, regional comparisons, and portfolio documentation.

# Project Wrap-up

This project reflects how practical PostgreSQL querying—unnesting multi-value fields, casting durations, anchoring relative date windows, and applying window functions
—can turn a raw catalog table into clear, repeatable answers. It is built as a solid foundation for GitHub documentation and can easily grow into an interactive Power BI OR Tableau dashboard or a broader multi-region SQL study.











