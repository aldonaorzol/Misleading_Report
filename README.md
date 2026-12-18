
 <h1 align="center">MISLEADING REPORT</h1>

### Purpose:
The purpose of this analysis is to prepare a report for the executive board based on documents produced by an employee who has just left the company. The previous analyst left behind a file containing 12 questions, on which the quarterly report of the KinoPunkt cinema chain is based. 
Unfortunately, the database contains numerous errors and inconsistencies, so the data must be carefully prepared to ensure that the final report is reliable.

### Tools: 
DBeaver, Copilot

### Schema:
The database consists of eight tables describing a cinema chain: kina (cinemas), sale (halls), filmy (films), seanse (screenings), bilety (tickets), klienci (customers), bar (bar transactions) and rezerwacje_grupowe (group bookings).

<img width="1236" height="637" alt="image" src="https://github.com/user-attachments/assets/04783b55-c660-4ad8-a172-f1fc69bd6710" />

### Import validation:

Before any analysis, I checked that every table was loaded completely by comparing the row count of each table with the expected count from the data documentation. Result: all 8 tables match, 255,479 rows in total.

<img width="151" height="184" alt="image" src="https://github.com/user-attachments/assets/9fed7139-00aa-40a9-86d2-1b54623d775f" />

### What the profiling revealed about the data:

- bilety.klient_id is empty when a customer did not show a loyalty card, so tickets cannot always be linked to a customer.
- rezerwacje_grupowe.data_wizyty is stored as text in the DD.MM.YYYY format, so it needs to be repaired before any date filtering.


<h2 align="center">Questions:</h2>

### 1. Total tickets sold in Q4

Oliwier's query:
```
SELECT COUNT(*) AS bilety
FROM kino.bilety;
```
Result: 195716

Insight:
The query looks correct, but first I want to make sure there are no duplicate values.
```
SELECT 
count(*) as number_of_records, 
count(distinct bilet_id) as unique_values
FROM kino.bilety;
```

Verifying:
<img width="320" height="52" alt="image" src="https://github.com/user-attachments/assets/7017c47d-e96c-4acd-b15f-63b22c17ed60" />

Values from September:
<img width="878" height="301" alt="image" src="https://github.com/user-attachments/assets/653348fc-b6d7-4a8e-aeca-4e331e51d11a" />

In the `kino.bilety` table, the `data_zakupu` column contains dates from the end of September 2025 (26–30 September in the preview). However, the report covers the last quarter and presents data by screening date, not by ticket sale date.

To sum up:
As we can see in the screenshots above, the data contains no duplicate values and no values outside the last quarter.

### 2. Average Screening Occupancy (%)
Oliwier's query:
```
SELECT ROUND(AVG(sprzedane * 100 / miejsca), 1) AS oblozenie_proc
FROM (
 SELECT s.seans_id, sa.liczba_miejsc AS miejsca, COUNT(b.bilet_id) AS sprzedane
 FROM kino.seanse AS s
 JOIN kino.sale AS sa ON sa.sala_id = s.sala_id
 LEFT JOIN kino.bilety AS b ON b.seans_id = s.seans_id
 GROUP BY s.seans_id, sa.liczba_miejsc
) AS x;
```
Result: 20.3

Insight:
Since the query uses 100 rather than 100.0, the percentage calculation does not retain decimal places, reducing the accuracy of the result.

Solution:

<img width="487" height="459" alt="image" src="https://github.com/user-attachments/assets/92019780-4fbd-46e4-b3b6-f9523991dab4" />

To sum up:
The logic of the query is correct; however, the use of integer arithmetic (100 instead of 100.0) causes a loss of precision. This leads to an underestimated average screening occupancy and a result that does not fully reflect the actual occupancy rate.
 
### 3. December Ticket Revenue (PLN)
Oliwier's query:
```
SELECT SUM(b.cena) AS przychod_grudzien
FROM kino.bilety AS b
JOIN kino.seanse AS s ON s.seans_id = b.seans_id
WHERE s.data_seansu BETWEEN '2025-12-01' AND '2025-12-31';
```
Result: 1990136.00

Insights:
- My first concern was the date column, as the presence of time values could affect the accuracy of the December filtering.
- The kanal column also required data cleaning because it contained inconsistent text values such as 'online', 'Online', and 'ONLINE'. These values were standardized before performing the analysis.

```
create view bilety_cl as
with bilety_cl as (
select 
bilet_id,
seans_id,
klient_id,
rodzaj,
cena,
cast (data_zakupu as date) as data_zakupu,
case
	when lower(kanal) = 'kasa' then 'Kasa'
	when lower(kanal) = 'online' then 'Online'
	else null
end as kanal_cl
from kino.bilety 
)
SELECT *
FROM bilety_cl;
```
```
create view seanse_clean as
select
seans_id,
film_id,
sala_id,
cast (data_seansu as date) as data_seansu,
cena_normalna
from kino.seanse
```

