## 📄 Projekt: System Wyceny Ubezpieczeń Samochodowych

### 🎯 Cel Projektu
Stworzenie **nowej tabeli transakcyjnej** zawierającej finalną cenę ubezpieczenia dla każdego powiązanego klienta i samochodu, bazując na określonych regułach naliczania rabatów i dopłat.

### ⚙️ Reguły Biznesowe i Mechanizmy Wyceny
**Cena bazowa** ubezpieczenia podlega modyfikacji na podstawie następujących kryteriów:

#### 1. Rabat Krajowy (Procentowy)
* Klienci z **Chin** lub **Polski** otrzymują **30% zniżki** na cenę bazową.

#### 2. Wycena Ze Względu na Rocznik Samochodu (Kwotowa Modyfikacja Ceny Bazowej)
* Samochody wyprodukowane w latach **2000 – 2015**: Modyfikacja ceny bazowej o **+2500 zł**.
* Samochody wyprodukowane w latach **1980 – 1999**: Modyfikacja ceny bazowej o **+2200 zł**.
* Samochody wyprodukowane w latach **1940 – 1979**: Modyfikacja ceny bazowej o **+1300 zł**.

#### 3. Dopłata za Adres E-mail (Procentowa)
* Jeśli adres e-mail klienta **zawiera frazę 'apple'**, do ceny doliczana jest **dopłata 40%**.

#### 4. Rabat za Liczbę Ubezpieczonych Pojazdów (Procentowy, Skumulowany)
* Za każdy samochód ubezpieczony przez danego klienta naliczany jest dodatkowy rabat w wysokości **5%**, *gdzie zniżki sumują się proporcjonalnie do ilości samochodów* (np. 2 samochody = 10% rabatu, 3 samochody = 15% rabatu).

### 📊 Oczekiwana Struktura Danych (Tabela Relacyjna)
Docelowo ma powstać tabela trwale łącząca klienta z ubezpieczonym pojazdem oraz wynikową kalkulacją ceny.

| Kolumna | Opis |
| :--- | :--- |
| **ID\_ubezpieczenia** | Unikalny identyfikator transakcji/polisy. |
| **ID\_klienta** | Klucz obcy do tabeli Klientów. |
| **ID\_samochodu** | Klucz obcy do tabeli Samochodów. |
| **Cena\_bazowa\_zł** | Początkowa cena ustalana na podstawie rocznika (z reguły 2). |
| **Cena\_po\_rabatach\_zł** | Ostateczna cena po zastosowaniu wszystkich reguł (1, 3 i 4). |
