2026-04-17 11:47

**Status**: _draft_

**Tags**: [[sql]], [[learnSQL]]

# SQLBolt Docs

## Queries

1. Select queries with constraints: https://sqlbolt.com/lesson/select_queries_with_constraints  
2. Select queries with constraints (Part 2): https://sqlbolt.com/lesson/select_queries_with_constraints_pt_2  
3. Sorting & filtering queries: https://sqlbolt.com/lesson/filtering_sorting_query_results

### Notes

- `DISTINCT`: agar tidak ada data duplikat.
- `LIMIT`: batas jumlah baris yang diambil.
- `OFFSET`: mulai mengambil dari baris ke-n.

### North America tasks

```sql
SELECT *
FROM north_american_cities;

SELECT city, population
FROM north_american_cities
WHERE country = "Canada";

SELECT city
FROM north_american_cities
WHERE country = "United States"
ORDER BY latitude DESC;

SELECT city
FROM north_american_cities
WHERE longitude < -87.629798
ORDER BY longitude ASC;

SELECT city, population, country
FROM north_american_cities
WHERE country = "Mexico"
ORDER BY population DESC
LIMIT 2;

SELECT *
FROM north_american_cities
WHERE country = "United States"
ORDER BY population DESC
LIMIT 2
OFFSET 2;
```

## Inner Join

`INNER JOIN` + `ON` digunakan untuk menggabungkan dua tabel. Biasanya tiap tabel punya **primary key** (misalnya `Movies.id`) yang dipasangkan dengan **foreign key** (misalnya `Boxoffice.Movie_id`) pada tabel lain.

```sql
SELECT *
FROM movies;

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

Outer join berbeda dengan inner join karena kita tetap ingin mempertahankan baris dari salah satu tabel meskipun tidak punya pasangan di tabel lain (hasilnya bisa `NULL`). Karena itu kita pakai `LEFT JOIN`, `RIGHT JOIN`, atau `FULL JOIN`.

```sql
SELECT DISTINCT Building
FROM Employees;

SELECT *
FROM Buildings;

SELECT DISTINCT Buildings.Building_name, Employees.Role
FROM Buildings
LEFT JOIN Employees
  ON Buildings.Building_name = Employees.Building;
```

## NULL

```sql
SELECT Employees.Name, Employees.Role
FROM Employees
WHERE Employees.Building IS NULL;

SELECT Buildings.Building_name, Employees.Name
FROM Buildings
LEFT JOIN Employees
  ON Buildings.Building_name = Employees.Building
WHERE Employees.Name IS NULL;
```

## Select Query /w Expression

```sql
SELECT *
FROM movies;

SELECT Movies.Title,
       (Boxoffice.Domestic_sales + International_sales) / 1000000 AS Combined_sales
FROM Movies
INNER JOIN Boxoffice
  ON Movies.Id = Boxoffice.Movie_id;

SELECT Movies.Title,
       Boxoffice.Rating * 10 AS New_rating
FROM Movies
INNER JOIN Boxoffice
  ON Movies.Id = Boxoffice.Movie_id;

SELECT Movies.Title
FROM Movies
WHERE Movies.Year % 2 = 0;
```

## Queries /w Aggregates

```sql
SELECT *
FROM employees;

SELECT MAX(Employees.Years_employed) AS Longest_time_emp
FROM Employees;

SELECT Employees.Role,
       AVG(Employees.Years_employed) AS Average_number_years
FROM Employees
GROUP BY Role;

SELECT Employees.Building,
       SUM(Employees.Years_employed) AS Employees_years_work
FROM Employees
GROUP BY Employees.Building;
```

---

# References
