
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

2.  Średnie obłożenie seansu (w %) - Sprawdź, jakiego typu są sprzedane i miejsca i co robi z nimi dzielenie.

Oliwier put below query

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
- The first select treats every cinema hall with equal weight.

The query calculates an average of percentages, which means that a screening in an 80-seat auditorium carries the same weight as a screening in a 220-seat auditorium.

Oliwier’s report calculates the average across screenings, giving each screening equal weight.

In this case, weighted occupancy is more appropriate because it is calculated as SUM(tickets_sold) / SUM(seats_available), meaning the total number of tickets sold relative to the total number of available seats.

Do sprawdzenia !!!!!
Obłożenie powyżej 100%. Jeśli sprzedanych biletów jest więcej niż miejsc, to oznacza błąd w danych.
Dane w sale. Warto sprawdzić, czy nie ma sal z 0 miejsc (dzielenie przez zero) i czy sala w seanse na pewno istnieje w sale.
 
4. Przychód z biletów w grudniu (zł) - Jakiego typu jest data_seansu? Co znaczy '2025-12-31' dla kolumny z godziną?
5. Posiadacze karty bez żadnego biletu w IV kwartale -  Czy w kolumnie klient_id w tabeli bilety są NULL-e? Co NOT IN robi z NULL-em na liście?
6. Klienci bez adresu e-mail - Jak w SQL sprawdza się, czy wartość jest pusta?
7. Bilety ulgowe i szkolne w Krakowie - W jakiej kolejności SQL czyta AND i OR?
8. Przychód z baru w IV kwartale (zł) - Ile wierszy powstaje dla seansu, który ma 40 biletów i 10 transakcji w barze?
9. Seanse w grudniu bez ani jednego sprzedanego biletu - Jaką wartość ma b.data_zakupu w wierszu seansu, który nie ma żadnego biletu?
10. Najlepsze kino IV kwartału: przychód z biletów (zł) - Czy nazwa kina jest unikalna? Sprawdź tabelę kino.kina.
11. Udział biletów kupionych online (w %) - Jakie wartości są w kolumnie kanal? Sprawdź DISTINCT.
12. Najpopularniejszy film kwartału (tytuł) - To zapytanie jest w porządku. Wpisz tytuł filmu.
13. Rezerwacje grupowe w grudniu (liczba grup) - Jakiego typu jest data_wizyty? Jak porównuje się teksty?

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



