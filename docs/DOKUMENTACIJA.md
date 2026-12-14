# Tehnička dokumentacija projekta: Suha Marina PROIZD (suhamarina.eu)

**Verzija dokumentacije:** 1.10.0 (`v1.0.24` / build `20261214.1`)  
**Datum ažuriranja:** 14. prosinca 2026.  
**Autor:** OleaD  
**Klijent:** Obrt Proizd – Suha Marina, Vela Luka, Otok Korčula  

---

## 1. Pregled projekta

Cilj projekta je kompletna modernizacija i migracija web stranice s naslijeđenog Joomla 3.10.12 CMS-a na suvremeni statički generiran web stog (Jamstack) pogonjen **Astro** razvojnim okvirom.

Nova web stranica donosi:
- **Maksimalne performanse i brzinu učitavanja** (11 statičkih HTML ruta + CSV rute bez serverskog opterećenja).
- **Inženjersku "Daylight Marine" estetiku** optimiziranu za maksimalnu čitljivost na izravnom suncu i na moru (čiste svijetle površine `bg-white` / `bg-slate-50`, oštar tamnoplavi i antracitni tekst `text-slate-900` / `text-sky-800`, bez AI tekstualnih gradijenata, s kontrastnim marinskim podnožjem `bg-slate-900`).
- **Doslovno usklađen stručni sadržaj i SEO klaster arhitekturu** (3 namjenske SEO landing podstranice za servis motora, ribolovnu elektroniku i podvodne radove / HRB preglede).
- **Zakonito isticanje cijena (NN 101/2026)** s referentnim/sidrenim cijenama i strojnim CSV izvozom usklađenim s HOK predloškom.
- **Višejezičnost (i18n)** s podrškom za hrvatski (HR), engleski (EN) i njemački (DE) jezik.
- **Optimiziranu konverziju na mobilnim uređajima** putem trajnog (sticky) CTA panela za poziv i WhatsApp upite te diskretnog `BackToTop` gumba.
- **Strukturirane SEO podatke (Schema.org)**, kompletan Open Graph / Twitter Card i `hreflang` jezične anotacije.

---

## 2. Tehnološki stog (Tech Stack)

| Tehnologija | Uloga / Opis |
|---|---|
| **Astro** | Glavni web framework (Static Site Generation - SSG, 11 HTML stranica) |
| **TypeScript** | Statička tipizacija (`strict` način rada) |
| **Tailwind CSS v4** | Suvremeno stiliziranje u svijetloj inženjerskoj **Daylight Marine** temi (`@tailwindcss/vite`) |
| **Self-hosted fontovi** | Inter & JetBrains Mono, **4 variable WOFF2 datoteke** (`public/fonts/`, `font-display: swap`) |
| **Astro Assets** | Automatska konverzija i kompresija slika u WebP formatu |
| **Astro ClientRouter** | SPA tranzicije među stranicama bez ponovnog učitavanja |
| **Schema.org JSON-LD** | Strukturirani podaci za lokalno poslovanje (*AutoRepair/LocalBusiness*, *EmergencyService*, *Service*, *FAQPage*, *VideoObject*) |
| **Nginx (`nginx:alpine`)** | Produkcijski poslužitelj statičkog sadržaja (gzip + cache politike po tipu asseta) |

---

## 3. Struktura direktorija projekta

