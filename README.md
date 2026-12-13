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
git clone [https://github.com/pd5715/new_service_PD5715.git](https://github.com/pd5715/new_service_PD5715.git)
cd new_service_PD5715
