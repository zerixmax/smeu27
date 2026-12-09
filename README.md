# SuhaMarinaEu27 (`suhamarina.eu`)

Produkcijska web platforma obrta **Proizd – Suha Marina i servis brodova** (Ulica 41, br. 42, 20270 Vela Luka, otok Korčula), migrirana s naslijeđenog Joomla 3.10.12 CMS-a na statički generirani **Astro 7** framework.

- **Produkcijska domena:** [https://suhamarina.eu](https://suhamarina.eu)
- **Trenutna verzija:** `v1.0.22` (build `20261209.2`)
- **Izlaz builda:** 11 statičkih HTML stranica + strojni CSV endpointi (NN 101/2026) + i18n sitemap + AI/GEO `llms.txt`

---

## Tehnološki stog

- **Framework:** [Astro 7](https://astro.build/) (Static Site Generation, `ClientRouter` SPA prijelazi)
- **Stilizacija:** [Tailwind CSS v4](https://tailwindcss.com/) (`@tailwindcss/vite`) — nautička paleta **"Tikovina & Mahagonij"** (`#622B14`, `#995F2F`, `#978F66`, `#E4D6A9`, `#FAF7F0`)
- **Tipizacija:** TypeScript 5.9 (`strict`) + `@astrojs/check`
- **Fontovi:** Self-hosted varijabilni fontovi Inter & JetBrains Mono (4 WOFF2 datoteke: `latin` + `latin-ext`, `font-display: swap`)
- **Mediji i performanse:** `astro:assets` (`<Image />` WebP optimizacija), YouTube Lite fasada i Google Maps fasada (`IntersectionObserver`)
- **SEO & AI/GEO:** `@astrojs/sitemap` (`hr-HR`, `en-US`, `de-DE`), Schema.org JSON-LD (`AutoRepair`/`LocalBusiness`, `EmergencyService`, `Service`, `FAQPage`, `VideoObject`), `public/llms.txt` i `public/robots.txt` (pravila za AI crawlere)
- **Produkcijski poslužitelj:** Dvofazni `Dockerfile` (`Node >=22.12` build → `nginx:alpine` serving s `nginx.conf` cache politikama i gzip kompresijom) na Coolify VPS-u (`185.203.18.40`)

---

## Ključne funkcionalnosti

### 1. Službeni cjenik i zakonska usklađenost (NN 101/2026 & HOK)
- **Centralni izvor:** [src/data/cjenik.json](src/data/cjenik.json) sadrži 8 službenih usluga klijenta s aktualnim i referentnim (sidrenim) cijenama na dan **10. rujna 2026.** te HR/EN/DE prijevodima.
- **Strojno čitljiv CSV (UTF-8 s BOM):** Rute `/cjenik.csv` i `/cjenik-download.csv` generiraju CSV prema službenom HOK predlošku (`OBLIK_ADRESA_POSLOVNICA_BROJPOHRANE_YYYYMMDD_HHmm.csv`, npr. `USL_VELALUKA_001_0002_20261209_0830.csv`).
- **Digitalna arhiva (≥30 dana):** Skripta `scripts/snapshot-cjenik.mjs` (pokreće se automatski pri `npm run build`) sprema svaku novu verziju cjenika u `src/data/arkhiva/`. Stranica `/objava-cjenika` prikazuje aktualni cjenik i arhivu svih pohranjenih verzija, svaku dostupnu za preuzimanje na `/arkhiva/<datum>.csv`.

### 2. Višejezičnost (HR / EN / DE) i SEO klaster rute
- **Naslovnice po jeziku:** `/` (HR), `/en/` (EN), `/de/` (DE) s automatskim `hreflang` oznakama i lokaliziranim WhatsApp porukama (`src/i18n/ui.ts`).
- **5 namjenskih SEO stranica usluga:**
  - `/suhi-vez-i-kran-16t-korcula`
  - `/servis-i-dijagnostika-brodskih-motora`
  - `/ugradnja-minn-kota-garmin-force-korcula`
  - `/podvodni-radovi-i-hrb-pregledi-korcula`
  - `/pomoc-na-moru-i-tegljenje-korcula`

### 3. Verzioniranje i praćenje builda
- Verzija se sinkronizirano održava u **4 datoteke**: `package.json`, `package-lock.json`, `src/data/version.json` i `public/version.json` (dostupno javno na `/version.json`).
- U podnožju stranice (`Footer.astro`) prikazuje se oznaka `vX.Y.Z` (npr. `v1.0.22`) uz `title` atribut s brojem builda i datumom (`Build 20261209.2 • 2026-12-09`).

### 4. Konverzija i mediji
- **Primarni kontakt:** `+385 98 954 03 88` (poziv i WhatsApp), dodatni kontakti, e-mail `nikola.mul@gmail.com`, Facebook i Instagram poveznice.
- **Mobilni Sticky CTA (`QuickContactCTA.astro`):** Fiksna traka za brzi poziv i WhatsApp upit + animirani `BackToTop.astro` gumb.
- **Oprema i kapaciteti:** Kamionski kran Scania F600 AXP nosivosti 16 tona s 3 širilice za brage, suhi vez 500 m od mora, galerija od 25 fotografija s lightbox pregledom.

---

## Razvojne naredbe

Zahtjev okruženja: **Node.js `>=22.12.0`**.

```bash
# Lokalni dev poslužitelj (u pozadini prema AGENTS.md)
npx astro dev --background
npx astro dev status
npx astro dev logs
npx astro dev stop

# Provjera tipova i Astro komponenti
npm run check
npx tsc --noEmit

# Produkcijski build (automatski pokreće snapshot cjenika + astro build)
npm run build

# Lokalni pregled izgrađenog dist/ direktorija
npm run preview
```

---

## Struktura projekta

```text
SuhaMarinaEu27/
├── docs/
│   ├── DOKUMENTACIJA.md          # Glavna tehnička dokumentacija i povijest sprintova
│   └── dev-logs/                 # Kronološki dnevnici rada po datumima
├── public/
│   ├── fonts/                    # 4 variable WOFF2 fonta (Inter, JetBrains Mono) + fonts.css
│   ├── favicon.svg / favicon.ico # Vektorski i višerezolucijski favicon
│   ├── og-image.jpg              # Open Graph / Twitter Card slika (1200x630)
│   ├── llms.txt                  # AI/GEO baza znanja za pretraživače i agente
│   ├── robots.txt                # Pravila indeksiranja (uključujući AI botove) i sitemap
│   ├── version.json              # Javni JSON aktualne verzije i builda
│   └── suhamarianeu_ikone_*.webp # 5 WebP ilustracija usluga za ServiceBanners
├── scripts/
│   └── snapshot-cjenik.mjs       # Pre-build pohrana verzije cjenika u arhivu
├── src/
│   ├── assets/
│   │   ├── images/gallery/       # 25 optimiziranih fotografija infrastrukture i radova
│   │   └── logos/                # PROIZD logo i logotipi partnerskih brendova
│   ├── components/
│   │   ├── BackToTop.astro       # Animirani gumb za povratak na vrh
│   │   ├── FAQ.astro             # Česta pitanja + FAQPage JSON-LD
│   │   ├── Footer.astro          # Dvodijelni footer, kontakti, NN 101/2026 linkovi i verzija
│   │   ├── Gallery.astro         # Masonry galerija (6 nasumičnih + lightbox kroz svih 25)
│   │   ├── Hero.astro            # Hero sekcija s kranom 16 t i CTA gumbima
│   │   ├── LocationAndReviews.astro # Google Maps fasada (lazy-load) i recenzije
│   │   ├── Navbar.astro          # Navigacija, HR/EN/DE preklopnik i mobilni izbornik
│   │   ├── Partners.astro        # Traka logotipa partnerskih brendova iznad footera
│   │   ├── PriceTable.astro      # Tablica cjenika sa sidrenim cijenama (HR/EN/DE)
│   │   ├── QuickContactCTA.astro # Fiksna mobilna traka za poziv i WhatsApp
│   │   ├── SEO.astro             # Canonical, hreflang, OpenGraph i Twitter Card meta tagovi
│   │   ├── Schema.astro          # Schema.org JSON-LD (@graph) strukturirani podaci
│   │   ├── ServiceBanners.astro  # 5 harmonika kartica usluga (Tikovina & Mahagonij paleta)
│   │   └── VideoSection.astro    # YouTube Lite fasada (mxzdmVqcefc)
│   ├── data/
│   │   ├── cjenik.json           # Službeni cjenik (8 stavki, HR/EN/DE, NN 101/2026)
│   │   ├── arkhiva/              # Snapshotovi objavljenih verzija cjenika
│   │   └── version.json          # Izvor verzije za Footer.astro
│   ├── i18n/
│   │   └── ui.ts                 # Prijevodi (HR, EN, DE) i useTranslations pomoćnik
│   ├── layouts/
│   │   └── Layout.astro          # Glavni HTML kostur (ClientRouter, fontovi, SEO, Schema)
│   ├── lib/
│   │   ├── cjenik.ts             # Dijeljeni HOK CSV builder i generator naziva datoteka
│   │   └── arkhiva.ts            # Učitavanje i sortiranje arhiviranih cjenika
│   ├── pages/
│   │   ├── index.astro           # Naslovnica (HR)
│   │   ├── en/index.astro        # Naslovnica (EN)
│   │   ├── de/index.astro        # Naslovnica (DE)
│   │   ├── objava-cjenika.astro  # Službena objava cjenika + digitalna arhiva (NN 101/2026)
│   │   ├── suhi-vez-i-kran-16t-korcula.astro
│   │   ├── servis-i-dijagnostika-brodskih-motora.astro
│   │   ├── ugradnja-minn-kota-garmin-force-korcula.astro
│   │   ├── podvodni-radovi-i-hrb-pregledi-korcula.astro
│   │   ├── pomoc-na-moru-i-tegljenje-korcula.astro
│   │   ├── 404.astro / 500.astro # Prilagođene stranice grešaka
│   │   ├── cjenik.csv.ts         # Strojni CSV cjenik (/cjenik.csv)
│   │   ├── cjenik-download.csv.ts# Alias ruta (/cjenik-download.csv)
│   │   └── arkhiva/[datum].csv.ts# CSV preuzimanje pojedinih arhivskih verzija
│   └── styles/
│       └── global.css            # Tailwind v4 (@import + @theme) i stilovi
├── astro.config.mjs              # Konfiguracija Astra (site, i18n sitemap, Tailwind v4)
├── Dockerfile                    # Dvofazni produkcijski build (Node → nginx:alpine)
├── nginx.conf                    # Nginx cache politike, gzip i sigurnosna zaglavlja
├── package.json                  # Ovisnosti i npm skripte
└── tsconfig.json                 # TypeScript postavke
```

Detaljnija tehnička dokumentacija i kronologija svih sprintova dostupni su u [docs/DOKUMENTACIJA.md](docs/DOKUMENTACIJA.md).
