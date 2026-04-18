2026-04-17 11:47

**Status**:

**Tags**: [[sql]], [[learnSQL]]

# SQLBolt Docs

## Queries

1. Select queries with constraints: https://sqlbolt.com/lesson/select_queries_with_constraints  
2. Select queries with constraints (Part 2): https://sqlbolt.com/lesson/select_queries_with_constraints_pt_2  
3. Sorting & filtering queries: https://sqlbolt.com/lesson/filtering_sorting_query_results  

### Notes

- `DISTINCT`: agar tidak ada data duplikat (unik berdasarkan kombinasi kolom yang dipilih).
- `LIMIT`: batas jumlah baris yang diambil.
- `OFFSET`: mulai mengambil dari baris ke-n (buat pagination; bisa “geser” kalau data berubah).
- Tambahan operator constraints yang sering dipakai: `IN`, `BETWEEN`, `LIKE`.
- `WHERE` untuk filter sebelum agregasi; `HAVING` untuk filter setelah `GROUP BY`.

### North America tasks

```sql
SELECT * FROM north_american_cities;
SELECT city, population FROM north_american_cities WHERE country = "Canada";
SELECT city FROM north_american_cities WHERE country = "United States" ORDER BY latitude DESC;
SELECT city FROM north_american_cities WHERE longitude < -87.629798 ORDER BY longitude ASC;
SELECT city, population, country FROM north_american_cities WHERE country = "Mexico" ORDER BY population DESC LIMIT 2;
SELECT * FROM north_american_cities WHERE country = "United States" ORDER BY population DESC LIMIT 2 OFFSET 2;
```

Contoh tambahan constraints:
```sql
SELECT * FROM north_american_cities WHERE country IN ("Canada", "Mexico");
SELECT * FROM north_american_cities WHERE population BETWEEN 1000000 AND 3000000;
SELECT * FROM north_american_cities WHERE city LIKE "San%";
```

---

## Inner Join

`INNER JOIN` + `ON` digunakan untuk menggabungkan dua tabel. Biasanya tiap tabel punya **primary key** (misalnya `Movies.id`) yang dipasangkan dengan **foreign key** (misalnya `Boxoffice.Movie_id`) pada tabel lain.

```sql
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

Catatan:
- `ON` itu “syarat pasangan baris” join.
- `WHERE` itu filter hasil setelah join terbentuk.

---

## Outer Join

Outer join berbeda dengan inner join karena tetap mempertahankan baris dari salah satu tabel meskipun tidak punya pasangan di tabel lain (hasilnya bisa `NULL`). Karena itu pakai `LEFT JOIN`, `RIGHT JOIN`, atau `FULL JOIN`.

```sql
SELECT DISTINCT Building FROM Employees;
SELECT * FROM Buildings;

SELECT DISTINCT Buildings.Building_name, Employees.Role
FROM Buildings
LEFT JOIN Employees
  ON Buildings.Building_name = Employees.Building;
```

Catatan penting (jebakan `LEFT JOIN`):
- Kalau mau filter kolom dari tabel kanan, lebih aman taruh filternya di `ON`, bukan di `WHERE` (biar baris `NULL` tetap kepake).
```sql
SELECT DISTINCT Buildings.Building_name, Employees.Role
FROM Buildings
LEFT JOIN Employees
  ON Buildings.Building_name = Employees.Building
 AND Employees.Role = "Engineer";
```

---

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

Catatan:
- `NULL` tidak bisa dicek pakai `=` → harus `IS NULL` / `IS NOT NULL`.
- Buat nilai default kalau `NULL`: `COALESCE(value, default)`.
```sql
SELECT Buildings.Building_name,
       COALESCE(Employees.Role, "No role") AS role_safe
FROM Buildings
LEFT JOIN Employees
  ON Buildings.Building_name = Employees.Building;
```

---

## Select Query /w Expression

```sql
SELECT * FROM movies;

SELECT Movies.Title, (Boxoffice.Domestic_sales + International_sales) / 1000000 AS Combined_sales
FROM Movies
INNER JOIN Boxoffice
ON Movies.Id = Boxoffice.Movie_id;