```text
suhamarinaeu27/
├── docs/
│   ├── dev-logs/
│   │   ├── 2026-09-19.md       # Dnevnik rada i kronologija promjena (inicijalni razvoj)
│   │   ├── 2026-10-01.md       # Optimizacija LCP/fontova/usluga, landing, nginx
│   │   ├── 2026-10-09.md       # Galerija (25 unikatnih fotografija), 404/500, OG tagovi
│   │   ├── 08-11-2026.md       # Faze 1–4 + Sprint 4 (Daylight Marine redizajn & Nikolin tekst)
│   │   ├── 10-11-2026.md       # Sprint 5 (masonry, društvene mreže, crs.hr, AI/GEO llms.txt)
│   │   ├── 13-11-2026.md       # Sprint 6–8 (ServiceBanners, responsive kartice, 5 detaljnih stranica)
│   │   ├── 14-11-2026.md       # Sprint 9 (Unifikacija palete boja u Liburnija-smeđi ton)
│   │   ├── 16-11-2026.md       # Sprint 10 ("Nautička Tikovina & Mahagonij" paleta i vizualno usklađivanje)
│   │   ├── 09-12-2026.md       # Sprint 11 (Službeni cjenik klijenta — 8 stavki, NN 101/2026, migracija domene)
│   │   └── 14-12-2026.md       # Sprint 12 (Galerija proširena na 31 fotografiju, alt opisi novih snimki)
│   └── DOKUMENTACIJA.md        # Glavni tehnički dokument projekta
├── scripts/
│   └── snapshot-cjenik.mjs     # Automatska pohrana verzija cjenika u arhivu (pre-build)
├── nginx.conf                  # Nginx konfiguracija produkcijskog kontejnera
├── Dockerfile                  # Dvofazni build: Node (build) → nginx:alpine (serving)
├── public/                     # Statičke datoteke (favicon, robots.txt, llms.txt, fontovi, og-image)
│   ├── fonts/                  # 4 variable WOFF2 (Inter, JetBrains Mono; latin + latin-ext)
│   │   ├── fonts.css           # @font-face s weight-range deskriptorima
│   │   ├── Inter-var-latin.woff2 / Inter-var-latin-ext.woff2
│   │   └── JetBrainsMono-var-latin.woff2 / JetBrainsMono-var-latin-ext.woff2
│   └── version.json            # Javni izlaz verzije (sinkroniziran s src/data/version.json)
├── src/
│   ├── assets/
│   │   ├── images/
│   │   │   └── gallery/        # Galerija visoke rezolucije (31 unikatna fotografija)
│   │   └── logos/              # Vektorski i rasterski logotipi brendova i obrta
│   ├── components/             # Modularne Astro komponente (Navbar, Hero, ServiceBanners, BackToTop...)
│   ├── data/
│   │   ├── cjenik.json         # Središnji izvor podataka o cijenama i uslugama (Ulica 41, br. 42)
│   │   ├── version.json        # Verzija/build prikazana u podnožju
│   │   └── arkhiva/            # Snapshotovi svih objavljenih verzija cjenika
│   ├── i18n/
│   │   └── ui.ts               # Rječnik prijevoda (HR, EN, DE) i useTranslations hook
│   ├── layouts/
│   │   └── Layout.astro        # Glavni HTML kostur sa SEO, meta, fontovima, Schema.org i BackToTop
│   ├── lib/                    # Dijeljeni moduli (CSV builder, arhiva)
│   └── pages/                  # 11 HTML stranica + 3 CSV endpointa:
│       ├── index.astro         # 1. Glavna stranica (HR)
│       ├── en/index.astro      # 2. Engleska verzija naslovnice (EN)
│       ├── de/index.astro      # 3. Njemačka verzija naslovnice (DE)
│       ├── objava-cjenika.astro# 4. Javna objava + digitalna arhiva cjenika (NN 101/2026)
│       ├── suhi-vez-i-kran-16t-korcula.astro                # 5. SEO klaster: Suhi vez i kran 16 t
│       ├── servis-i-dijagnostika-brodskih-motora.astro      # 6. SEO klaster: Servis i dijagnostika motora
│       ├── ugradnja-minn-kota-garmin-force-korcula.astro    # 7. SEO klaster: Brodska elektrika i elektronika
│       ├── podvodni-radovi-i-hrb-pregledi-korcula.astro     # 8. SEO klaster: Podvodni radovi i HRB pregledi
│       ├── pomoc-na-moru-i-tegljenje-korcula.astro          # 9. SEO klaster: Pomoć na moru i tegljenje
│       ├── 404.astro           # 10. Prilagođena 404 stranica
│       ├── 500.astro           # 11. Prilagođena 500 stranica
│       ├── cjenik.csv.ts       # Dinamički generator CSV datoteke prema NN 101/2026
│       ├── cjenik-download.csv.ts # Alias ruta za /cjenik-download.csv
│       └── arkhiva/[datum].csv.ts # Strojno CSV preuzimanje arhiviranih verzija
├── astro.config.mjs            # Konfiguracijska datoteka Astra (sitemap, Tailwind v4)
├── package.json                # Ovisnosti projekta i npm skripte
├── src/styles/global.css       # Tailwind v4 (@import + @theme) i Daylight Marine stilovi
└── tsconfig.json               # TypeScript pravila
```

---

## 4. Zakonska usklađenost cjenika (NN 101/2026)

U skladu s propisima o transparentnosti cijena i odlukom o isticanju dodatnih cijena u RH, implementiran je mehanizam dvojnog i strojnog prikaza cijena.

### 4.1. Centralni podaci (`src/data/cjenik.json`)
Cjenik je definiran kroz strukturirani JSON koji sadrži:
- **Podatke o subjektu:** Naziv, adresa poslovnice, oznaka oblika (`USL`), broj pohrane i vremenska oznaka objave.
- **Stavke usluga:**
  - `cijena`: Trenutna maloprodajna cijena u EUR (€).
  - `sidrenaCijena`: Referentna cijena koja je vrijedila na propisani referentni dan (10.9.2026.).
  - `posebanOblik`: Oznaka posebnog oblika prodaje (`DA`/`NE`).
  - Višejezične nazive i opise usluga.

