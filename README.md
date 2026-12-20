# Yo-Lingo Platform – Platforma E-learningowa do Nauki Języków

**Zespół:** Alicja Kudła, Wiktor Patajewicz
**Technologia:** Python 3 · Flask · SQLite · Jinja2 · HTML/CSS

---

## 1. Opis aplikacji

**Yo-Lingo** to webowa platforma e-learningowa do nauki języków obcych. Aplikacja
obsługuje trzy role użytkowników, z których każda ma dedykowany panel:

- **Słuchacz (STUDENT)** – przegląda i wyszukuje kursy, zapisuje się na nie poprzez
  symulowaną bramkę płatności (BLIK), śledzi swoje kursy i komunikuje się z lektorem.
- **Lektor (TEACHER)** – tworzy autorskie kursy, dodaje materiały dydaktyczne
  (PDF/wideo/link) do lekcji, odpowiada na wiadomości słuchaczy.
- **Administrator (ADMIN)** – zarządza użytkownikami (blokowanie/odblokowanie),
  usuwa kursy, przegląda statystyki finansowe platformy.

## 2. Wykorzystane technologie

| Warstwa | Technologia |
|---|---|
| Backend / logika | Python 3, Flask 3 |
| Baza danych | SQLite 3 (10 tabel relacyjnych) |
| Model AI | scikit-learn (Gradient Boosting), pandas, joblib |
| Szablony / widoki | Jinja2 (autoescaping → ochrona przed XSS) |
| Interfejs | HTML5 + CSS3 (Google Fonts: Space Grotesk, Bebas Neue) |
| Bezpieczeństwo | `werkzeug.security` – haszowanie haseł (scrypt) |

## 3. Mechanizmy bezpieczeństwa

- **Haszowanie haseł** algorytmem scrypt (`generate_password_hash` / `check_password_hash`) –
  hasła nigdy nie są przechowywane jawnie.
- **Zapytania parametryzowane** (placeholdery `?`) w całej aplikacji – ochrona przed SQL Injection.
- **Walidacja danych po stronie serwera** (format e-mail, długość hasła ≥ 6 znaków,
  poprawność roli/poziomu/ceny).
- **Kontrola ról i autoryzacja obiektowa** – każdy panel sprawdza rolę z sesji; lektor może
  dodać materiał tylko do lekcji we własnym kursie.
- **Egzekwowanie kluczy obcych** (`PRAGMA foreign_keys = ON`) – spójność danych przy usuwaniu.
- **Klucz sesji** pobierany ze zmiennej środowiskowej, tryb debug wyłączony domyślnie.

## 4. Struktura katalogów

```
projekt/
│
├── app.py             # Serwer Flask – cała logika aplikacji (routing, walidacja, DB)
├── schema.sql         # Skrypt tworzący strukturę bazy (10 tabel)
├── requirements.txt   # Lista zależności Pythona
├── .gitignore         # Pliki ignorowane przez git (venv, baza, cache)
├── yo_lingo.db        # Plik bazy SQLite (generowany automatycznie przy 1. starcie)
├── css/
│   ├── style.css      # Globalny arkusz stylów
│   └── logo.svg       # Logo aplikacji
├── templates/
│   ├── index.html     # Strona główna – wyszukiwarka i lista kursów
│   ├── login.html     # Logowanie, rejestracja, reset hasła
│   ├── student.html   # Panel słuchacza
│   ├── teacher.html   # Panel lektora
│   ├── prediction.html # Prognoza AI: formularz, wynik, historia prognoz
│   └── admin.html     # Panel administratora
├── ml/
│   ├── features.py    # cechy, klasy i preprocessing modelu
│   ├── models/        # model.joblib i model_info.json
│   ├── 01_data_preparation.ipynb  # Etap 1: przygotowanie danych
│   └── 02_model_training.ipynb    # Etap 2 i 3: trenowanie i wybór modelu
├── scripts/
│   └── seed_demo_data.py  # dane przykładowe
└── tests/
    └── test_prediction.py  # testy T01-T09 modułu AI
```

