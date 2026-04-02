2026-04-01 14:23

**Status**:

**Tags**: [[database]]

# sqlBOlt Docs

1. **Queries**
	1. https://sqlbolt.com/lesson/select_queries_with_constraints
	2. https://sqlbolt.com/lesson/select_queries_with_constraints_pt_2
	3. Sorting and Filtering Queries
		1. https://sqlbolt.com/lesson/filtering_sorting_query_results
		2. Distinct = Agar tidak ada duplicate
		3. LIMIT = batas angka yang diambil
		4. OFFSET = batas angka dimulai
		5. North America task
			```sql
			SELECT * FROM north_american_cities;
SELECT city, population FROM north_american_cities WHERE country = "Canada";
SELECT city FROM north_american_cities WHERE country = "United States" ORDER BY latitude DESC;
SELECT city FROM north_american_cities WHERE longitude < -87.629798 ORDER BY longitude ASC;
SELECT city, population, country FROM north_american_cities WHERE country = "Mexico" ORDER BY population DESC LIMIT 2;
SELECT * FROM north_american_cities WHERE country = "United States" ORDER BY population DESC LIMIT 2 OFFSET 2;
			```

	4. Database Normalization
		1. INNER JOIN dan ON jadi inner join itu nyatuin table satu dan lainnya. Dan tiap table itu ada primary_key agar nnti nyatu dan keyword nya ON
		2. Jawaban Queries_With_Join_Task
	```SQL
	SELECT * FROM movies;
SELECT Movies.Title, Boxoffice.Domestic_sales, Boxoffice.International_sales
FROM Movies
INNER JOIN Boxoffice
ON Movies.id = Boxoffice.Movie_id;
SELECT Movies.Title, Boxoffice.International_sales, Boxoffice.Domestic_sales
FROM Movies
INNER JOIN Boxoffice
ON Movies.id = Boxoffice.Movie_id
WHERE Boxoffice.International_sales > Boxoffice.Domestic_sales;
SELECT Movies.Title, Boxoffice.Rating
FROM Movies
INNER JOIN Boxoffice
ON Movies.Id = Boxoffice.Movie_id
ORDER BY Rating DESC;
	```

---
# References