### 4.2. Generiranje strojnog CSV izvoza (`src/lib/cjenik.ts`, `src/pages/cjenik.csv.ts`)
Zajednički modul `src/lib/cjenik.ts` centralno gradi CSV i naziv datoteke (jedinstveni izvor istine), a ruta `/cjenik.csv` (i alias `/cjenik-download.csv`) izlaže trenutni cjenik prema službenom predlošku Hrvatske obrtničke komore (HOK):
- **Naziv datoteke:**  
  `OBLIK_ADRESA_POSLOVNICA_BROJPOHRANE_YYYYMMDD_HHmm.csv`  
  *(Primjer: `USL_VELALUKA_001_0001_20261001_0755.csv`)*
- **Enkodiranje:** UTF-8 s oznakom redoslijeda bajtova (BOM: `\uFEFF`) kako bi se datoteka ispravno otvorila u Microsoft Excelu s hrvatskim dijakritičkim znakovima (č, ć, ž, š, đ).
- **Format brojeva:** Decimalni brojevi formatirani su sa zarezom (npr. `120,00`).

### 4.3. Digitalna arhiva verzija cjenika (`scripts/snapshot-cjenik.mjs`, `/arkhiva/[datum].csv`)
Sukladno članku 4. Odluke (NN 101/2026) prethodne verzije cjenika čuvaju se ≥30 dana:
- Pri svakom `npm run build`, skripta `scripts/snapshot-cjenik.mjs` uspoređuje `src/data/cjenik.json` s najnovijim snapshotom u `src/data/arkhiva/` i uvijek pohranjuje novu verziju (`YYYY-MM-DD_HHmm.json`) ako se razlikuje.
- Stranica `/objava-cjenika` prikazuje tablicu svih arhiviranih verzija s naknadom "Aktualni" na trenutnu.
- Svaka arhivirana verzija strojno je dostupna na `/arkhiva/<datum>.csv` (isti HOK format).

---

## 5. Sustav višejezičnosti (i18n)

Implementiran je lagan i proširiv sustav prevođenja u `src/i18n/ui.ts`.

- **Zadani jezik:** `hr` (Hrvatski).
- **Podržani jezici:** `hr`, `en`, `de`.
- **Korištenje u komponentama:**
  ```astro
  ---
  import { useTranslations } from '../i18n/ui';
  const t = useTranslations('hr');
  ---
  <h1>{t('hero.title_pre')}</h1>
  ```
- Ako ključ nedostaje u odabranom jeziku, funkcija automatski vraća hrvatsku varijantu kao fallback.

---

## 6. Optimizacija performansi i medija

1. **Astro Assets (`<Image />`):**  
   Sve slike u galeriji i logotipi partnera automatski se dimenzioniraju, komprimiraju i poslužuju u suvremenom `.webp` formatu pri generiranju stranice. Širine u `srcset`-u **ne smiju prelaziti nativnu rezoluciju** izvorne slike (upscale samo troši bandwidth); `Hero.astro` zato koristi `widths={[360, 450]}` uz `loading="eager"` i `fetchpriority="high"` jer je hero slika **LCP element**.
2. **Self-hosted variable fontovi:**  
   `public/fonts/fonts.css` deklariira **4 `@font-face` bloka** (Inter + JetBrains Mono × latin/latin-ext) s weight-range deskriptorima (`100 900` / `400 800`) i `font-display: swap`. Inter i JetBrains Mono su na Google Fonts-u objavljeni kao **variable fontovi** — sve težine dijele isti URL, pa su 16 zasebnih datoteka bile identičan duplikat (~885 KB → 176 KB), a uz to se variable font renderirao clamp-an na 400 pa `font-extrabold`/`font-black` **nije radio**. Oba Inter podskupa se preloadaju jer su hrvatski dijakritici (č, ć, ž, š, đ) u `latin-ext`.
3. **YouTube Lite Fasada:**  
   Umjesto učitavanja teškog YouTube iframea pri prvom prikazu (što bi usporilo učitavanje za preko 1 MB i više od 20 mrežnih zahtjeva), prikazuje se optimizirana slika naslovnice s gumbom za reprodukciju. Pravi YouTube iframe učitava se tek na korisnički klik.
4. **Google Maps Fasada** (`src/components/LocationAndReviews.astro`):  
   Embed iframe **nema `src`** u početnom HTML-u — URL je u `data-src` atributu, pa pri inicijalnom učitavanju nema **nijednog** zahtjeva prema Googleu. Mapa se učitava na klik guba ili kad se sekcija približi viewportu (`IntersectionObserver`, `rootMargin: '200px'`). Dok se ne učita, iframe je `aria-hidden="true" tabindex="-1"`, a bez JavaScripta `<noscript>` nudi izravan link na Google Maps. **Sve skripte komponenti slušaju na `astro:page-load`** radi ClientRouter prijelaza.
