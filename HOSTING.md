# Przeniesienie strony na hosting

Strona jest statyczna: HTML, CSS i JavaScript. Nie wymaga Node.js, bazy danych ani etapu kompilacji na serwerze.

1. Utwórz paczkę: `python3 scripts/build_hosting.py /workspace/artifacts/robertcygan-website.zip`.
2. Rozpakuj jej zawartość do katalogu publicznego hostingu, np. `public_html`. Plik `index.html` powinien znajdować się bezpośrednio w tym katalogu.
3. Zachowaj katalogi `assets/`, `animations/` i `downloads/` oraz wielkość liter w nazwach. Hosting musi pozwalać pobierać pliki `.exe` i `.apk` oraz odtwarzać `.mp4`.
4. Włącz HTTPS w panelu hostingu. Sprawdź stronę główną, wszystkie demonstracje, pobieranie CV i `downloads/InvoiceFlowAI.exe`.
5. Jeśli hosting ma cache, wyczyść go po aktualizacji strony.

Skrypt pakuje pliki publiczne bez katalogu Git, testów, źródłowych załączników i pliku `CNAME`, który dotyczy GitHub Pages. Nie publikuje strony ani nie zmienia DNS. Paczka zawiera także dotychczasowe pliki strony, w tym PDF-y, APK i wcześniejszy panel Steigen.

## Nowe projekty

- `flexit-lederpanel.html` — ekran demonstracyjny aplikacji Android (Start/Stopp i Fravær) oraz panel z załącznika, nowe logo FlexiT, kalendarz i zatwierdzanie. Dane prototypu są fikcyjne, a zmiany zapisywane w lokalnej pamięci przeglądarki.
- `animations/flexit.html` — podgląd FlexiT w projektach korzysta z dostarczonego filmu `animations/assets/flexit-demo-18s-square.mp4` (18 s, 1080 × 1080) w powiększeniu; kafelek odtwarza dostarczony `animations/assets/flexit-preview.mp4`. Cały kadr jest widoczny; film zapętla się i domyślnie jest wyciszony. Kliknięcie podglądu otwiera większy odtwarzacz, a „Prøv lederpanelet” nadal prowadzi do interaktywnego prototypu.
- `utgiftsanalyse.html` — nowa publiczna demonstracja inspirowana analizą z załącznika: filtry, kategorie, dostawcy, fakturalinijki i CSV. Wszystkie rekordy powstają syntetycznie; oryginalnego zbioru finansowego nie włączono.
- `eiendomsskatt-simulasjon-2010-2026.html` — publiczna demonstracja z fikcyjnymi okręgami, obracaną mapą 3D z wysokością brył według wybranego miernika, osią czasu, filtrem zwolnień i zmianą promillesats. MapLibre jest hostowane lokalnie; geometria gminy i dane są fikcyjne. Nie zawiera rzeczywistej geografii ani danych podatkowych Steigen.
- `invoiceflowai.html` i `downloads/InvoiceFlowAI.exe` — prezentacja koncepcyjna oraz niezmieniony plik Windows od właściciela. Animacja nie jest nagraniem aplikacji. Pliku EXE nie uruchamiano w środowisku Linux.
- `animations/` — osobny, samowystarczalny warsztat animacji. Każdy projekt ma własne pliki HTML, CSS i JS. Mapa plików i instrukcja są w `animations/README.md`, a galeria w `animations/index.html`. Stare adresy `project-preview.html?project=…`, `fakass-demo.html` i `eiendomsskatt-demo.html` przekierowują do nowych plików. Skrypt pakowania dołącza również cały katalog `animations/`.

Nowe demonstracje oraz fonty i ikony strony głównej działają bez CDN. Metadane istniejących kart GitHub nadal korzystają z `api.github.com`, a istniejący generator QR z `api.qrserver.com`. Starsze strony mogą korzystać z Google Fonts. Pobieranie E-Skatt dla Windows nadal prowadzi do istniejącego wydania GitHub.

