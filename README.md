
 <h1 align="center">MISLEADING REPORT</h1>

## Purpose
  
The purpose of this analysis is to prepare a report for the Management Board based on documents produced by an employee who has just left the company. The previous analyst left behind a file containing 12 questions, on which the quarterly report for the board of the KinoPunkt cinema chain is based. 
Unfortunately, the database contains numerous errors and inconsistencies, so the data must be carefully prepared to ensure that the final report is reliable.

The data covers the fourth quarter of 2025: from October 1 to December 31.

## Schemas

<img width="802" height="631" alt="image" src="https://github.com/user-attachments/assets/a18df16b-c4d4-4b23-bafa-6cda9a7cddbd" />

## Data Profiling

1. At first I verified whether all rows have been imported correctly.

<img width="874" height="480" alt="image" src="https://github.com/user-attachments/assets/a82d1d44-f2a2-4d11-8b55-2864ebf7a6b1" />

<img width="151" height="184" alt="image" src="https://github.com/user-attachments/assets/9fed7139-00aa-40a9-86d2-1b54623d775f" />


As we can see, the numbers of rows are correct for every of the 8 tables. 

Questions:

1. Tickets sold in the fourth quarter.

I want to make sure there aren't any duplicated values. 

```
SELECT 
count(*) as numer_of_records, 
count(distinct bilet_id) as unique_values
FROM kino.bilety;
```

<img width="320" height="52" alt="image" src="https://github.com/user-attachments/assets/7017c47d-e96c-4acd-b15f-63b22c17ed60" />

As we can see on the screenshot above data doesn't include duplicated values.

2.  Average screening occupancy (in %)

Oliwier put below query:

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

Insights:
- This query takes all data, in accordance with the guidelines the report should contain only the last quarter.

<img width="405" height="535" alt="image" src="https://github.com/user-attachments/assets/37e264ed-0e0a-43ec-817a-aa722723d5b5" />

To sum up:
- Oliwier's query retrived underestimated result 20,3 because he used * 100 / end while quiery was being calculated without data after comma. As a result query shows wrong number. 
 
3. Przychód z biletów w grudniu (zł) - Jakiego typu jest data_seansu? Co znaczy '2025-12-31' dla kolumny z godziną?

Oliwier's  query and result 
```
SELECT SUM(b.cena) AS przychod_grudzien
FROM kino.bilety AS b
JOIN kino.seanse AS s ON s.seans_id = b.seans_id
WHERE s.data_seansu BETWEEN '2025-12-01' AND '2025-12-31';
```
December revenue: 1990136.00

Insights:
- my first thought was I need to change date type because hours can badly impact my result,
- also the kanal column needs cleaning because there are records like 'online', 'Online', 'ONLINE' so I unified them.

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

<img width="447" height="321" alt="image" src="https://github.com/user-attachments/assets/53d919bd-7e88-44b9-b446-b04b37340d1b" />

To sum up:
- previous analityc didn't changed the data type on Date. So his results count every data from 1 december to 30 december. Due to the fact that column data_seansu had TIMESTAMP type, DBeaver omit record after 2025-12-31 00:00:00. 


4. Cardholders with no tickets in the fourth quarter

```
SELECT COUNT(*) AS bez_zakupu
FROM kino.klienci
WHERE klient_id NOT IN (SELECT klient_id FROM kino.bilety);
```

SQL interpretuje zapytanie Oliwiera tak klient_id <> NULL, NULL nie zwraca TRUE ani FALSE, tylko UNKNOWN.

<img width="301" height="354" alt="image" src="https://github.com/user-attachments/assets/411d2765-087f-42a0-853a-69dd8deb78a0" />


To sum up:
-I added a filter to exclude NULL values ​​in the subquery, which ensures the result is correct.


5. Klienci bez adresu e-mail - Jak w SQL sprawdza się, czy wartość jest pusta?

Previous version:
```
SELECT COUNT(*) AS bez_emaila
FROM kino.klienci
WHERE email = NULL;
```
result: 0

Insight: 
- equal is not appropriate for this case because null is a lack or unknown value. 