5. **ClientRouter:**  
   Pruža trenutni prijelaz između stranica bez potpunog osvježavanja preglednika, zadržavajući visoke SEO standarde statičkog HTML-a.
6. **Nginx cache i kompresija** (`nginx.conf`):

   | Lokacija | Cache-Control | Napomena |
   |---|---|---|
   | `/_astro/` | `public, max-age=31536000, immutable` | Astro u ime stavlja content hash → `immutable` je siguran |
   | `/fonts/` | `public, max-age=604800, must-revalidate` | Imena fontova **nisu hash-ana**; nakon uvođenja hasha → 1 godina |
   | `/` (HTML) | `public, max-age=0, must-revalidate` | Osigurava da korisnik ne vidi zastarjeli HTML |
   | `*.csv` | `public, max-age=3600` | Uz `Content-Type: text/csv; charset=utf-8` |

   `gzip` je uključen s `gzip_min_length 256` (samo tekstualni tipovi — woff2/webp/jpg su već komprimirani).

   > **Nginx zamka:** `add_header` u `location` bloku **ne nasljeđuje** `add_header` sa server razine. Svaki `location` s vlastitim `add_header` mora eksplicitno ponoviti sigurnosna zaglavlja, inače ih gubi na tim rutama. Također, uz `expires 1y` **nemojte** dodavati vlastiti `add_header Cache-Control` — dobivate dva zaglavlja.

---

## 7. Razvojne naredbe i rad s projektom

### Pokretanje lokalnog poslužitelja
Prema smjernicama projekta, poslužitelj se pokreće u pozadini:
```bash
astro dev --background
```
Upravljanje poslužiteljem:
- `astro dev status` — provjera statusa
- `astro dev logs` — pregled dnevnika izvođenja
- `astro dev stop` — zaustavljanje poslužitelja

### Provjera tipova koda
```bash
npx astro check
```

### Produkcijska izgradnja (Build)
```bash
npm run build
```
Izlazni optimizirani statički HTML, CSS, JS i WebP mediji smještaju se u direktorij `dist/`, spremni za postavljanje na produkcijski web poslužitelj.

### Provjera nginx konfiguracije (Docker)

`nginx.conf` može se validirati bez pokretanja kontejnera:
```bash
docker run --rm -v "$PWD/nginx.conf:/etc/nginx/conf.d/default.conf:ro" nginx:alpine nginx -t
```

Testiranje zaglavlja na stvarnom poslužitelju (zaustavlja nakon provjere):
```bash
docker run -d --rm --name shm-nginx-test -p 8099:80 \
  -v "$PWD/nginx.conf:/etc/nginx/conf.d/default.conf:ro" \
  -v "$PWD/dist:/usr/share/nginx/html:ro" nginx:alpine
curl -s -o /dev/null -D - -H "Accept-Encoding: gzip" http://localhost:8099/
docker stop shm-nginx-test
```

---

## 8. Verzioniranje i povijest faza (v1.0.24)

Verzija je zapisana u **četiri** datoteke koje moraju ostati sinkronizirane:
- `package.json` (`"version": "1.0.24"`)
- `package-lock.json` (generirani lockfile; `npm version` ga ažurira automatski)
- `src/data/version.json` — izvor verzije za footer (`Footer.astro`)
- `public/version.json` — javno dostupna kopija iste verzije

Format build ID-a je `YYYYMMDD.N`; footer prikazuje `vX.Y.Z` uz hover tooltip (`Build YYYYMMDD.N • YYYY-MM-DD`). Nakon svake sesije provjeriti da se ispravna verzija pojavljuje u `dist/index.html` i `dist/version.json`.

Trenutno stanje: **v1.0.24 / `20261214.1`** (Završene Faze 1–4 i Sprintovi 4–12 — **UŽIVO na `https://suhamarina.eu`**):
- **Faza 1:** Globalni podaci (`Ulica 41, br. 42`, `nikola.mul@gmail.com`), `sameAs` društvene mreže, prošireni `knowsAbout` u Schema.org te usklađeni Open Graph / Twitter Card meta podaci s apsolutnim URL-om slike (`1200×630 px`).
- **Faza 2:** Navigacija i podnožje (`Navbar.astro`, `Footer.astro`) s društvenim mrežama (Facebook, Instagram, WhatsApp), poveznicom na ribolovnu elektroniku i komponentom `BackToTop.astro` (Astro SOP, nula CLS-a).
- **Faza 3:** Proširenje i višejezično usklađenje kartica usluga (`ServicesGrid.astro` — HR, EN, DE).
- **Faza 4:** 3 specijalizirane SEO klaster landing stranice (`/ugradnja-minn-kota-garmin-force-korcula`, `/servis-i-dijagnostika-brodskih-motora`, `/podvodni-radovi-i-hrb-pregledi-korcula`) s `Service` JSON-LD shemama (ukupno **9 HTML ruta**).
- **Sprint 4 (Faza 1 & Faza 2):** Prelazak na **Daylight Marine** inženjersku paletu visoke čitljivosti na suncu (uklonjeni svi tekstualni gradijenti i tamne pozadine kartica) te **100% doslovna integracija Nikolinog teksta** iz Word dokumenta u Hero sekciju, kartice usluga i SEO podstranice.

