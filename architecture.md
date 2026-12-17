# MiniLibrary – wstępna architektura systemu

**Sprint:** 0 | **Termin:** 02.12.2026 | **Odpowiedzialność:** osoba 3 – architektura

## 1. Cel i zakres

MiniLibrary to aplikacja webowa wspierająca zarządzanie księgozbiorem i wypożyczeniami w małej bibliotece. Czytelnik przegląda katalog, składa zgłoszenia i sprawdza własne wypożyczenia. Bibliotekarz zarządza książkami, rozpatruje zgłoszenia i rejestruje zwroty.

Niniejszy dokument opisuje wstępny model danych oraz podział systemu na warstwy. Stanowi podstawę do późniejszej implementacji, a nie opis gotowego kodu.

## 2. Technologie

| Element | Technologia |
|---|---|
| Interfejs użytkownika | HTML, CSS, Bootstrap |
| Backend | Python, Django |
| Logika biznesowa | Warstwa Services |
| Dostęp do danych | Django ORM |
| Baza danych | SQLite |

Django zapewnia mechanizmy uwierzytelniania, formularzy i dostępu do danych. SQLite umożliwia przechowywanie danych bez uruchamiania oddzielnego serwera bazodanowego.

## 3. Architektura warstwowa

```text
Przeglądarka użytkownika
          |
          v
Warstwa prezentacji (Django Views, Templates, Forms)
          |
          v
Warstwa logiki biznesowej (Services)
          |
          v
Warstwa dostępu do danych (Django ORM, Models)
          |
          v
Baza danych (SQLite)
```

- **Warstwa prezentacji** – obsługuje żądania HTTP, formularze i widoki HTML. Sprawdza uwierzytelnienie oraz uprawnienia użytkownika, przekazuje dane do logiki biznesowej i wyświetla wynik lub komunikat błędu.
- **Warstwa logiki biznesowej (Services)** – odpowiada za reguły dotyczące zgłoszeń, akceptacji, odrzucenia, zwrotów i dostępności książek. Weryfikuje warunki wykonania operacji, w tym uprawnienia, niezależnie od interfejsu.
- **Warstwa dostępu do danych (Django ORM)** – definiuje modele, relacje, ograniczenia i operacje na danych. Oddziela logikę biznesową od bezpośrednich zapytań SQL.
- **Baza danych (SQLite)** – trwale przechowuje użytkowników, książki i wypożyczenia.

Przykładowy przepływ: bibliotekarz akceptuje zgłoszenie w widoku Django, warstwa Services sprawdza dostępność i zapisuje wypożyczenie za pomocą ORM, a widok prezentuje wynik. Dane pozostają w bazie po zakończeniu działania aplikacji; przy późniejszym uruchomieniu w Dockerze plik bazy wymaga trwałego wolumenu.

## 4. Wstępny model danych

Diagram ERD znajduje się w pliku erd.drawio. Model obejmuje trzy encje. PK oznacza klucz główny, FK – klucz obcy, a NULL – dopuszczalny brak wartości. Typy i długości pól mają charakter projektowy.

### 4.1. User – użytkownik

| Atrybut | Typ logiczny | Ograniczenia | Opis |
|---|---|---|---|
| id | INTEGER | PK, NOT NULL | Identyfikator użytkownika |
| username | VARCHAR(150) | UNIQUE, NOT NULL | Nazwa logowania |
| password_hash | VARCHAR(128) | NOT NULL | Zakodowany skrót hasła |
| email | VARCHAR(254) | NOT NULL | Adres e-mail |
| role | VARCHAR(20) | NOT NULL | READER lub LIBRARIAN |

Na etapie implementacji planuje się wykorzystać mechanizm uwierzytelniania Django i własny model użytkownika oparty na AbstractUser. Atrybut password_hash jest nazwą logiczną z planu projektu; w Django odpowiada wbudowanemu polu password. Hasła nie będą zapisywane w postaci jawnej.

### 4.2. Book – książka

| Atrybut | Typ logiczny | Ograniczenia | Opis |
|---|---|---|---|
| id | INTEGER | PK, NOT NULL | Identyfikator egzemplarza |
| title | VARCHAR(255) | NOT NULL | Tytuł |
| author | VARCHAR(255) | NOT NULL | Autor |
| isbn | VARCHAR(13) | NOT NULL | ISBN w postaci znormalizowanej |
| category | VARCHAR(100) | NOT NULL | Kategoria |
| description | TEXT | Opcjonalne | Opis książki |