SELECT Movies.Title, Boxoffice.Rating * 10 AS New_rating
FROM Movies
INNER JOIN Boxoffice
ON Movies.Id = Boxoffice.Movie_id;

SELECT Movies.Title
FROM Movies
WHERE Movies.Year % 2 = 0;
```

Catatan:
- Hati-hati pembagian integer (kadang hasilnya dibulatkan). Aman pakai `1000000.0`.
```sql
SELECT (Boxoffice.Domestic_sales + Boxoffice.International_sales) / 1000000.0 AS Combined_sales_million
FROM Boxoffice;
```

---

## Queries /w Aggregates

```sql
SELECT * FROM employees;
SELECT MAX(Employees.Years_employed) AS Longest_time_emp
FROM Employees;

SELECT Employees.Role, AVG(Employees.Years_employed) AS Average_number_years
FROM Employees
GROUP BY Role

SELECT Employees.Building, SUM(Employees.Years_employed) AS Employees_years_work
FROM Employees
GROUP BY Employees.Building;
```

Catatan:
- Kalau pakai `GROUP BY`, kolom di `SELECT` harus ikut `GROUP BY` atau diagregasi.
- Beda `COUNT(*)` vs `COUNT(kolom)`:
  - `COUNT(*)` hitung semua baris.
  - `COUNT(kolom)` tidak hitung yang `NULL`.
  - `COUNT(DISTINCT kolom)` hitung nilai unik.

---

## Queries /w Aggregates Pt. 2

```sql
SELECT * FROM employees;

SELECT Employees.Role, COUNT(Employees.Role) AS Number_of_artist
FROM Employees
WHERE Employees.Role = "Artist";
SELECT Employees.Role, COUNT(Employees.Role) AS Number_of_employees
FROM Employees
GROUP BY Employees.Role;

SELECT Employees.Role, SUM(Employees.Years_employed) AS Total_years
FROM Employees
WHERE Employees.Role = "Engineer";
```

Catatan:
- Untuk filter hasil agregasi, pakai `HAVING`.
```sql
SELECT Employees.Role, COUNT(*) AS Number_of_employees
FROM Employees
GROUP BY Employees.Role
HAVING COUNT(*) >= 2;
```

---

## Order of Execution Query

```sql
SELECT * FROM movies;
SELECT Movies.Director, COUNT(*) AS Number_of_movies
FROM Movies
GROUP BY Movies.Director;

SELECT Movies.Director, (Boxoffice.Domestic_sales + Boxoffice.International_sales) AS Total_revenue
FROM Movies
INNER JOIN Boxoffice
ON Movies.Id = Boxoffice.Movie_id
GROUP BY Movies.Director;
```

Urutan eksekusi (buat pegangan):
1. `FROM` (+ `JOIN` + `ON`)
2. `WHERE`
3. `GROUP BY`
4. `HAVING`
5. `SELECT`
6. `ORDER BY`
7. `LIMIT` / `OFFSET`

---

## Inserting Rows

```sql
INSERT INTO Movies
(Id, Title, Director, Year, Length_minutes)
VALUES (4, 'Toy Story 4', 'Brad Bird', 2017, 120);

INSERT INTO Boxoffice
(Movie_id, Rating, Domestic_sales, International_sales)
VALUES (4, 8.7, 340000000, 270000000);
```

Catatan:
- Selalu tulis daftar kolom saat `INSERT` (lebih aman & jelas).

---

## Updating Rows

>One helpful tip is to always write the constraint first and test it in a `SELECT` query to make sure you are updating the right rows, and only then writing the column/value pairs to update.

```sql
SELECT * FROM movies;
UPDATE Movies
SET Director = "John Lasseter"
WHERE Title = "A Bug's Life";
```

Catatan:
- `UPDATE` tanpa `WHERE` = semua baris berubah.
- Kalau DB mendukung transaksi: `BEGIN; ... ROLLBACK;` / `COMMIT;`

---

# References

; update dan tambahkan pengetahuan penting tentang sql sesuai apa yang telah aku tulis