## Sprint 5: AI-GEO optimizacija, Masonry raspored i stvarni profili (10.11.2026.)
**Verzija rješenja:** v1.0.15 (Build `20261110.1`)  
**Status:** Produkcijski spremno, testirano i verificirano.

#### Ključni postignuti rezultati:
1. **Društvene mreže & Favicon:** Povezani službeni Instagram (`suhamarinaeu`) i Facebook (`proizd`) profili u UI-ju i Schema.org sameAs zapisu. Zamijenjen favicon novim vektorskim SVG i višerezolucijskim ICO logom.
2. **Masonry raspored (ServicesGrid):** Uklonjen kruti CSS grid i prazan prostor na desktopu uvođenjem CSS columns rasporeda (`columns-1 md:columns-2 lg:columns-3`).
3. **HRB / CRS autoritativno povezivanje:** Sva spominjanja Hrvatskog registra brodova povezana sa službenom domenom `crs.hr`.
4. **AI/GEO infrastruktura:** Implementiran `public/llms.txt` kao baza znanja za AI agente, proširen `public/robots.txt` za AI botove (GPTBot, PerplexityBot, ClaudeBot) te konfiguriran sitemap s BCP-47 jezičnim oznakama (`hr-HR`, `en-US`, `de-DE`).
5. **Verifikacija:** `npm run check` (0 errors, 0 warnings, 0 hints) i `npm run build` (9 statičkih stranica, `llms.txt`, `robots.txt` i `hreflang` oznake potvrđene u `dist/`).

## Sprint 6: ServiceBanners, veći logo i pročišćena Hero sekcija (13.11.2026.)
**Verzija rješenja:** v1.0.16 (Build `20261113.1`)  
**Status:** Produkcijski spremno, testirano i verificirano.

#### Ključni postignuti rezultati:
1. **Veći logo u navigaciji:** Logo u `Navbar.astro` povećan s `h-11 sm:h-12` na `h-14 md:h-16` (zadržan header `h-20`), uz skrivanje društvenih ikona na `lg` (vidljive od `xl`) kako bi navigacija ostala bez prelijevanja.
2. **Pročišćena Hero sekcija:** Uklonjen blok sa statistikama (16 t / 3 širilice / 500 m); zadržani naslov, opis, lokacijski entiteti i CTA gumbi. Uklonjeni nekorišteni `spec.*` prijevodi.
3. **Nova komponenta `ServiceBanners.astro`:** 5 vertikalnih obojenih traka (stone / sky / stone / sky / red) s WebP ikonom u bijeloj kutijici, bijelim sadržajem u 12-stupčanom rasporedu (7/5), fotografijom 4:3 i poveznicom. Zamjenjuje `ServicesGrid.astro` na sve tri naslovnice (HR/EN/DE).
4. **Harmonika i WebP ikone:** Detaljne točke omotane su u semantički `<details>/<summary>` („Prikaži sve stavke i zahvate“) vidljiv na svim širinama, bez JavaScripta. Integrirano je 5 WebP ikonica iz `public/` (dizalica, dijagnostika, brodska elektronika, podvodni radovi, pomoć na moru), a datoteka s razmakom u nazivu je preimenovana.
5. **Dokumentacija i čišćenje:** `README.md` usklađen sa `ServiceBanners.astro` i novim Hero opisom. Provjeren i dokumentiran zaostali TS language-server dijalog nakon brisanja `ServicesGrid.astro` (nije greška builda).
6. **Verifikacija:** `npm run check` (0 errors, 0 warnings, 0 hints, 33 datoteke), `npx tsc --noEmit` (exit 0), `npx astro sync` i `npm run build` (9 statičkih stranica). U `dist/` potvrđeno 5 kartica i 5 ikonica (HTTP 200).

## Sprint 7: 5 boja, velike ilustracije i dvostupanjski ServiceBanners (13.11.2026.)
**Verzija rješenja:** v1.0.17 (Build `20261113.2`)  
**Status:** Produkcijski spremno, testirano i verificirano.