Solution:

<img width="447" height="321" alt="image" src="https://github.com/user-attachments/assets/53d919bd-7e88-44b9-b446-b04b37340d1b" />

To sum up:
The previous analyst did not take the TIMESTAMP data type into account when filtering the data. As a result, records from 31 December after 00:00:00 were excluded from the analysis. Consequently, the reported value is understated because not all screenings from the last day of the month were included.


### 4. Cardholders with no tickets in the fourth quarter
Oliwier's query:
```
SELECT COUNT(*) AS bez_zakupu
FROM kino.klienci
WHERE klient_id NOT IN (SELECT klient_id FROM kino.bilety);
```
Result: 0

Insight:
SQL interprets Oliwier's condition as klient_id <> NULL. However, comparisons with NULL never return TRUE or FALSE; they return UNKNOWN. Since the WHERE clause only keeps rows for which the condition evaluates to TRUE, no records are returned.

Solution:
<img width="301" height="354" alt="image" src="https://github.com/user-attachments/assets/411d2765-087f-42a0-853a-69dd8deb78a0" />


To sum up:
I added a filter to exclude NULL values in the subquery, ensuring that the result is calculated correctly.

NOTE: bilety.klient_id is empty (NULL) when a customer did not show a loyalty card, so not every ticket can be linked to a customer.

### 5. Customers without an email address

Oliwier's query:
```
SELECT COUNT(*) AS bez_emaila
FROM kino.klienci
WHERE email = NULL;
```
Result: 0

Insight: 
The equality operator is not appropriate in this case because NULL represents a missing or unknown value rather than an actual value.

<img width="179" height="262" alt="image" src="https://github.com/user-attachments/assets/1efe0b6d-2f9e-4dbe-9be9-40361b6e21a7" />

To sum up:
I used IS NULL instead of the equality operator to correctly identify missing values. This example highlights the importance of validating query results before presenting them in a report. Even a small mistake in SQL logic can lead to significantly incorrect conclusions.

### 6. Discounted and Student Tickets in Kraków 

Oliwier's query:
```
SELECT COUNT(*) AS ulgowe_szkolne_krakow
FROM kino.bilety AS b
JOIN kino.seanse AS s ON s.seans_id = b.seans_id
JOIN kino.sale AS sa ON sa.sala_id = s.sala_id
JOIN kino.kina AS k ON k.kino_id = sa.kino_id
WHERE k.miasto = 'Kraków'
AND b.rodzaj = 'ulgowy' OR b.rodzaj = 'szkolny';
```
Result: 14091

Insight:
The issue with the query stems from operator precedence. Since AND has a higher priority than OR, SQL evaluates the conditions in an unintended order. As a result, the query returns all discounted tickets from Kraków as well as all student tickets from every city, leading to an incorrect result.

Solution:

<img width="406" height="416" alt="image" src="https://github.com/user-attachments/assets/e18be6bc-c788-45ef-8368-43ce141f4fc1" />

To sum up
I separated the ticket type filtering from the city filtering by using a subquery. First, I identified all student and discounted tickets, and then I counted only those sold in Kraków. This approach eliminates any ambiguity related to operator precedence and ensures that the result aligns with the business requirement.

### 7. Bar Revenue in Q4 (PLN)
Oliwier's query:
```
SELECT
 SUM(b.cena) AS przychod_bilety,
 SUM(br.wartosc) AS przychod_bar
FROM kino.seanse AS s
JOIN kino.bilety AS b ON b.seans_id = s.seans_id
JOIN kino.bar AS br ON br.seans_id = s.seans_id;
```
Result:
Revenue bar: 79646650.50
Revenue tickets: 75382604.00 

Insight:
The result is incorrect because the query joins two tables that contain multiple records per seans_id. This creates a many-to-many relationship, causing rows to be duplicated and artificially inflating the aggregated values.

Solution:

<img width="359" height="353" alt="image" src="https://github.com/user-attachments/assets/e8ae60cd-68f1-468b-bee3-9995c3203f00" />

To sum up:
The original query unnecessarily joined tables at the screening level, which led to duplicated rows and inflated revenue figures. By aggregating ticket and bar revenue separately, I eliminated the duplication issue and obtained an accurate result.

### 8. Screenings in December with No Tickets Sold
Oliwier's query:
```
SELECT COUNT(*) AS puste_seanse
FROM kino.seanse AS s
LEFT JOIN kino.bilety AS b ON b.seans_id = s.seans_id
WHERE b.bilet_id IS NULL
 AND b.data_zakupu >= '2025-12-01';
```
Result: 0

Insight:
The previous analyst applied a filter on a column from the right side of a LEFT JOIN in the WHERE clause, effectively turning the join into an INNER JOIN. In addition, the query filtered by data_zakupu instead of data_seansu, which resulted in an incorrect count.

Solution:

