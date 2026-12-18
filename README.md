# Plan zajęć UZ — 22BN-AI-ND (Bezpieczeństwo Narodowe)

Lekka aplikacja webowa (PWA) dla grupy **22BN-AI-ND** (Uniwersytet Zielonogórski) gotowa do hostowania na **GitHub Pages** lub zapakowania jako aplikacja na Androida.

## Co potrafi aplikacja
- **Odliczanie na żywo:** pokazuje czas do startu najbliższych zajęć lub pasek postępu trwającego bloku wraz z podglądem przerwy i kolejnej sali.
- **Interaktywna mapa Kampusu A:** wyczyszczony plan z precyzyjnymi konturami SVG wszystkich 25 budynków. Budynek aktualnych lub wybranych zajęć **pulsuje** z efektem radaru, a mapa obsługuje przybliżanie (pinch-to-zoom) i przesuwanie.
- **Nawigacja piesza:** przycisk „Prowadź” otwiera Google Maps prosto pod wybrany budynek na Kampusie A.
- **Automatyczna synchronizacja i wykrywanie zmian:** po uruchomieniu aplikacja pokazuje natychmiast kopię offline z pamięci telefonu, a w tle pobiera najnowszą wersję planu. Jeśli zmieniła się sala, godzina lub doszły zajęcia — pojawia się żółty baner z listą dokładnych różnic.
- **Filtr promotora:** jednym kliknięciem ukrywa nakładające się seminaria pozostałych promotorów oraz (opcjonalnie) piątkowe bloki zdalne.
- **Linki do Google Classroom:** automatycznie wyciągane z opisów w pliku `.ics`.

---

## Jak wrzucić na GitHub i uruchomić (5 minut)

### 1. Utwórz repozytorium i wgraj pliki
1. Na GitHubie utwórz nowe publiczne repozytorium (np. `plan-uz-22bn`).
2. Rozpakuj archiwum i wrzuć **całą zawartość** folderu `plan-uz-22bn` do repozytorium (pamiętaj o ukrytym folderze `.github/workflows/sync-plan.yml`).

### 2. Włącz GitHub Pages
1. Wejdź w **Settings → Pages**.
2. W sekcji **Build and deployment** wybierz **Source: Deploy from a branch**, gałąź `main` oraz folder `/ (root)`, a następnie kliknij **Save**.
3. Po ~1 minucie aplikacja będzie działać pod adresem `https://TWOJ-LOGIN.github.io/plan-uz-22bn/`.

### 3. Włącz automatyczne pobieranie planu (bez zakładania zewnętrznych kont)
W repozytorium znajduje się gotowy plik `.github/workflows/sync-plan.yml`.
1. Wejdź w **Settings → Actions → General → Workflow permissions** i zaznacz **Read and write permissions**, po czym zapisz.
2. Wejdź w zakładkę **Actions**, wybierz **Automatyczna synchronizacja planu UZ** i kliknij **Run workflow**, aby przetestować pierwsze pobranie.
Od tej pory GitHub sam co 2 godziny sprawdzi serwer `plan.uz.zgora.pl` i zaktualizuje `data/plan.ics` — bez żadnego problemu z CORS.

### 4. (Opcjonalnie) Pobieranie na żywo w sekundzie otwarcia — Cloudflare Worker
Jeśli chcesz, żeby aplikacja sprawdzała serwer uczelni dosłownie w sekundzie uruchomienia (zamiast czekać do 2h na cykl GitHub Actions):
1. Załóż darmowe konto na [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages → Create Worker**.
2. Wklej kod z pliku `cloudflare-worker/worker.js` i kliknij **Deploy**.
3. Otrzymany adres `https://...workers.dev` wklej w aplikacji w menu **⚙ Ustawienia** (albo wpisz na stałe w `js/config.js` w polu `defaultWorkerUrl`).

### 5. Instalacja na telefonie (Android)
- **Najprościej (PWA):** Otwórz link GitHub Pages w Chrome na telefonie → menu (⋮) → **Dodaj do ekranu głównego**. Ikona pojawi się jak normalna aplikacja i będzie działać również offline.
- **Plik APK (np. WebIntoApp):** Jako adres URL strony w kreatorze podaj link do swojego GitHub Pages — wtedy każda zmiana w planie i kodzie na GitHubie odświeży się w APK automatycznie.