Każdy rekord Book oznacza jeden fizyczny egzemplarz. ISBN nie jest unikalny, ponieważ biblioteka może posiadać kilka egzemplarzy tego samego wydania. Dostępność jest wyznaczana na podstawie wypożyczeń, bez osobnego pola w encji Book.

### 4.3. Loan – zgłoszenie / wypożyczenie

| Atrybut | Typ logiczny | Ograniczenia | Opis |
|---|---|---|---|
| id | INTEGER | PK, NOT NULL | Identyfikator wypożyczenia |
| user_id | INTEGER | FK → User.id, NOT NULL | Czytelnik składający zgłoszenie |
| book_id | INTEGER | FK → Book.id, NOT NULL | Wypożyczany egzemplarz |
| loan_date | DATE | NULL | Data akceptacji i rozpoczęcia wypożyczenia |
| due_date | DATE | NULL | Termin zwrotu |
| return_date | DATE | NULL | Rzeczywista data zwrotu |
| status | VARCHAR(20) | NOT NULL | Stan zgłoszenia lub wypożyczenia |

Proponowane stany:

| Status | Znaczenie |
|---|---|
| PENDING | Zgłoszenie oczekujące na decyzję |
| ACTIVE | Zaakceptowane, niezakończone wypożyczenie |
| REJECTED | Odrzucone zgłoszenie |
| RETURNED | Zakończone wypożyczenie |

## 5. Relacje między encjami

- **User 1 : 0..N Loan** – użytkownik może mieć zero lub wiele zgłoszeń i wypożyczeń. Każdy rekord Loan jest przypisany do dokładnie jednego użytkownika.
- **Book 1 : 0..N Loan** – egzemplarz może nie mieć żadnego wypożyczenia albo mieć wiele rekordów wypożyczeń w czasie. Każdy rekord Loan dotyczy dokładnie jednego egzemplarza.

Encja Loan pozwala zachować historię wypożyczeń i powiązać czytelników z książkami. Obie relacje są obowiązkowe po stronie Loan.

## 6. Podstawowe reguły biznesowe

1. Czytelnik może przeglądać katalog, zgłaszać wypożyczenia dostępnych egzemplarzy i sprawdzać wyłącznie własną historię.
2. Bibliotekarz może dodawać, edytować i usuwać książki oraz obsługiwać zgłoszenia i zwroty.
3. Nowe zgłoszenie otrzymuje status PENDING. Daty wypożyczenia, terminu zwrotu i rzeczywistego zwrotu pozostają wtedy puste.
4. Akceptacja zgłoszenia (PENDING → ACTIVE) jest możliwa tylko wtedy, gdy egzemplarz nie ma aktywnego wypożyczenia. Ustalana jest data rozpoczęcia oraz termin zwrotu: data rozpoczęcia + 14 dni.
5. Odrzucenie zgłoszenia (PENDING → REJECTED) nie powoduje wypożyczenia ani blokady dostępności egzemplarza.
6. Rejestracja zwrotu (ACTIVE → RETURNED) zapisuje rzeczywistą datę zwrotu i ponownie udostępnia egzemplarz.
7. Książka jest dostępna, jeżeli nie istnieje dla niej Loan o statusie ACTIVE. Przeterminowane wypożyczenie pozostaje aktywne do chwili zwrotu; zaległość można wyznaczyć na podstawie statusu i upływu terminu.
8. Nie mogą istnieć dwa rekordy ACTIVE dla tego samego book_id. Docelowo reguła będzie egzekwowana zarówno w Services, jak i przez warunkowe ograniczenie unikalności w bazie danych. Akceptacja i zapis powinny stanowić jedną transakcję.
9. Wstępnie przyjęto, że oczekujące zgłoszenia nie rezerwują egzemplarza, więc może istnieć kilka zgłoszeń PENDING. Dostępność musi zostać sprawdzona ponownie przy akceptacji.
10. Wstępnie przyjęto ochronę historii: usunięcie książki lub użytkownika powiązanego z rekordami Loan będzie blokowane, aby nie utracić historii wypożyczeń.

## 7. Podsumowanie

Przyjęte rozwiązanie pozwala rozdzielić interfejs, logikę biznesową i dane, co ułatwi podział zadań w zespole. Model jest zgodny z trzema encjami określonymi w planie MiniLibrary. Szczegóły implementacji, migracje, testy i pozostałe diagramy zostaną opracowane w następnych sprintach.
