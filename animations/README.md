# Prezentacje projektów

Galeria `animations/index.html` pokazuje sześć prezentacji w kolejności strony głównej:
InvoiceFlowAI, FlexiT, fx Translator, Eiendomsskatt, ControlIQ i Utgiftsanalyse.

E-Skatt Assistent i FAKASS są na razie ukryte na stronie oraz w galerii. Ich pliki źródłowe pozostają dostępne do dalszych prac.

Filmiki MP4 uruchamiają się automatycznie i są wyciszone. InvoiceFlowAI, FlexiT i fx Translator najpierw odtwarzają dostarczone intro, a potem zapętlają prezentację. Końcowy kadr intro pozostaje widoczny, dopóki prezentacja nie będzie gotowa. Podglądy poza ekranem są zatrzymywane. Systemowa preferencja ograniczenia ruchu oraz przycisk pauzy nadal działają. W powiększeniu dostępne są kontrolki filmu.

| Projekt | Podgląd | Materiał |
| --- | --- | --- |
| InvoiceFlowAI | `invoiceflowai.html` | `assets/invoiceflow.mp4` |
| FlexiT | `flexit.html` | Kafelek: `assets/previews/flexit-preview.mp4`; powiększenie: `assets/flexit-demo-18s-square.mp4` |
| fx Translator | `fx-translator.html` | `assets/fx-translator.mp4` |
| Eiendomsskatt | `../eiendomsskatt-promo-v3/promo.html` | Oryginalna prezentacja HTML v3 z filmem `assets/app-v3.mp4` |
| ControlIQ | `controliq.html` | `assets/controllq.mp4` |
| Utgiftsanalyse | `utgiftsanalyse.html` | Animacja SVG |
| E-Skatt Assistent | `e-skatt-assistent.html` | Animacja SVG |
| FAKASS | `fakass.html` | Animacja SVG |

`shared/player.js` obsługuje pauzę, widoczność oraz start filmu po inicjalizacji ramki. `shared/video.css` zachowuje cały kadr filmu bez przycinania. Parametr `?embed=1` ukrywa kontrolki w kafelku. Każdy MP4 ma plakat widoczny przed rozpoczęciem odtwarzania. Kafelki korzystają z wersji do podglądu w `assets/previews/` (około 768 px szerokości, bez ścieżki audio, z metadanymi na początku pliku). Oryginalne filmy otwierają się w powiększeniu. W przypadku Eiendomsskatt kafelek `eiendomsskatt-preview.html` odtwarza wyrenderowany film promo v3, a powiększenie otwiera oryginalne `../eiendomsskatt-promo-v3/promo.html`.

Oryginalne intro HD są w `assets/intros/`: `invoiceflow.mp4`, `flexit.mp4` i `fx-translator.mp4`. Kafelki odtwarzają ich lekkie odpowiedniki w `assets/intros/previews/` (768 × 432, 30 kl./s). Plakaty z końcowych kadrów intro widać jeszcze przed pobraniem filmu. Prezentacja ładuje się podczas intro, ale odtwarzany jest tylko jeden film naraz. Intro nie powtarza się przy każdym zapętleniu prezentacji.

Paczka `downloads/animacje-projektow.zip` zawiera teraz **dwa katalogi**: `animations/` i `eiendomsskatt-promo-v3/`. Zachowaj je obok siebie i otwórz `animations/index.html`. Skopiowanie samego `animations/` nie obejmuje nowej prezentacji podatkowej.

Po zmianach odśwież paczkę: `python scripts/build_animations.py`. Pełny hosting: `python scripts/build_hosting.py SCIEZKA_POZA_REPO.zip`.

Film InvoiceFlowAI jest prezentacją promocyjną procesu, a nie nagraniem interfejsu programu. Podgląd ControlIQ jest nagraniem demonstracji. Pełne dema analizy wydatków, symulacji podatkowej i panelu FlexiT pozostają dostępne przez osobne przyciski na stronie.

## Odtwarzanie i wydajność

Odtwarzane są podglądy widoczne przynajmniej w 25%. Otwarcie większej prezentacji zatrzymuje podglądy w tle. Sieć cząstek w nagłówku działa maksymalnie z 30 klatkami/s i zatrzymuje się po przewinięciu nagłówka, ukryciu karty lub włączeniu ograniczenia ruchu. Lekkie podglądy zachowują oryginalną liczbę klatek (24 lub 30 kl./s); pliki źródłowe pozostają w dotychczasowych ścieżkach.
