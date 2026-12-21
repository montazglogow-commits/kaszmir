# Kaszmir Meble — Kompletny Pakiet Wdrożeniowy v7 (20.12.2026)

Wszystkie 7 plików HTML zostało ulepszonych na bazie audytu plików z Dysku Google, Trackera Wdrożenia (20.12.2026) i zasad `kaszmir-meble.pl` (Webador + Android).

## Kolejność wklejania w CMS Webador

| Nr | Plik | Gdzie wkleić w Webadorze | Najważniejsze poprawki względem v6.2 / v5.2 |
|---|---|---|---|
| 1 | `01_ETAP1_HEAD_i_COOKIES_v23.html` | **Ustawienia → Zaawansowane → Kod HTML**: Część 1A → `<head>`, Część 1B → `<body> – początek`, Część 1C → `<body> – koniec` | Usunięty duplikat `FAQPage` z globalnego `<head>`, godziny `Pn–Pt 09:00–17:00` spójne z GBP, baner cookies UTF-8 z opcjami `Dostosuj` (GA4/Ads), `safe-area-inset-bottom`, `16px` na inputach, `:focus-visible`. |
| 2 | `02_ETAP2_STRONA_GLOWNA_v17.html` | **Strona główna (`/`)** — 1 blok *Kod HTML* | Wbudowany lokalny `FAQPage` JSON-LD (4 pytania = 1:1 z widocznym FAQ), `navigator.clipboard.writeText`, focus restore w Lightboxie, cele dotykowe ≥ 44 px, ujednolicone `GTV Axis Pro Super-Slim`, 9 realnych zdjęć CDN `primary.jwwb.nl` z fallbackiem SVG. |
| 3 | `03_ETAP3_KUCHNIE_3D_v63.html` | **`/kuchnie-na-wymiar`** — 1 blok *Kod HTML* | Poprawiony błąd kolizji wyspy w układzie U (`(wA - wIs)/2`), dodany `window.KM_BRIDGE v3.3`, pełny katalog 19 płyt + 6 blatów, menu mobilne hamburger, import `#proj=...`, ostrzeżenia DRC dla szuflad >100 cm / zmywarki / cargo, `disposeTextures()` + `webglcontextrestored`. |
| 4 | `04_ETAP4_SZAFY_3D_v63.html` | **`/szafy-na-wymiar`** — 1 blok *Kod HTML* | Naprawiony błąd zerowych wartości (`0` szuflad / `0` drążków nie przeskakuje już na `4`/`2`), 19 dekorów, 5. preset `Salon TV 65"`, `window.KM_BRIDGE v3.3`, lekkie `resizeRendererOnly()` na scroll Android, menu mobilne, import `#proj=...`, osobny przycisk `Kopiuj link #proj`. |
| 5 | `05_ETAP5_ROZRYS_PRO_v53.html` | **`/rozrys-pro`** — 1 blok *Kod HTML* (włącz: **Hasło + Ukryj w menu + noindex**) | **Krytyczna poprawka**: usunięty zbędny `}` przed `if (gt(runTop, 0))` — wcześniej w układach L/U znikały blaty dla ścian A/B i wywalało `Illegal return statement`. Poprawiony fałszywy alarm `gt(lw, guideLen)`, dodane formatki 16 mm dla `tv65`, ochrona `parseIntSafe` przed `0`, pełny split HDF 3 mm (szer. i wys.), CSV bezpieczny przed wstrzykiwaniem formuł Excela, obsługa `szafa_tv65` i `accent`, `ESC` w Lupie. |
| 6 | `06_ETAP6_GALERIA_REALIZACJI_v63.html` | **`/galeria-realizacji`** — 1 blok *Kod HTML* | Fallback SVG `onerror` dla wszystkich zdjęć, płynna blokada osi poziomej suwaka porównania na Androidzie, `fetchpriority="high"` na 1. kadrze, focus restore w Lightboxie, cele dotykowe ≥ 44 px, opis `Swiss Krono U164 PE`. |
| 7 | `07_ETAP7_KONTAKT_FAQ_v20.html` | **`/kontakt-i-pytania`** — 1 blok *Kod HTML* (usuń stary górny duplikat) | Lokalny `FAQPage` JSON-LD (8 pytań = 1:1 z widoczną treścią), menu mobilne hamburger, dynamiczna informacja o strefie >50 km, przycisk `Kopiuj treść`, sekcja RODO z resetem zgód cookies, token `KM1|` w wiadomości. |
| 8 | `08_KM_QA_AUDIT_v13.html` | Opcjonalnie do konsoli DevTools po publikacji (`KM_QA_AUDIT.run()`) | Weryfikuje `h1Count`, `hasMojibake`, `overflowX`, `jsonLd`, `bannedHits`, `smallTargetsUnder36px`, `missingAltImages`, `bridgeReady`. |

## Ręczne kroki poza kodem HTML (stan Trackera z 20.12.2026)

1. **Webador — Przekierowanie 301:** ustaw `/polityka-prywatnosci` → `/kontakt-i-pytania/polityka-prywatnosci`.
2. **Webador — `/rozrys-pro`:** sprawdź potrójną blokadę (**Hasło + Ukryj w menu + Ukryj przed wyszukiwarkami / noindex**). Nie blokuj w `robots.txt`.
3. **Google Search Console:** zgłoś tymczasowe usunięcie `/rozrys-pro` (z `www` i bez `www`), prześlij ponownie `sitemap.xml` i poproś o reindeksację 5 publicznych podstron.
4. **Wizytówka Google (GBP):**
   - Podmień główny opis profilu (usuń pozostałą frazę `140°C`).
   - Odpowiedz na ostatnią opinię bez odpowiedzi: **Patrycja (12.10.2026, 5★)**.
   - Dopisz do obszaru usług: **Ścinawa, Chocianów, Wrocław**.
   - Ustaw godziny świąteczne (24.12, 25.12, 31.12.2026) i sprawdź konto Google Ads `440-745-9374`.
5. **CEIDG / Oferteo / GoWork / DNS:** zweryfikuj spójność adresu (`ul. Rzeźnicza 8, 59-300 Lubin` vs `ul. Parkowa 23, 67-410 Sława`), ustaw SPF/DKIM/DMARC dla `info@kaszmir-meble.pl` w Nazwa.pl oraz śledzenie kliknięć `tel:` i `wa.me` w GA4/GTM.
