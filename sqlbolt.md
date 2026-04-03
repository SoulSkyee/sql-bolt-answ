# sqlBOlt Docs

## Queries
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

## Inner Join

INNER JOIN dan ON jadi inner join itu nyatuin table satu dan lainnya. Dan tiap table itu ada primary_key agar nnti nyatu dan keyword nya ON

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

## Outer Join
Outer join ini bedanya sama inner join karena kadang ada tabel data baru, kosong yang tidak ada pasangan namun kita mau menggabungkan satu tabel ke tabel lain. Maka kita perlu LEFT, RIGHT,FULL JOIN untuk menggabungkan tabel satu dan tabel lain dan mempertahankan data yang null itu menggunakan join tadi.

```SQL
SELECT DISTINCT Building FROM Employees;
SELECT * FROM Buildings;
SELECT DISTINCT Buildings.Building_name, Employees.Role
FROM Buildings
LEFT JOIN Employees
ON Buildings.Building_name = Employees.Building;
```

## Null

```SQL 
SELECT Employees.Name, Employees.Role
FROM Employees
WHERE Employees.Building IS NULL;
SELECT Buildings.Building_name, Employees.Name
FROM Buildings
LEFT JOIN Employees
ON Buildings.Building_name = Employees.Building
WHERE Employees.Name IS NULL;
```