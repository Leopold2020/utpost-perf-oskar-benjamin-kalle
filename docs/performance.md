| Sida | LCP | CLS | JavaScript | Bilder | Totalt |
|---|---|---|---|---|---|
| Startsidan | 8,9 s | 0,13 | 1256 kB | 5259 kB | 6545 kB |
| En guide | 14,1 s | 0 | 1244 kB | 1099 kB | 2349 kB |
| En tur | 10,1 s | 0 | 1419 kB | 0 kB | 1430 kB |
# Prestanda

*Skrivs i M10. Siffrorna kommer ur `npm run perf`: Lighthouse mot den körande appen, som en mobil på långsamt 4G. En mätning per rad, avrundad. Ni ska kunna säga vad ni ändrade, vilken siffra det flyttade och hur mycket – inte mäta samma sak fem gånger.*

## Före

*Klistra in tabellen från `npm run perf -- --fore`, körd innan ni ändrade något. Filen `perf-fore.json` committas.*

| Sida | LCP | CLS | JavaScript | Bilder | Totalt |
|---|---|---|---|---|---|
| Startsidan | 8,9 s | 0,13 | 1256 kB | 5259 kB | 6545 kB |
| En guide | 14,1 s | 0 | 1244 kB | 1099 kB | 2349 kB |
| En tur | 10,1 s | 0 | 1419 kB | 0 kB | 1430 kB |

**Vad som är LCP-elementet på startsidan:** Hero-bilden `<img class="hero-img" src="/bilder/start.webp">` i `.hero` (sektionen överst på startsidan).

## Optimeringarna

*Minst tre. En rad per ändring, mätt direkt efter den. "Siffran" är den ni ville flytta, inte alla.*

| # | Vad vi ändrade | Siffran vi ville flytta | Före | Efter | PR |
|---|---|---|---|---|---|
| 1 | Aktiverade `gzip`-komprimering i `client/nginx.conf.template` | JavaScript över nätet (alla sidor) | 1256 / 1244 / 1419 kB | 80 / 80 / 121 kB (437 poäng) | [#1](https://github.com/Leopold2020/utpost-perf-oskar-benjamin-kalle/pull/1) |
| 2 | Tog bort `lodash` och ersatte `capitalize`/`orderBy` med vanlig JS | JavaScript på Startsidan och En guide | 80 / 80 kB | 55 / 54 kB (442 poäng) | [#1](https://github.com/Leopold2020/utpost-perf-oskar-benjamin-kalle/pull/1) |
| 3 | Ersatte `chart.js/auto` med lättvikts-SVG i `ElevationChart.vue` | JavaScript på En tur | 121 kB | 52 kB (452 poäng) | [#1](https://github.com/Leopold2020/utpost-perf-oskar-benjamin-kalle/pull/1) |
| 4 | Skalade ner och konverterade `hero-1..6` till WebP (`-sm.webp` för kort, `.webp` för detaljvy) + `loading="lazy"` och `width`/`height` | Bilder, totalvikt och CLS | 5261 / 1099 kB bilder; CLS 0,17 på En guide | 19 / 5 kB bilder; CLS 0 (579 poäng) | [#1](https://github.com/Leopold2020/utpost-perf-oskar-benjamin-kalle/pull/1) |
| 5 | Tog bort oanvända GraphQL-fält (`bodyHtml`, `heroImage`) ur `guides` i `HomeDocument` | Totalvikt på Startsidan (`/graphql`-svaret) | 108 kB | 91 kB (580 poäng) | [#1](https://github.com/Leopold2020/utpost-perf-oskar-benjamin-kalle/pull/1) |

## Efter

*Tabellen från den sista `npm run perf`, med procenten mot före-värdet.*

| Sida | LCP | CLS | JavaScript | Bilder | Totalt |
|---|---|---|---|---|---|
| Startsidan | 2 s (−78 %) | 0 | 55 kB (−96 %) | 19 kB (−100 %) | 91 kB (−99 %) |
| En guide | 2 s (−86 %) | 0 | 54 kB (−96 %) | 5 kB (−100 %) | 70 kB (−97 %) |
| En tur | 2 s (−80 %) | 0 | 52 kB (−96 %) | 0 kB | 63 kB (−96 %) |

`Förbättring mot perf-fore.json: 580 poäng (procenten på JavaScript och totalvikt, summerade över sidorna).`

## Budgeten

Gränserna i `lighthouserc.json` under `assert`:

- **`total-byte-weight <= 300 000` (300 kB) – `error`**: Total mängd data som skickas över nätet för sidan (HTML, JS, CSS, bilder, API-svar). Stoppar merge om sidan blir för tung.
- **`resource-summary:script:size <= 150 000` (150 kB) – `error`**: Total överföringsstorlek för JavaScript. Stoppar merge så att tunga bibliotek inte smyger in obemärkt.
- **`cumulative-layout-shift <= 0.1` – `error`**: Mäter hur mycket innehåll hoppar runt medan sidan laddar (t.ex. bilder utan reserverad höjd). Stoppar merge vid märkbara layout-hopp.
- **`largest-contentful-paint <= 2500` (2,5 s) – `warn`**: Tid tills sidans största synliga element ritas ut. Är `warn` och inte `error` eftersom tider varierar beroende på vilken runner/last GitHub Actions råkar få, medan byte-vikterna över nätet är deterministiska mellan körningar.

**Röd pipelinekörning där budgeten sa nej:**  
[Prestanda (röd på steget Budgeten) – PR #1](https://github.com/Leopold2020/utpost-perf-oskar-benjamin-kalle/actions/runs/50183816071/job/154763311307?pr=1)

## Det vi lät vara

- **Manuell chunk-uppdelning (`manualChunks`) för `vue`/`vue-router`/`pinia` och `@urql/vue` i `client/vite.config.js`:** Vi testade att splitta ut ramverk och GraphQL-klient i egna vendor-chunks, men mätningen visade att det gjorde sidorna **sämre** (+2 kB JS och +2 kB totalvikt på varje sida, poängen sjönk från 580 till 577 poäng och LCP på En tur steg från 2,0 s till 2,4 s). Fler små filer ger extra HTTP-overhead och sämre gzip-komprimering eftersom varje fil får en egen komprimeringsordlista. Vi tog bort ändringen (`git checkout -- client/vite.config.js`).
- **Grundbundlen med Vue, Vue Router, Pinia och `@urql/vue` (~49 kB gzip):** Även om tursidan inte använder GraphQL direkt valde vi att låta `@urql/vue` ligga kvar i appens start-chunk. Alla tre sidor ligger redan på 52–55 kB JS (långt under budgetgränsen på 150 kB) och 63–91 kB totalvikt (långt under 300 kB), så att bygga om initieringen av urql skulle tillföra komplexitet utan praktisk nytta.