#### Ključni postignuti rezultati:
1. **Navbar:** header povećan na `h-24`, logo na `h-16 md:h-20` radi veće uočljivosti.
2. **Hero:** uklonjen plavi bedž i 3 lokacijske točke; zadržani H1, uvodni opis i CTA gumbi. Uklonjeni su i nekorišteni `hero.badge` te `loc.*` prijevodi.
3. **Dvostupanjski `ServiceBanners`:** svaka sekcija je `<details>` kartica. `<summary>` prikazuje veliku WebP ilustraciju i obojeni pojas s naslovom, kratkim uvodom, bedževima brendova i strelicom. 1. klik otvara puni opis, popis zahvata, CTA i fotografiju s terena; 2. klik na CTA vodi na podstranicu ili `tel:` broj.
4. **Paleta od 5 boja:** plava `#1d5a96`, zelena `#4caf50`, žuta `#fcd34d`, crvena `#c62828` i narančasta `#f57c00`, uz lijevi akcent `border-l-8 border-l-[boja]`.
5. **Bedževi brendova:** `SUZUKI • HONDA • TOHATSU • HIDEA` i `MINN KOTA • GARMIN • LOWRANCE`.
6. **Verifikacija:** `npm run check` (0 errors, 0 warnings, 0 hints, 33 datoteke) i `npm run build` (9 statičkih stranica). U `dist/` potvrđeno 5 `<details>` kartica i 5 ilustracija (HTTP 200), verzija **v1.0.17 / `20261113.2`**.

## Sprint 8: Finalizacija v1.0.18 — Partners, responsive kartice i 5 detaljnih stranica (13.11.2026.)
**Verzija rješenja:** v1.0.18 (Build `20261113.3`)  
**Status:** Produkcijski spremno, testirano i verificirano.

#### Ključni postignuti rezultati:
1. **Partners iznad Footera:** traka logotipa premještena je s vrha stranice (ispod Navbara) na dno `<main>`, neposredno iznad Footera, na sve tri naslovnice. Stranica sada počinje izravno s 1. kartom usluge.
2. **Desktop otvoreno / mobitel zatvoreno:** inline skripta u `ServiceBanners.astro` na `md` širinama (`>= 768px`) postavlja `open` na svih 5 kartica, a na mobitelu ih drži zatvorenima. Skripta se veže na `astro:page-load`, sluša promjenu breakpointa (`matchMedia`) i ispravlja stanje tijekom resizea.
3. **Pet zasebnih detaljnih stranica:** svih 5 CTA gumba vodi na vlastitu rutu — `/suhi-vez-i-kran-16t-korcula`, `/servis-i-dijagnostika-brodskih-motora`, `/ugradnja-minn-kota-garmin-force-korcula`, `/podvodni-radovi-i-hrb-pregledi-korcula` i `/pomoc-na-moru-i-tegljenje-korcula`. Uklonjena su sidra `#kontakt` i `tel:` iz kartica.
4. **Nove stranice:** dodane su detaljne stranice za suhi vez/kran 16 t i pomoć na moru/tegljenje, s `Service` JSON-LD, WhatsApp i telefonskim CTA-ovima, međusobnim poveznicama te unosima u Footer i `llms.txt`.
5. **Verifikacija:** `npm run check` (0 errors, 0 warnings, 0 hints, 35 datoteka), `npx tsc --noEmit` (exit 0) i `npm run build` (11 statičkih stranica). U `dist/` potvrđeno 5 `<details>` kartica s 5 različitih CTA ruta, 5 ilustracija (HTTP 200), ispravan redoslijed `#usluge → #faq → Partners → Footer`, nove stranice u sitemapu te verzija **v1.0.18 / `20261113.3`**. Headless Chromium: 1280 px → svih 5 otvoreno, 390 px → sve zatvoreno; klik na 1. i 5. karticu vodi na ispravne nove stranice.

## Sprint 9: Unifikacija palete boja u Liburnija-smeđi ton (14.11.2026.)
**Verzija rješenja:** v1.0.19 (Build `20261113.4`)  
**Status:** Produkcijski spremno, testirano i verificirano.

#### Ključni postignuti rezultati:
1. **Unificirana paleta (`ServiceBanners.astro`):** Prema Nikolinoj povratnoj informaciji s WhatsAppa, uklonjeno je šarenilo od 5 različitih boja. Svih 5 naslovnih traka i lijevi akcenti sada koriste jedinstvenu, toplu brončano-smeđu boju (`#8C7355`) uz bijeli tekst i `amber-100/90` opise, čime je postignut čist i ozbiljan "Clean Marine" izgled po uzoru na *Nautički centar Liburnija*.
2. **Bedževi i čitljivost:** Bedževi brendova unutar servisnih traka prilagođeni su s poluprozirnom bijelom pozadinom (`bg-white/25`) za optimalan kontrast na smeđoj podlozi.
3. **Verifikacija i build:** Provjereni tipovi (`npx tsc --noEmit`, `npm run check` s 0 grešaka) i uspješno izrađen produkcijski build (**v1.0.19 / `20261113.4`**).

