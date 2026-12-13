# Dokumentacja rozwoju usługi medycznej: Telekonsultacje zdrowotne

Projekt realizowany w ramach zaliczenia przedmiotu **System kontroli wersji** (studia podyplomowe Bioinformatyka, PJATK). Repozytorium dokumentuje kolejne etapy przygotowania, analizy ryzyk oraz kampanii marketingowej dla usługi **Telekonsultacje zdrowotne** z wykorzystaniem systemu Git oraz platformy GitHub.

---

## 1. Opis usługi medycznej oraz dokumentów w projekcie

**Telekonsultacje zdrowotne** to usługa umożliwiająca pacjentom uzyskanie zdalnej porady lekarskiej za pośrednictwem wideokonferencji, telefonu lub komunikatorów internetowych bez konieczności osobistej wizyty w gabinecie. Głównym celem usługi jest poprawa dostępności świadczeń medycznych oraz obniżenie kosztów leczenia.

### Struktura plików w repozytorium
* `README.md` – główna dokumentacja i raport końcowy projektu.
* `opis_uslugi.txt` – charakterystyka usługi telekonsultacji, jej cele oraz sekcja z korzyściami dla pacjentów.
* `plan_wdrozenia.txt` – harmonogram wdrożenia usługi podzielony na 4 etapy.
* `ryzyka.txt` – zestawienie głównych ryzyk technologicznych, diagnostycznych oraz związanych z bezpieczeństwem danych.
* `kampania_marketingowa.txt` – harmonogram działań promocyjnych usługi (utworzony na gałęzi `marketing`).
* `ankieta_pacjentow.txt` – zestaw pytań badających oczekiwania i doświadczenia pacjentów (utworzony na gałęzi `marketing`).
* `images/logo.png` oraz `images/.gitkeep` – katalog zasobów graficznych śledzony przez Git, zawierający logo serwisu.
* `.gitignore` – konfiguracja ignorująca plik roboczy `moje_notatki.txt`, aby nie trafiał do repozytorium.
* `.gitattributes` – konfiguracja wymuszająca traktowanie plików graficznych (`*.png`) jako binarnych.

---

## 2. Instrukcja pracy z repozytorium

### Pobranie repozytorium (klonowanie)
Aby pobrać pełną kopię repozytorium wraz z historią zmian na dysk lokalny, użyj polecenia:
```bash
git clone https://github.com/pd5715/new_service_PD5715.git
cd new_service_PD5715
git branch -a

---

## 3. Wykorzystane polecenia Git i ich zastosowanie w projekcie

* `git init -b main` – inicjalizacja nowego lokalnego repozytorium z główną gałęzią `main`.
* `git status` – bieżąca kontrola stanu plików w katalogu roboczym oraz weryfikacja działania reguł w `.gitignore`.
* `git add <plik>` – dodawanie nowych i zmodyfikowanych plików do indeksu.
* `git commit -m "..."` – zapisywanie kolejnych migawek zmian w historii repozytorium wraz z opisem.
* `git checkout -b marketing` – utworzenie nowej gałęzi `marketing` i przełączenie się na nią.
* `git checkout main` oraz `git merge marketing` – przejście na gałąź główną i scalenie zmian z gałęzi `marketing`.
* `git tag -a v1.0 -m "..."` – utworzenie adnotowanego tagu `v1.0` oznaczającego gotowy plan wdrożenia usługi medycznej.
* `git remote add origin <url>` – powiązanie lokalnego repozytorium ze zdalnym repozytorium na GitHubie.
* `git push -u origin main`, `git push origin marketing`, `git push origin v1.0` – wypchnięcie gałęzi oraz tagu na GitHub.

---

## 4. Napotkane problemy i sposoby ich rozwiązania

1. `Błąd `ERR_CONNECTION_REFUSED` dla `127.0.0.1` podczas autoryzacji GitHub w przeglądarce Opera:**
     * *Przyczyna:* Aktywny VPN w przeglądarce Opera przekierowywał ruch lokalny do lokalnego serwera uwierzytelniania Git Credential Manager (`127.0.0.1`).
     * *Rozwiązanie:* Wyłączenie VPN w Operze na czas logowania pozwoliło dokończyć uwierzytelnienie i wypchnąć repozytorium.
2. `Ostrzeżenia dotyczące końców linii (`LF will be replaced by CRLF`):**
     * *Przyczyna:* Praca w Git Bash na Windowsie przy zapisywaniu plików z poziomu powłoki.
     * *Rozwiązanie:* Git obsługuje konwersję końców linii automatycznie, a dla plików graficznych (`*.png`) dodano regułę `*.png binary` w `.gitattributes`.

---

## 5. Tryb scalania gałęzi `marketing` z gałęzią `main`

Podczas polecenia `git merge marketing` na gałęzi `main` Git zastosował tryb **Fast-forward**.

* **Dlaczego Git wybrał ten tryb:** Gałąź `main` nie miała nowych commitów po punkcie rozgałęzienia z `marketing`, więc historia była liniowa i Git mógł po prostu przesunąć wskaźnik `main` do przodu na ostatni commit z `marketing`.
* **Różnica względem scalania w zadaniu `GIT_7`:** Gdy gałęzie rozwijają się równolegle i mają niezależne commity po rozgałęzieniu, Git wykonuje klasyczne scalanie trójstronne (**3-way merge**), tworząc osobny commit scalający (oraz ewentualnie wymagając rozwiązania konfliktów).