<img width="179" height="262" alt="image" src="https://github.com/user-attachments/assets/1efe0b6d-2f9e-4dbe-9be9-40361b6e21a7" />

To sum up:
I used 'is null' to achieve an appropriate result. Before presenting the results of a report, it is worth asking whether the outcome is truly correct. Sometimes, a small error in a query can make a significant difference in the result.

6. Discounted and Student Tickets in Kraków 

Oliwier's query and result:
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
The issue with the query stems from the order of operator precedence. AND has a higher priority than OR, which means the query counts all discounted tickets from Kraków, as well as all student tickets from every city.

Solution:

<img width="406" height="416" alt="image" src="https://github.com/user-attachments/assets/e18be6bc-c788-45ef-8368-43ce141f4fc1" />

To sum up
Using a subquery, I first count all student and discounted tickets, and only then do I filter the records by city.

7. Bar Revenue in Q4 (PLN)

Oliwier's query and result:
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

8. Screenings in December with No Tickets Sold

Oliwier's query and result:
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

9. Best-performing cinema in Q4: ticket revenue (PLN)

Oliwier's query and result:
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

10. Share of tickets purchased online in %
Oliwier's query and result:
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

11. Najpopularniejszy film kwartału (tytuł) - To zapytanie jest w porządku. Wpisz tytuł filmu.
Oliwier's query and result:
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

12. Rezerwacje grupowe w grudniu (liczba grup) - Jakiego typu jest data_wizyty? Jak porównuje się teksty?
Oliwier's query and result:
```
SELECT COUNT(*) AS grupy_grudzien
FROM kino.rezerwacje_grupowe
WHERE data_wizyty >= '01.12.2025'
AND data_wizyty <= '31.12.2025';
```
Result:
Insight:
<img width="902" height="476" alt="image" src="https://github.com/user-attachments/assets/9d8215c4-31ff-4508-b210-fcde6bbb9c8a" />

The first problem what I noticed is the data_wizyty column has TEXT values, so filtering on data in this form will give the wrong result.

Solution:

<img width="557" height="207" alt="image" src="https://github.com/user-attachments/assets/3ea897c3-311c-4a53-8c4a-27097de8384d" />

To sum up:

## Tables
BAR TABLE
- transakcja_id INT 4 - Primary Key
- seans_id INT 4
- wartosc NUMERIC (7,2)
- data_transakcji TIMESTAMP

BILETY TABLE
- bilet_id INT 4 - Primary Key
- seans_id INT 4
- klient_id INT 4 (ma wartości po przecinku do poprawy)
- rodzaj TEXT
- cena NUMERIC (6,2)
- kanal TEXT
- data_zakupu TIMESTAMP

FILMY TABLE
- film_id INT 4 - Primary Key
- tytul TEXT
- gatunek TEXT
- czas_trwania_min INT 4
- data_premiery DATE
- kategoria_wiekowa TEXT

KINA TABLE
- kino_id INT 4 - Primary Key
- nazwa TEXT
- miasto TEXT
- data_otwarcia DATE

KLIENCI TABLE
- klient_id INT 4 - Primary Key
- imie TEXT
- nazwisko TEXT
- email TEXT
- telefon TEXT
- maisto TEXT
- data_zalozenia_karty DATE

ODPOWIEDZI TABLE 
- pytanie INT 4 - Primary key
- skrot TEXT -  wartości mają format MD5.
- wskazowka TEXT

REZERWACJE_GRUPOWE TABLE
- rezerwaca_id INT 4 - Primary Key
- zamawiajacy TEXT
- kino_id INT 4
- data_wizyty TEXT - do poprawy zmiana na date
- liczba_osob INT 4
- tytul_filmu TEXT

SALE TABLE
- sala_id INT 4 - Primary Key
- kino_id INT 4
- nazwa TEXT
- liczba_miejsc INT 4

SEANSE TABLE
- seans_id INT 4 - Primary Key
- film_id INT 4
- sala_id INT 4
- data_seansu TIMESTAMP
- cena_normalna NUMERIC (6,2)