## Sprint 10: "Nautička Tikovina & Mahagonij" paleta i vizualno usklađivanje (16.11.2026.)
**Verzija rješenja:** v1.0.20 (Build `20261116.1`)  
**Status:** Produkcijski spremno, testirano i verificirano.

#### Ključni postignuti rezultati:
1. **Nova "Nautička Tikovina & Mahagonij" paleta (`ServiceBanners.astro`):** Hladna siva pozadina sekcije `#usluge` zamijenjena je toplom pješčanom nijansom (`#FAF7F0`). Svih 5 kartica koristi bogatu boju tople tikovine (`#995F2F`) za naslovne trake, duboki mahagonij (`#622B14`) za bočne akcente (`border-l-8`) i primarne CTA gumbe, toplu bijelo-bež nijansu (`#FAF7F0`) za kratke uvode te boju tikovine (`#995F2F`) za kvačice u popisima zahvata.
2. **Pješčani bedževi brendova:** U 2. i 3. sekciji (Suzuki, Honda, Tohatsu, Hidea / Minn Kota, Garmin, Lowrance) prozirni bedževi zamijenjeni su kontrastnim pločicama u boji toplog pijeska (`bg-[#E4D6A9]`) s tamnim mahagonij tekstom (`text-[#622B14] font-black`).
3. **Zamjena slike u 5. sekciji (`pomoc-na-moru`):** Uklonjena je okrugla 360° "mali planet" slika plaže (`planet-nova-2018.jpg`) i postavljena standardna fotografija iz galerije (`suha-marina-eu-servis-motora_03.jpg`).
4. **Usklađenje Headera (`Navbar.astro`), Hero sekcije (`Hero.astro`), dvodijelnog Footera (`Footer.astro`), `BackToTop.astro` i `QuickContactCTA.astro`:**
   - **Header (`Navbar.astro`):** Topla pješčana podloga (`bg-[#E4D6A9]/95`) s gornjim mahagonij obrubom (`border-t-4 border-t-[#622B14]`) i donjom linijom tikovine (`border-b-[#995F2F]/40`). Logo je u svijetloj kapsuli (`bg-[#FAF7F0]/90`), navigacijski linkovi u dubokom mahagoniju (`text-[#622B14] hover:text-[#995F2F]`), *Ribolovna elektronika* istaknuta bedžem u boji tikovine (`bg-[#995F2F] text-[#FAF7F0]`), a prebacivač jezika (`HR / EN / DE`), telefonski CTA i mobilni izbornik u potpunosti su usklađeni u mahagonij/tikovina/pijesak tonove.
   - **Hero (`Hero.astro`):** Topli prijelaz pozadine (`bg-gradient-to-b from-[#E4D6A9]/45 via-[#FAF7F0] to-[#FAF7F0]`), H1 naslov spaja obje tamnije nijanse palete (`text-[#622B14]` + `text-[#995F2F]`), gumb za telefonski poziv je u dubokom mahagoniju (`bg-[#622B14] hover:bg-[#995F2F] text-white`), a okvir fotografije krana i donja info-traka (`16 t Scania F600 AXP • 3 širilice`) stilizirani su u mahagonij (`bg-[#622B14]`) s pješčanim bedžem (`bg-[#E4D6A9] text-[#622B14]`).
   - **Footer (`Footer.astro`), `BackToTop.astro` i `QuickContactCTA.astro`:** Podnožje je podijeljeno u dva dijela s dvije tamnije nijanse palete (gornji dio s 4 stupca u toploj tikovini `bg-[#995F2F]`, donja traka u dubokom mahagoniju `bg-[#622B14]`). `BackToTop` gumb je podignut (`bottom-24 md:bottom-20`), usklađen u mahagonij/tikovinu i obogaćen CSS `@keyframes back-to-top-float` animacijom strelice, dok je mobilni fiksni gumb *"Nazovi"* u `QuickContactCTA.astro` također prebačen u mahagonij (`bg-[#622B14]`).
5. **Verifikacija i build:** `npm run check` (0 errors, 0 warnings, 0 hints), `npx tsc --noEmit` (exit 0) i `npm run build` (11 statičkih stranica, verzija **v1.0.20 / `20261116.1`**).

## Sprint 11: Službeni cjenik klijenta (8 stavki, NN 101/2026), ažuriranje `README.md` i produkcijsko puštanje `suhamarina.eu` (09.12.2026.)
**Verzija rješenja:** v1.0.23 (Build `20261209.3`)  
**Status:** UŽIVO u produkciji (`https://suhamarina.eu` — HR VPS `185.203.18.40` + Coolify `knsbwzwda0uodcg2bqx3wgsb` + Cloudflare + HTTPS SSL).