Dotychczasowy panel Steigen i pobieranie E-Skatt mają bramki hasłowe w JavaScript, które nie zapewniają kontroli dostępu na serwerze. Jeżeli pliki mają być prywatne, przed publikacją włącz dla nich ochronę po stronie hostingu. Nowe publiczne dema gminne zawierają wyłącznie syntetyczne dane.

## Sprawdzenie lokalne

Z katalogu repozytorium: `python3 -m http.server 8000 --bind 127.0.0.1`.

Testy: `python3 -m unittest discover -s tests -v`. Wymagają biblioteki Python Playwright i Chromium. W przygotowanym środowisku są dostępne; domyślna ścieżka to `/usr/bin/chromium`, można ją zmienić zmienną `CHROMIUM_PATH`. Testy uruchamiają własny serwer lokalny i osobne sesje przeglądarki.

Fonty i Font Awesome mają zachowane licencje, wersje i sumy integralności w `assets/vendor/`.

## Certyfikaty i stopka

Nazwy certyfikatów w kompetencjach i w kafelkach otwierają ten sam oryginalny PDF w lokalnym podglądzie PDF.js. Dostępne dokumenty to PCAP (`python.pdf`), Power BI (`bi.pdf`), Excel (`excel.pdf`), Cybersecurity (`cyber.pdf`) i Data Science (`datascience.pdf`). Podgląd obsługuje pobieranie, otwieranie PDF w osobnej karcie i nawigację po stronach.

KSE oczekuje na dokument, co potwierdził właściciel strony. W repozytorium ani jego dostępnej historii nie ma PDF-ów ACCA i ISO/IEC 27001; kafelki informują, że dokument nie został opublikowany. Nie zastąpiono ich innymi certyfikatami. Po otrzymaniu plików należy dodać poprawne odnośniki do obu miejsc.

Stopka wskazuje G-PSI – GovTech Solutions jako twórcę strony, z logo z dostarczonych materiałów i odnośnikiem do `https://www.gpsi.ai`.

## Kolejność i filmy projektów

InvoiceFlowAI → FlexiT → fx Translator → Eiendomsskatt → ControlIQ → Utgiftsanalyse. E-Skatt Assistent i FAKASS są tymczasowo ukryte. Podglądy MP4 startują bez kliknięcia, wyciszone i zapętlone; pauza, ograniczenie ruchu i zatrzymywanie poza ekranem pozostają dostępne. Czwarty kafelek otwiera `eiendomsskatt-promo-v3/promo.html` w powiększeniu. Przy kopiowaniu hostingu należy zachować również cały ten katalog.

Strona otwiera się nagłówkiem profilowym ze zdjęciem. Bezpośrednio pod nim znajduje się sekcja Prosjekter, przed częścią biograficzną. Nawigacja i numeracja sekcji odpowiadają tej kolejności. Nagłówki biografii i kompetencji mają wspólny rozmiar oraz wyrównanie do górnej krawędzi.

Podglądy w kafelkach są zoptymalizowanymi plikami MP4 w `animations/assets/previews/`. Dla Eiendomsskatt w kafelku używany jest film z pełnym obrazem promo v3, a po kliknięciu nadal otwiera się oryginalny `eiendomsskatt-promo-v3/promo.html`. Po publikacji zachowaj nowe pliki i odśwież cache.

Pierwsze trzy projekty mają intro od właściciela w `animations/assets/intros/`. W kafelkach używane są lżejsze wersje z podkatalogu `previews/`, a w powiększeniu oryginały HD. Po intro startuje główna prezentacja. Jeżeli nadal się ładuje, pozostaje widoczny ostatni kadr z logo. Przed pobraniem intro widoczny jest jego plakat. Strona główna korzysta również z nowych logotypów `assets/invoiceflow-logo.png` i `assets/fx-translator-logo.svg`.
