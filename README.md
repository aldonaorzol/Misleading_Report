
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

<img width="155" height="190" alt="image" src="https://github.com/user-attachments/assets/24af379f-341f-431c-8d64-3ac0bbd42f69" />

As we can see number of rows is correct for every table. 

2. 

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
- skrot TEXT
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