#### Ključni postignuti rezultati:
1. **Službeni cjenik klijenta (`src/data/cjenik.json`):** Zamijenjeno dosadašnjih 7 probnih stavki s 8 službenih stavki zaprimljenih od klijenta Nikole Žuvele (50,00 €, 60,00 €, 25,00 €, 50,00 €, 70,00 €, 300,00 €, 100,00 €, 35,00 €), s usklađenim hrvatskim, engleskim (`nazivEn`) i njemačkim (`nazivDe`) nazivima, aktualnim i sidrenim cijenama (10.9.2026.) te `brojPohrane: "0002"` i `datumObjave: "2026-12-09T08:30:00"`.
2. **Digitalna arhiva i HOK CSV (NN 101/2026):** Skriptom `scripts/snapshot-cjenik.mjs` pohranjen je novi arhivski snapshot `src/data/arkhiva/2026-12-09_0830.json` uz zadržavanje prethodne verzije `2026-10-01_0755.json` (≥30 dana). Verificirani su strojni CSV izlazi `/cjenik.csv`, `/cjenik-download.csv` i `/arkhiva/2026-12-09_0830.csv` (UTF-8 s BOM, naziv datoteke `USL_VELALUKA_001_0002_20261209_0830.csv`).
3. **Produkcijska migracija domene i završni SEO/GEO audit (`v1.0.23`):**
   - Domene `suhamarina.eu` i `www.suhamarina.eu` migrirane sa starog Totohost hostinga (Njemačka) na HR VPS (`185.203.18.40`) uz aktivnu Cloudflare zaštitu i HTTPS SSL certifikat; na Coolify kontejneru (`knsbwzwda0uodcg2bqx3wgsb`) odvojena je testna domena `fromcroatiawithlove.com`.
   - Globalnom pretragom potvrđeno je **0 referenci** na `fromcroatiawithlove` i `sslip.io` u `src/`, `public/`, `astro.config.mjs` i `README.md`.
   - Verificirani svi kanonski URL-ovi, `dist/sitemap-0.xml`, `dist/robots.txt` (`Sitemap: https://suhamarina.eu/sitemap-index.xml`) i `dist/llms.txt` — svi pokazuju isključivo na `https://suhamarina.eu`.
4. **Verzioniranje i dokumentacija:** Verzija podignuta na **v1.0.23 / `20261209.3`** u `package.json`, `package-lock.json`, `src/data/version.json` i `public/version.json`, potpuno ažuriran `README.md` te zaključen dev log `docs/dev-logs/09-12-2026.md`.
5. **Verifikacija i build:** `npm run check` (0 errors, 0 warnings, 0 hints), `npx tsc --noEmit` (exit 0) i `npm run build` (11 statičkih stranica + 4 CSV rute, verzija **v1.0.23 / `20261209.3`**).




## Sprint 12: Proširenje galerije na 31 fotografiju i revizija alt opisa (14.12.2026.)
**Verzija rješenja:** v1.0.24 (Build `20261214.1`)  
**Status:** Produkcijski spremno, testirano i verificirano.

#### Ključni postignuti rezultati:
1. **Šest novih fotografija u galeriji (`src/components/Gallery.astro`):** Dodane su snimke `suha-marina-eu-velaluka01–06_olead_smeu27.webp` (1280×853). Četiri zračne snimke dvorišta (01, 03, 04, 05) grupirane su u novu seriju `dvoriste`, a dvije snimke ulaza s ceste (02, 06) u novu seriju `ulaz`.
2. **Ručno pregledani alt opisi:** Za razliku od ranijih alt opisa generiranih iz imena datoteka, nove su fotografije pregledane i opisane sadržajno, s prijevodima na HR/EN/DE (npr. „Zračna snimka dvorišta suhe marine Proizd s brodovima pod ceradom“).
3. **Galerija 25 → 31:** Mreža i dalje prikazuje 6 nasumičnih fotografija po sesiji (rotacija u `sessionStorage`), a lightbox lista svih 31 (brojač „1 / 31“, `wrap` 31 → 1). Ažurirani su komentari i brojke u `README.md` i `docs/DOKUMENTACIJA.md`.
4. **Verzioniranje i dokumentacija:** Verzija podignuta na **v1.0.24 / `20261214.1`** u `package.json`, `package-lock.json`, `src/data/version.json` i `public/version.json` te zaključen dev log `docs/dev-logs/14-12-2026.md`.
5. **Verifikacija i build:** `npm run check` (0 errors, 0 warnings, 0 hints), `npx tsc --noEmit` (exit 0) i `npm run build` (11 statičkih stranica + 4 CSV rute, verzija **v1.0.24 / `20261214.1`**).