<img width="425" height="309" alt="image" src="https://github.com/user-attachments/assets/4593cb89-6c6b-4cd5-95f8-a99a6b8858fd" />

To sum up:
I cannot use data_zakupu in this case because screenings without ticket sales have no corresponding records in the bilety table. As a result, filtering on data_zakupu would exclude these rows, causing the LEFT JOIN to behave like an INNER JOIN and preventing empty screenings from being counted.

### 9. Best-performing cinema in Q4: ticket revenue (PLN)
Oliwier's query:
```
SELECT k.nazwa, SUM(b.cena) AS przychod
FROM kino.bilety AS b
JOIN kino.seanse AS s ON s.seans_id = b.seans_id
JOIN kino.sale AS sa ON sa.sala_id = s.sala_id
JOIN kino.kina AS k ON k.kino_id = sa.kino_id
GROUP BY k.nazwa
ORDER BY przychod DESC
LIMIT 1;
```
Result: KinoPunkt Galeria 2213079.00

Insight:  
The value "KinoPunkt Galeria" is not unique, making the result ambiguous. As a result, the report recipient cannot determine which specific location generated the highest revenue.

Solution:

<img width="373" height="356" alt="image" src="https://github.com/user-attachments/assets/b0d600c6-9d7d-45e8-913f-c65a4da7fcd3" />

To sum up:
This was a minor adjustment. I replaced k.nazwa with k.miasto to make the result unambiguous and clearly identify the location with the highest revenue.

### 10. Share of tickets purchased online in %
Oliwier's query:
```
SELECT ROUND(100.0 * SUM(CASE WHEN kanal = 'online' THEN 1 ELSE 0 END) / COUNT(*), 1)
 AS udzial_online
FROM kino.bilety;
```
Result: 30.9

Insight: 
The bilety table contained inconsistent text values such as 'ONLINE', 'Online', and 'online'. Because the query did not account for these variations, it failed to capture all online ticket sales and produced an inaccurate result.

Solution:

<img width="855" height="238" alt="image" src="https://github.com/user-attachments/assets/5a954545-6bc7-4a1a-9f07-bad0e1cfffe8" />

To sum up:
To address the data quality issues, I used the bilety_cl view that I had created earlier to standardize the kanal values and clean the date field. This ensured that all online ticket sales were counted consistently, regardless of differences in text formatting. As a result, the share of online tickets is 55.9%, compared with 30.9% in the original query, which missed the variants Online and ONLINE.

### 11. Most popular film of the quarter (title)
Oliwier's query:
```
SELECT f.tytul, COUNT(*) AS bilety
FROM kino.bilety AS b
JOIN kino.seanse AS s ON s.seans_id = b.seans_id
JOIN kino.filmy AS f ON f.film_id = s.film_id
GROUP BY f.film_id, f.tytul
ORDER BY bilety DESC
LIMIT 1;
```
Result: Pan Bąbel ratuje święta 47566

Insight:
At first glance, the query appeared to be correct. However, I decided to verify the result and ensure its accuracy.

Solution:

<img width="363" height="267" alt="image" src="https://github.com/user-attachments/assets/5fdd9741-07c6-4d65-9a81-57ad769dafbd" />

To sum up:
Oliwier's result is correct. The tickets table covers Q4 only, so no date filter is needed.

### 12. Group Reservations in December (Number of Groups)
Oliwier's query:
```
SELECT COUNT(*) AS grupy_grudzien
FROM kino.rezerwacje_grupowe
WHERE data_wizyty >= '01.12.2025'
AND data_wizyty <= '31.12.2025';
```
Result: 66

Insight:

I noticed that the data_wizyty column stores its values as TEXT, so filtering on dates in this form returns incorrect results. The key problem is that SQL compares text values as character strings, alphabetically and character by character, based on their character codes, rather than chronologically. As a result, the query returned misleading rows instead of raising an error.

<img width="902" height="476" alt="image" src="https://github.com/user-attachments/assets/9d8215c4-31ff-4508-b210-fcde6bbb9c8a" />

I created the rez_grup_cl view instead of modifying the source data, which preserves the original records and makes a future audit possible.

```
create view rez_grup_cl as
select rezerwacja_id, zamawiajacy, kino_id, cast (data_wizyty as date) as data_wizyty_cl, liczba_osob, tytul_filmu
from kino.rezerwacje_grupowe
```

Solution:

<img width="557" height="207" alt="image" src="https://github.com/user-attachments/assets/3ea897c3-311c-4a53-8c4a-27097de8384d" />

To sum up:
My query counts all visits in December 2025 using the cleaned column data_wizyty_cl. Because the dates are now in a proper, comparable format, the range filter works chronologically and returns a reliable result, unlike the earlier text-based comparison, which produced misleading values.

<h2 align="center">Visualization of results:</h2>

<img width="944" height="815" alt="image" src="https://github.com/user-attachments/assets/8404a441-3fb6-4dda-befe-bff21080e493" />