## 5. Instalacja i uruchomienie

### Pobranie projektu
1. Wejdź na stronę https://github.com/xVictorPx/Project_WebApplication_Yo-Lingo
2. Pobierz projekt jako zip lub sklonuj repozytorium.

### Wymagania wstępne
- Python 3.10+ zainstalowany w systemie.

### Krok po kroku (Windows / PowerShell)

```powershell
# 1. Wejdź do katalogu projektu
cd Project_WebApplication_Yo-Lingo

# 2. Utwórz i aktywuj środowisko wirtualne
python -m venv venv
.\venv\Scripts\Activate.ps1

# 3. Zainstaluj zależności
pip install -r requirements.txt

# 4. Uruchom aplikację (baza utworzy się automatycznie wraz z danymi startowymi)
python app.py
```

### Linux / macOS

```bash
cd Project_WebApplication_Yo-Lingo
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

Po uruchomieniu aplikacja jest dostępna pod adresem: **http://127.0.0.1:5000**

> Aby uruchomić w trybie deweloperskim (auto-reload, debugger), ustaw zmienną
> środowiskową `FLASK_DEBUG=1` przed startem.

## 6. Konta testowe (dane startowe)

Przy pierwszym uruchomieniu baza zostaje zasilona kontami demonstracyjnymi.
Hasło dla wszystkich kont: **`password`**

| Rola | E-mail |
|---|---|
| Administrator | `admin@yo-lingo.pl` |
| Lektor | `marta.nowak@lektor.pl` |
| Słuchacz | `jan.kowalski@student.pl` |

### Dane przykładowe

Skrypt `scripts/seed_demo_data.py` dodaje do bazy 14 słuchaczy (np. `anna.wisniewska@student.pl`, hasło też `password`), ich zapisy na kursy z postępem i płatnościami, wiadomości do lektorów, prognozy modelu AI oraz profile słuchaczy i historię ich aktywności w kursach. Prognozy liczy prawdziwy model na danych studentów ze zbioru testowego OULAD, większość z nich jest w historii lektora Marty Nowak. Skrypt uruchamia się raz, z folderu aplikacji; ponowne uruchomienie niczego nie dubluje.

```powershell
python scripts/seed_demo_data.py
```

## 7. Operacje na danych (CRUD)

- **Create:** rejestracja użytkownika, dodawanie kursów, materiałów, zapisy na kurs, wiadomości.
- **Read:** logowanie, lista i filtrowanie kursów, panele ról, statystyki.
- **Update:** zmiana statusu użytkownika (blokada/odblokowanie) przez admina.
- **Delete:** usuwanie kursu przez admina (z kaskadowym usunięciem powiązań).


## 8. Widoki w aplikacji

### 1. Strona główna — katalog kursów (/)
Publiczna strona startowa z dużym logo, hero sekcją i statystykami platformy. Wyszukiwarka z filtrami: po nazwie, języku (8 języków) i poziomie CEFR (A1–C2). Każda karta kursu prezentuje flagę języka, poziom, opis, lektora, liczbę lekcji i cenę.

<img width="1895" height="847" alt="image" src="https://github.com/user-attachments/assets/47c0acd6-9784-46a5-8022-292e206cd393" />
<img width="1904" height="914" alt="image" src="https://github.com/user-attachments/assets/5085af9a-f73c-4b8b-aa0b-daa63943cddf" />
<img width="1905" height="914" alt="image" src="https://github.com/user-attachments/assets/83eb46b5-a041-4d69-bd3f-2cb446a0ee56" />



### 2. Logowanie i rejestracja (/login)
Scentralizowany panel autoryzacji. Formularz logowania (e-mail + hasło), rejestracja nowego konta z wyborem roli (Słuchacz / Lektor), powtórzeniem hasła i walidacją po stronie serwera, oraz formularz resetu hasła. Hasła haszowane algorytmem scrypt.

<img width="1904" height="914" alt="image" src="https://github.com/user-attachments/assets/aa15cebb-13cf-4107-a42b-7be86f7cea7e" />
<img width="1902" height="861" alt="image" src="https://github.com/user-attachments/assets/7d260a4d-a3f9-445a-8ad1-bdb7115f31d7" />


### 3. Szczegóły kursu (/course/<id>)
Publiczny widok kursu przed zapisem (UC-15). Sekcja główna z opisem, programem nauczania (listą lekcji bez materiałów) oraz sticky-karta zakupowa z ceną, lektorem, liczbą lekcji i CTA — w zależności od roli: „Zapisz się i zapłać", „Zaloguj się", lub „Przejdź do lekcji" (gdy już zapisany).

<img width="1918" height="913" alt="image" src="https://github.com/user-attachments/assets/2e71f559-ada3-4f7b-b4a3-7ec4a286aca4" />



### 4. Bramka płatności (/course/checkout/<id>)
Krok 2 procesu zakupu (UC-6). Wybór metody płatności (BLIK / Karta / Przelew) z dynamicznym formularzem, kod BLIK 6-cyfrowy lub dane karty, akceptacja regulaminu, podsumowanie zamówienia z rozbiciem VAT 23%. Walidacja danych płatności po stronie serwera przed zaksięgowaniem.

<img width="1919" height="915" alt="image" src="https://github.com/user-attachments/assets/bb307235-e34f-475d-b9b9-8d2f5f9a26d4" />

### 5. Panel słuchacza (/student/dashboard)
Pulpit ucznia z listą opłaconych kursów (pasek postępu, dane lektora), przyciskami „Przejdź do lekcji" i „Anuluj zapis", oraz wewnętrzny komunikator z lektorami (skrzynka z badge'em „Nowa" dla nieprzeczytanych wiadomości, formularz wysyłki).

<img width="1904" height="913" alt="image" src="https://github.com/user-attachments/assets/52550486-feb0-4da9-9c67-2b2d789e7a6f" />


### 6. Panel lektora (/teacher/dashboard)
Pulpit dydaktyczny z 4 kafelkami statystyk (liczba kursów, zapisani słuchacze, łączny przychód, wiadomości), formularzem tworzenia nowego kursu, oraz listą własnych kursów z akcjami: edytuj, zakończ/aktywuj, usuń, podgląd lekcji. Skrzynka odbiorcza komunikatora po prawej.

<img width="1902" height="914" alt="image" src="https://github.com/user-attachments/assets/9d051fc5-e927-4bbf-aa46-93cb5625c872" />


### 7. Widok lekcji w trybie edycji (/course/<id>/lessons jako lektor)
Program kursu z rozwijaną listą lekcji. Dla właściciela: formularz dodawania nowej lekcji, edycja tytułu / opisu / kolejności każdej lekcji, dodawanie i usuwanie materiałów (PDF / wideo / link) oraz usunięcie całej lekcji. Tryb edycji oznaczony fioletowym badgem.

<img width="1905" height="917" alt="image" src="https://github.com/user-attachments/assets/f2aed164-b380-4fde-9397-cb6f984dc7e4" />


### 8. Widok lekcji dla ucznia (/course/<id>/lessons jako student)
Ten sam ekran w trybie read-only: lista lekcji z opisami i klikalne karty materiałów (otwierają się w nowej karcie). Dostępny tylko po zapisaniu się na kurs — autoryzacja sprawdzana po stronie serwera.

<img width="1917" height="914" alt="image" src="https://github.com/user-attachments/assets/6cfa0608-a8aa-473b-bc9c-aa121a31e074" />


### 9. Panel administratora (/admin/dashboard)
Konsola administratorska z 4 kafelkami statystyk finansowych (łączny przychód, transakcje, użytkownicy, aktywne kursy), tabelą zarządzania użytkownikami (blokowanie / odblokowanie) i listą kursów z możliwością usunięcia.

<img width="1902" height="914" alt="image" src="https://github.com/user-attachments/assets/4ef43a6d-1327-4adb-b890-bf8412799c42" />
<img width="1902" height="914" alt="image" src="https://github.com/user-attachments/assets/49aede11-3e6d-4c3f-93e1-75e22006e9f1" />


### 10. Mój profil (/profile)
Edycja danych konta dla każdej roli (UC-12). Dwa formularze: aktualizacja imienia / nazwiska / e-maila oraz zmiana hasła z weryfikacją obecnego. Walidacja unikalności e-maila i siły hasła po stronie serwera.

<img width="1919" height="914" alt="image" src="https://github.com/user-attachments/assets/c3a528d5-571f-473d-970a-3cd3814fc851" />


## 9. Moduł AI: prognoza sukcesu słuchacza

Lektor może sprawdzić, jak prawdopodobnie zakończy się kurs dla jego słuchacza. Model przewiduje jedną z trzech klas na podstawie danych z pierwszych 90 dni kursu:

| Klasa | Znaczenie |
|---|---|
| dobre wyniki (`good`) | kurs zaliczony z wyróżnieniem |
| przeciętne wyniki (`average`) | kurs zaliczony |
| wymaga wsparcia (`at_risk`) | ryzyko niezaliczenia albo rezygnacji |

Model (Gradient Boosting, F1-macro 0,597 na zbiorze testowym) został wytrenowany na zbiorze Open University Learning Analytics Dataset (OULAD, licencja CC BY 4.0). Dane pochodzą z brytyjskich kursów uniwersyteckich prowadzonych zdalnie, więc w Yo-Lingo model ma charakter demonstracyjny. Szczegóły przygotowania danych i wyboru modelu są w notebookach w folderze `ml/`.

Przygotowane dane (`ml/data/prepared_data.csv`, `train.csv`, `test.csv`) są w repozytorium, więc notebook `02_model_training.ipynb` działa od razu. Notebook `01_data_preparation.ipynb` potrzebuje surowych danych OULAD (ok. 450 MB): archiwum https://archive.ics.uci.edu/static/public/349/open+university+learning+analytics+dataset.zip trzeba rozpakować do `ml/data/oulad/`.

### Widok Prognoza AI (/teacher/prediction)

- formularz z danymi słuchacza: wiek, płeć, wykształcenie, niepełnosprawność, liczba wcześniejszych podejść, punkty kursów, termin zapisu, a także wyniki i aktywność do 90. dnia kursu,
- walidacja po stronie serwera: wymagane pola, typy, zakresy, dozwolone kategorie i spójność danych (np. wynik większy od 0 wymaga oddanej pracy). Przy błędzie wyświetla się komunikat i predykcja nie jest wykonywana,
- wynik: przewidywana klasa, jej opis, prawdopodobieństwo w procentach i prawdopodobieństwa wszystkich klas,
- historia prognoz lektora z filtrowaniem po klasie, sortowaniem i eksportem do CSV (`/teacher/predictions.csv`).

Model jest wczytywany z pliku `ml/models/model.joblib` przy starcie aplikacji, bez ponownego trenowania. Zapisany Pipeline zawiera też preprocessing, więc dane z formularza przechodzą dokładnie te same przekształcenia co przy trenowaniu. Jeśli pliku modelu brakuje, aplikacja działa dalej, a widok prognozy pokazuje komunikat o niedostępnym modelu.

### Dane z platformy

Część pól formularza Yo-Lingo zna sama, więc lektor nie musi ich przepisywać:

- słuchacz w "Moim profilu" uzupełnia opcjonalne dane do prognozy: wiek, wykształcenie, płeć i niepełnosprawność (tabela `student_profiles`),
- aplikacja zapisuje aktywność słuchacza w kursie: każde wejście na stronę lekcji i każde otwarcie materiału (tabela `activity_log`). Materiały otwierają się przez trasę `/material/<id>/open`, która zapisuje zdarzenie i przekierowuje do materiału,
- w widoku prognozy lektor wybiera słuchacza i kurs, a przycisk "Pobierz dane z platformy" wypełnia 6 z 12 pól: 4 pola z profilu oraz liczbę kliknięć i dni z aktywnością w pierwszych 90 dniach od zapisu na kurs. Pola z platformy są oznaczone i można je poprawić,
- pozostałe pola (wyniki prac, liczba podejść, punkty, termin zapisu) lektor wpisuje ręcznie, bo Yo-Lingo nie ma jeszcze prac i ocen.

Lektor widzi dane tylko swoich kursów, a słuchacz może otworzyć tylko materiały kursów, na które jest zapisany. Model był uczony na danych OULAD, więc liczby z Yo-Lingo nie mają tej samej skali; w aplikacji prognoza ma charakter demonstracyjny.

### Tabela `predictions`

| Pole | Typ | Znaczenie |
|---|---|---|
| id | INTEGER | klucz główny |
| created_at | DATETIME | data i czas wykonania prognozy |
| teacher_id | INTEGER | lektor, który wykonał prognozę (klucz obcy do `users`) |
| student_id | INTEGER | słuchacz, którego dotyczy prognoza, opcjonalnie (klucz obcy do `users`) |
| input_data | TEXT (JSON) | komplet danych wejściowych z formularza |
| model_name | TEXT | nazwa modelu i data jego trenowania |
| prediction | TEXT | przewidywana klasa: `good`, `average` albo `at_risk` |
| probability | REAL | prawdopodobieństwo przewidywanej klasy w skali 0-1 |

Tabela jest w `schema.sql`. Przy każdym starcie aplikacja wykonuje schemat z `CREATE TABLE IF NOT EXISTS`, więc w istniejącej bazie brakująca tabela zostaje dodana bez utraty danych. Zapis używa zapytań parametryzowanych, a błąd bazy jest obsługiwany: aplikacja informuje, że prognozy nie zapisano.

Tabele dla danych z platformy:

| Tabela | Pola |
|---|---|
| `student_profiles` | user_id (klucz główny i obcy do `users`), age_band, highest_education, gender, disability, updated_at |
| `activity_log` | id, student_id, course_id, material_id, event_type (`LESSON_VIEW` albo `MATERIAL_OPEN`), created_at |

### Testy (T01-T09)

```powershell
python -m unittest tests.test_prediction -v
```

Testy działają na tymczasowej kopii bazy, więc nie zmieniają `yo_lingo.db`.

| ID | Przypadek testowy | Oczekiwany rezultat | Rzeczywisty rezultat | Status |
|---|---|---|---|---|
| T01 | Uruchomienie aplikacji z plikiem modelu | Model zostaje wczytany bez treningu | model Gradient Boosting wczytany z `model.joblib` | OK |
| T02 | Poprawne, nowe dane wejściowe | Wyświetlana jest klasa i jej prawdopodobieństwo | wyświetlono "wymaga wsparcia", 46% | OK |
| T03 | Puste pole lub typ niezgodny z wymaganiami | Czytelny komunikat, brak niepoprawnej predykcji | komunikaty o wymaganym polu i o liczbie, brak wyniku i zapisu | OK |
| T04 | Wartość poza zakresem lub niedozwolona kategoria | Walidacja odrzuca błędne dane | odrzucono wynik 150 i kategorię spoza listy, brak zapisu | OK |
| T05 | Poprawnie wykonana predykcja | W bazie zapisano wszystkie wymagane informacje | rekord z datą, nazwą modelu, klasą, prawdopodobieństwem i danymi w JSON | OK |
| T06 | Ponowne uruchomienie aplikacji | Zapisany rekord pozostaje dostępny | po ponownej inicjalizacji bazy rekordy nadal są w bazie i w historii | OK |
| T07 | Brak pliku modelu lub błąd bazy danych | Aplikacja obsługuje błąd, nie ogłasza sukcesu zapisu | komunikat o niedostępnym modelu; przy błędzie bazy komunikat o nieudanym zapisie | OK |
| T08 | Pobranie danych z platformy | Formularz wypełnia się danymi z profilu i aktywności | wypełniono 6 z 12 pól: profil słuchacza, 2 zdarzenia, 1 aktywny dzień | OK |
| T09 | Dostęp do danych z platformy | Brak dostępu do cudzych kursów i materiałów | materiał z niezapisanego kursu zablokowany i niezalogowany; dane obcego kursu niedostępne | OK |
