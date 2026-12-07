
 <h1 align="center">MISLEADING REPORT</h1>

### Purpose:
The purpose of this analysis is to prepare a report for the executive board based on documents produced by an employee who has just left the company. The previous analyst left behind a file containing 12 questions, on which the quarterly report of the KinoPunkt cinema chain is based. 
Unfortunately, the database contains numerous errors and inconsistencies, so the data must be carefully prepared to ensure that the final report is reliable.

### Time frame:
The data covers the fourth quarter of 2025, from October 1 to December 31.

### Tools: 
DBeaver, Copilot

### Schemas:

<img width="802" height="631" alt="image" src="https://github.com/user-attachments/assets/a18df16b-c4d4-4b23-bafa-6cda9a7cddbd" />

### Data Profiling:

At first I verified whether all rows have been imported correctly.

<img width="874" height="480" alt="image" src="https://github.com/user-attachments/assets/a82d1d44-f2a2-4d11-8b55-2864ebf7a6b1" />

<img width="151" height="184" alt="image" src="https://github.com/user-attachments/assets/9fed7139-00aa-40a9-86d2-1b54623d775f" />


As we can see, the numbers of rows are correct for every of the 8 tables. 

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
count(*) as numer_of_records, 
count(distinct bilet_id) as unique_values
FROM kino.bilety;
```

Verifying:
<img width="320" height="52" alt="image" src="https://github.com/user-attachments/assets/7017c47d-e96c-4acd-b15f-63b22c17ed60" />

To sum up:
As we can see in the screenshot above, the data does not contain any duplicate values.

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

<img width="405" height="535" alt="image" src="https://github.com/user-attachments/assets/37e264ed-0e0a-43ec-817a-aa722723d5b5" />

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
Revenue bar: 79646650.50
Revenue tickets: 75382604.00 

Insight:
The result is incorrect because two tables containing multiple records for the same `seans_id` were joined, which led to a multiplication of rows and an inflation of the totals.

Solution:

<img width="359" height="353" alt="image" src="https://github.com/user-attachments/assets/e8ae60cd-68f1-468b-bee3-9995c3203f00" />

To sum up:
I simplified the query and retrieved an appropriate result.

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
The previous analyst referenced the table on the right in the 'where' clause and used data_zakupu instead of data_seansu, which skewed the result.

Solution:

<img width="425" height="309" alt="image" src="https://github.com/user-attachments/assets/4593cb89-6c6b-4cd5-95f8-a99a6b8858fd" />

To sum up:
we can't use data_zakupu because then we calculate record with null value. So resulat will be always 0, and then left join works as a inner join. 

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

The value KinoPunkt Galeria is not distinct so person who received the report on this form won't be sure which point achieved the best revenue. 

Solution:

<img width="373" height="356" alt="image" src="https://github.com/user-attachments/assets/b0d600c6-9d7d-45e8-913f-c65a4da7fcd3" />

To sum up:
It was just a minor tweak. I change k.nazwa to k.miasto.

### 10. Share of tickets purchased online in %
Oliwier's query:
```
SELECT ROUND(100.0 * SUM(CASE WHEN kanal = 'online' THEN 1 ELSE 0 END) / COUNT(*), 1)
 AS udzial_online
FROM kino.bilety;
```
Result: 30.9

Insight: 
There were inconsistent values in the bilety table like 'ONLINE', 'Online' and 'online', so the query above didn't count appropriately. 
Solution:

<img width="855" height="238" alt="image" src="https://github.com/user-attachments/assets/5a954545-6bc7-4a1a-9f07-bad0e1cfffe8" />

To sum up:
As a solution I used the bilety_cl view, which I have done before. I also wrote my own query to practise. 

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
At fist sight query looks proprly but I decide to write my own query to verify the result a second time. 

Solution:

<img width="363" height="267" alt="image" src="https://github.com/user-attachments/assets/5fdd9741-07c6-4d65-9a81-57ad769dafbd" />

To sum up:
Olivier's result is correct. I put my solution above. 

### 12. Rezerwacje grupowe w grudniu (liczba grup) -  Jak porównuje się teksty?
Oliwier's query:
```
SELECT COUNT(*) AS grupy_grudzien
FROM kino.rezerwacje_grupowe
WHERE data_wizyty >= '01.12.2025'
AND data_wizyty <= '31.12.2025';
```
Result:
Insight:
<img width="902" height="476" alt="image" src="https://github.com/user-attachments/assets/9d8215c4-31ff-4508-b210-fcde6bbb9c8a" />

I noticed is the data_wizyty column has TEXT values, so filtering on data in this form will give the wrong result.
The most important problem is SQL then compares the character strings alphabetically, character by character, based on their character codes. As a result, we received the misleading values instead of an error pop-up. 

Solution:

<img width="557" height="207" alt="image" src="https://github.com/user-attachments/assets/3ea897c3-311c-4a53-8c4a-27097de8384d" />

To sum up:
I created the rez_grup_cl view because I didn't want to change the source data. This will make it possible to conduct a future audit.

```
create view rez_grup_cl as
select rezerwacja_id, zamawiajacy, kino_id, cast (data_wizyty as date) as data_wizyty_cl, liczba_osob, tytul_filmu
from kino.rezerwacje_grupowe
```
<h2 align="center">Vizualization of results:</h2>

1. Total tickets sold in Q4 - Result: 195716
2. Average Screening Occupancy (%) - Result: 20.7
3. December Ticket Revenue (PLN) - Result: 2059533.00
4. Cardholders with no tickets in the fourth quarter - Result: 1283
5. Customers without an email address - Result: 911
6. Discounted and Student Tickets in Kraków - Result: 11780

