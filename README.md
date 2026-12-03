# Indikatorutvikling for våtmark-2026

- **Norsk tittel**: Indikatorutvikling for våtmark-2026
- **Prosjekteier**: Miljødirektoratet
- **Oppdragstaker**: Sállir Natur AS
- **Leveringsdato**: 30.11.2026
- **Nedlastingslenke:** Ikke relevant. Leveransen er dette repoet, med indikatorverdier, kart og metadata i `outputs/deliverables/` for hver indikator. Rapporten er sendt til Miljødirektoratet på e-post.

Åpne og reproduserbare beregninger av indikatorer for økologisk tilstand i
våtmark, levert i dataformatet til ecosystemCondition-plattformen.

- **English**: Open, reproducible reconstructions of indicators of
  ecological condition for Norwegian wetlands, with delivery files in the
  ecosystemCondition platform format.
- **Norwegian**: Åpne, reproduserbare rekonstruksjoner av indikatorer
  for økologisk tilstand i norsk våtmark, med leveransefiler i formatet til
  ecosystemCondition-plattformen.

## 1. Bidragsytere / Kontakt

| Navn | Organisasjon | Epost | Bidrag |
|---|---|---|---|
| Bendik Sivertsen (BS) | Sállir Natur AS | bendik@sallirnatur.no | Rapportskriving |
| Jesus Adrian Chimal-Ballesteros (JACB) | Sállir Natur AS | adrian@sallirnatur.no | Rapportskriving, kodeutvikling og vurdering |
| Lasse Keetz (LK) | Field Geospatial AS | lasse.keetz@fieldgeo.no | Kodeutvikling og vurdering |

- **Eventuelle eksterne samarbeidspartnere:** Field Geospatial AS (Lasse Keetz). Metodene bygger på
  publisert arbeid fra Norsk institutt for naturforskning (NINA), men NINA
  har ikke deltatt i prosjektet.

## 2. Formål / Bakgrunn

Repoet er levert under avtale 26087344 med Miljødirektoratet,
*Indikatorutvikling for våtmark i 2026*. Målet er indikatorer for økologisk
tilstand i våtmark som kan beregnes på nytt fra åpne data, uten tilgang til
interne filområder, og som leveres direkte i plattformens dataformat.

Indikatorene rekonstruerer metodikken i NINAs
[ecosystemCondition](https://github.com/NINAnor/ecosystemCondition) og
[ecRxiv](https://github.com/NINAnor/ecRxiv) (publiseringsplattform for
tilstandsindikatorer, doi:[10.5281/zenodo.21802603](https://doi.org/10.5281/zenodo.21802603)).
De følger fagsystemet for økologisk tilstand (Nybø & Evju, 2017): en
målt variabel skaleres mot en referanseverdi (god tilstand) og en
grenseverdi til en indikatorverdi mellom 0 og 1, der 0,6 er grensen for
god tilstand. Repoet er en uavhengig rekonstruksjon og **ikke et offisielt
NINA-produkt**. Der originalen ikke kunne gjenskapes nøyaktig, er avviket
dokumentert i indikatorens README.

| Indikator | Måler | NINAs original | Status |
|---|---|---|---|
| [`VAAT-FUNC-01`](VAAT-FUNC-01/) | Funksjonell plantesammensetning: artsvektede indikatorverdier for lys, fuktighet, pH og nitrogen i ANO-flater, mot referansefordelinger. Leveres som fire indikatorer (`VAAT-FULI-01`, `VAAT-FUMO-01`, `VAAT-FUPH-01`, `VAAT-FUNI-01`). | [NO_FUNC_001–004](https://github.com/NINAnor/ecRxiv/tree/main/indicators/NO_FUNC_001-004) (ecRxiv) | Ferdig |
| [`VAAT-CONN-01`](VAAT-CONN-01/) | Strukturell konnektivitet: avstand fra hver myr til nærmeste infrastruktur, sett mot avstand til nærmeste nabomyr. | [NO_CONN_003](https://github.com/NINAnor/ecRxiv/tree/main/indicators/NO_CONN_003) (ecRxiv; tidligere NO_CONN_001) | Ferdig |
| [`VAAT-GJEN-01`](VAAT-GJEN-01/) | Gjengroing: vegetasjonshøyde fra laserdata (LiDAR) mot referansenivåer for god tilstand og for skog. | [NO_GJEN_001](https://github.com/NINAnor/ecRxiv/tree/main/indicators/NO_GJEN_001) (ecRxiv) | Ferdig |
| [`VAAT-GJEN-02`](VAAT-GJEN-02/) | Gjengroing fra flyfoto: vegetasjonshøyde predikert med en dyplæringsmodell (CHMv2, kalibrert mot laserdata), mot de samme referansenivåene som `VAAT-GJEN-01`. | [NO_GJEN_002, versjon 000.001](https://github.com/NINAnor/ecRxiv/blob/main/indicators/NO_GJEN_002/R/NO_GJEN_002_version_000_001.html) (ecRxiv) | Ferdig |
| [`VAAT-NDVI-01`](VAAT-NDVI-01/) | Primærproduksjon: trend i NDVI (MODIS) per myrpolygon, skalert mot ingen trend. | [NDVI – våtmark](https://ninanor.github.io/ecosystemCondition/NDVI-indicator-wetland.html) (ecosystemCondition, ikke på ecRxiv) | **Foreløpig** – kun MODIS, uten usikkerhetsestimat |

ID-ene som begynner med `VAAT-` er våre. ID-ene som begynner med `NO_` tilhører NINAs
originaler på [ecRxiv](https://github.com/NINAnor/ecRxiv), slik at det er lett å
sammenligne med det NINA har gjort. NINA har senere publisert en ny versjon av
NO_GJEN_002 for åpent lavland, med en annen metode; `VAAT-GJEN-02` bygger på
versjon 000.001.

`VAAT-GJEN-01` og `VAAT-GJEN-02` måler det samme mot de samme
referansenivåene og skiller seg bare i hvordan vegetasjonshøyden måles.
Flyfoto fornyes oftere enn nasjonale laserdata, slik at `VAAT-GJEN-02` kan
oppdateres hyppigere.

**Referanser**

- Nybø, S., & Evju, M. (Red.). (2017). *Fagsystem for fastsetting av god
  økologisk tilstand: Forslag fra et ekspertråd*. Ekspertrådet for
  økologisk tilstand.
- Metodereferanser for hver indikator står i indikatorens README.

## 3. Forutsetninger / Dependencies

- **Hardware** (maskinen analysene er kjørt og testet på):
  - **OS:** Windows 11 Pro, build 10.0.26200
  - **Memory (RAM):** 27,6 GB tilgjengelig
  - **CPU:** AMD Ryzen AI 7 PRO 350, 8 kjerner / 16 tråder
  - **GPU:** AMD Radeon 860M (integrert). Brukes ikke. Unntak: høydekartet for
    `VAAT-GJEN-02` er beregnet i Docker på en Linux-maskin med NVIDIA RTX 5090
    (32 GB); se `docker/README.md`.
  - **Storage:** 954 GB SSD. En full nyberegning av alle indikatorer krever
    rundt 200 GB ledig plass, mest til rådata for `VAAT-CONN-01` (N50 og
    myrmodell, ca. 37 GB) og MODIS-fliser for `VAAT-NDVI-01` (ca. 100 GB).
    Beregning fra mellomlagrede data krever langt mindre.
  - **Ytelse:** Se tabellen under. «Fra mellomlager» betyr fra data som
    ligger i repoet eller som lastes ned ferdig beregnet.

    | Indikator | Fra mellomlager | Full nyberegning |
    |---|---|---|
    | `VAAT-FUNC-01` | ca. 3 min | ca. 3 min + nedlasting (ca. 115 MB) |
    | `VAAT-GJEN-01` | under 1 min | over 2 timer |
    | `VAAT-GJEN-02` | sekunder | 11–14 timer høydekart på GPU + ca. 30 min |
    | `VAAT-CONN-01` | noen minutter | over 20 timer |
    | `VAAT-NDVI-01` | ca. 2 min | flere timer (MODIS-nedlasting) |

- **Kjøringsmiljø:**
  - **Lokal PC:** Windows 11. Geodatabibliotekene følger med R-pakken
    `sf` sine Windows-binærfiler: GDAL 3.12.1, PROJ 9.7.1, GEOS 3.14.1.
    Rtools trengs ikke; alle pakker installeres som binærfiler. Noen
    hjelpeskript er PowerShell-skript (Windows PowerShell 5.1) og bruker
    `curl.exe`, som følger med Windows.
- **Programvare:**
  - R 4.6.1
  - QGIS 3.44.12 – bare for `VAAT-CONN-01`, steg 2 (konvertering av N50 2006
    fra SOSI-format).
  - uv 0.11.29 – bare for Python-miljøet til `VAAT-GJEN-02`.
  - Quarto 1.9.38 – bare for å lage indikatordokumentene i `docs/` på nytt.
- **KI-verktøy:**
  - Claude Code (Anthropic), kommandolinjeverktøy og VS Code-utvidelse,
    med språkmodellen Claude Opus (versjon 5.5 i sluttfasen; tidligere
    Claude-versjoner er brukt underveis i prosjektet).
  - Claude (Anthropic), skrivebordsapplikasjon, brukt til oversettelse av
    rapporttekst fra engelsk til norsk.
  - Bruk: utvikling og feilsøking av R- og Python-kode, gjennomgang av
    NINAs originalkode og metodedokumentasjon, kjøring og kontroll av
    analyser, utkast til dokumentasjon (README-filer, metadata) og
    oversettelse av tekst til rapporten.
  - Alle metodiske valg er tatt av prosjektgruppen. Alle resultater er
    kontrollert av prosjektgruppen: kjøringer er gjentatt og gir identiske
    resultater, og verdiene er sammenlignet med NINAs originale indikatorer
    der det var mulig.
  - Det er ikke brukt egne instruksjonsfiler (`CLAUDE.md` / `AGENTS.md`) i
    repoet. Verktøyets arbeidsnotater fra prosjektet legges ikke ved, fordi
    de inneholder tilgangsinformasjon til lisensierte data.
- **Programmeringsspråk:**
  - R 4.6.1 (alle indikatorer)
  - Python 3.12 (bare `VAAT-GJEN-02`, høydemodellen CHMv2; versjon 000.003:
    Python 3.9.25 for CHMv1)
- **Definisjon av analysemiljø:**

  **R-miljø:** Hver indikator har sin egen `renv.lock` med eksakte
  pakkeversjoner. Hver pakke er knyttet til et datert øyeblikksbilde av
  CRAN hos Posit Package Manager, slik at gamle versjoner kan installeres
  som binærfiler. `ecTools` hentes fra GitHub (`NINAnor/eaTools`, fast
  commit). Gjenopprettingen er testet i et tomt bibliotek (ca. 4 minutter
  for alle indikatorene).

  **Python-miljø:** `VAAT-GJEN-02/src/chm_national/` (høydekartet) og
  `VAAT-GJEN-02/src/chm_comparison/` (sammenligning med laserdata og
  kalibrering) har hver sin `pyproject.toml` og `uv.lock` (Python 3.12,
  PyTorch med CUDA). Python trengs bare for å lage et nytt høydekart eller en
  ny kalibrering; leveransene lages på nytt i R fra tabellene som ligger i
  repoet. Versjon 000.003 (erstattet) har sitt eget miljø i
  `VAAT-GJEN-02/src/chm_model/` (Python 3.9, versjonen CHMv1 er laget for).

## 4. Struktur

Hver indikator er en selvstendig mappe som kan kjøres uten de andre.
Skriptene finner filer relativt til sin egen plassering. Hver
indikatormappe følger standardstrukturen:

- _/config_ – Konfigurasjonsfiler (maler for tilgang til egne data).
- _/R_ – All R-kode: nedlasting, beregning, eksport og figurer.
- _/src_ – PowerShell-skript som kjører lange beregninger region for
  region, og Python-kode (`VAAT-GJEN-02`).
- _/data_ – Små inndata og metadata. Store inndata lastes ned av skriptene
  og ligger ikke i repoet.
- _/docs_ – Indikatordokument på engelsk (Quarto, `.qmd` og `.html`) etter
  NINAs ecRxiv-mal, og annen metodikk.
- _/outputs/results_ – Kart og tabeller fra beregningen.
- _/outputs/deliverables_ – Indikatoren i plattformformatet.

I tillegg:

- _/Tools_ (rotmappen) – felles eksportskript (`export_platform_format.R`)
  som alle indikatorene bruker for å skrive leveransefilene, og
  hjelpefunksjoner for indikatordokumentene (`quarto_helpers.R`).
- _VAAT-NDVI-01/experimental_ – uferdig henting av Sentinel-2-data. Ikke
  del av den leverte indikatoren.
- _/docker_ (rotmappen) – et ferdig, låst kjøremiljø (R, R-pakker og
  GDAL/GEOS/PROJ) med skript som kjører indikatorene og lagrer logger,
  versjoner og resultater for hver kjøring. Se `docker/README.md`.

## 5. Input / Output

### Input

Store datasett ligger ikke i repoet. Hver indikator har skript i `R/` som
laster dem ned eller bygger dem. Tabellen viser datasettene som er brukt i
de leverte resultatene, med datoen de ble lastet ned. En ny nedlasting kan
gi en nyere versjon, siden flere av kildene oppdateres løpende.

| Indikator | Datasett | Kilde og versjon | Lastet ned | Hentes med |
|---|---|---|---|---|
| Alle | Regioner (5 landsdeler) og kystlinje | NINAnor/ecosystemCondition, CC BY 4.0 | 2026-06-23 | Ligger i repoet |
| `VAAT-FUNC-01` | ANO – arealrepresentativ naturovervåking | Miljødirektoratet, nasjonal eksport (GeoPackage) | 2026-07-30 | `R/fetch_ano_data.R` |
| `VAAT-FUNC-01` | B12, plante- og lavarter på myr | Artsdatabanken. Åpen, men må nå lastes ned i nettleser (403 for skript, 2026-11-24) | 2026-08-03 | `R/fetch_b12_data.R` |
| `VAAT-FUNC-01` | Indikatorverdier for svenske karplanter | Tyler et al. (2021), tilleggsmateriale | 2026-07-30 | Manuelt, se `R/get_tyler_data.R` |
| `VAAT-GJEN-01`, `VAAT-GJEN-02` (000.003) | NiN-naturtyper | Miljødirektoratet, FILEGDB, EPSG:4326 | 2026-07-28 | `R/fetch_nin_data.R` |
| `VAAT-GJEN-01` | Terreng- og overflatemodell, DTM1/DOM1 | Kartverket, Nasjonal detaljert høydemodell, lest direkte over nett | 2026-07-28 til 2026-09-17 (under kjøring) | Leses av beregningsskriptene |
| `VAAT-GJEN-02` | Laserhøyde (DOM1 − DTM1) i utvalgscellene til `VAAT-GJEN-01`, til kalibrering og usikkerhet | Kartverket, som over | 2026-11 | Se `VAAT-GJEN-02/README.md` |
| `VAAT-GJEN-01` | AR5 skog og myr | NIBIO, FKB-AR5 (begrenset lisens, se under) | 2026-07-28 | `R/extract_ar5_skog_myr.R` |
| `VAAT-GJEN-01` | AR50 skog og myr (åpen reserveløsning) | NIBIO, AR50 | 2026-07-21 | `R/build_ar50_*.R` |
| `VAAT-GJEN-01`, `VAAT-GJEN-02` | Bioklimatiske soner | Moen-sonene, Miljødirektoratets kartjeneste (lag «soner2017»). Åpen ved nedlasting, men tjenesten er borte (2026-11-24) | 2026-07-20 | `R/fetch_bioclim_zones.R` |
| `VAAT-GJEN-01` | Skogforstyrrelser 1986–2020 | Senf og Seidl (2021), Zenodo-post 7080016 | 2026-07-22 | `R/fetch_disturbance.R` |
| `VAAT-GJEN-01` | Bygninger | OpenStreetMap | 2026-07-23 | `R/fetch_osm_buildings.R` |
| `VAAT-GJEN-01`, `VAAT-GJEN-02` | SSB-rutenett 10 og 50 km | SSB via Kartverket | 2026-07-21 | `R/build_ssb_grids.R` |
| `VAAT-GJEN-02` | Ortofoto, 50 cm RGB | Kommersiell nasjonal mosaikk fra Field Geospatial AS, produktår 2025, med flyprosjektene i `metadata/` (kan ikke deles, se indikatorens README) | Lest 2026-11 (000.003: 2026-09-04 til 2026-09-17) | Brukerens egen kilde |
| `VAAT-GJEN-02` | AR5 myr | NIBIO, FKB-AR5 (begrenset lisens) | 2026-07-28 | Fra `VAAT-GJEN-01` |
| `VAAT-GJEN-02` | Høydemodell for trær | CHMv2 (Meta og World Resources Institute), `facebook/dinov3-vitl16-chmv2-dpt-head`, Hugging Face (DINOv3-lisens) | 2026-11 | Lastes ned automatisk, se indikatorens README |
| `VAAT-GJEN-02` (000.003) | Høydemodell for trær | Meta HighResCanopyHeight (CHMv1), «aerial»-sjekkpunkt (Apache-2.0) | 2026-09 | Se `docs/CHM_MODEL_SETUP.md` |
| `VAAT-CONN-01` | N50 Kartdata, historiske data 2023 og 2013 | Kartverket via Geonorge, FGDB | 2026-08-06 | `R/fetch_n50_infrastructure_data.R` |
| `VAAT-CONN-01` | N50 Kartdata, historiske data 2006 | Kartverket via Geonorge, SOSI | 2026-08-06 | `R/fetch_n50_infrastructure_data.R` + QGIS |
| `VAAT-CONN-01` | Regulerte innsjøer | NVE, Vannkraft, via Geonorge (FGDB) | 2026-08-06 | `R/fetch_n50_infrastructure_data.R` |
| `VAAT-CONN-01` | Myrmodell (MyrMod2Rv) | «Våtmark basert på NiN» (Bakkestuen m.fl.), GeoTIFF via Geonorge, fil datert 2023-06-19 | 2026-08-07 | `R/fetch_wetland_map.R` |
| `VAAT-CONN-01` | NiN-naturtyper | Miljødirektoratet, FILEGDB, EPSG:4326 | 2026-08-27 | `R/fetch_nin_data.R` |
| `VAAT-CONN-01` | AR5 myr | NIBIO, FKB-AR5 (begrenset lisens) | 2026-07-28 | Fra `VAAT-GJEN-01` |
| `VAAT-NDVI-01` | NDVI, MODIS MOD13Q1 v6.1 | NASA LP DAAC (Didan, 2021), 2000–2026, slutten av mai til september | 2026-08-28 | `R/fetch_modis_ndvi.R`; resultatet ligger i repoet |
| `VAAT-NDVI-01` | NiN-naturtyper | Miljødirektoratet, FILEGDB, EPSG:4326 | 2026-08-05 | `R/fetch_nin_data.R` |

**Lisensbegrensninger.** AR5 er bare tilgjengelig for parter i Norge
digitalt. Derfor publiseres ikke AR5-polygoner eller myrflater avledet av
dem; de genereres lokalt av den som har tilgang. Unntaket er polygonkartet
for `VAAT-GJEN-01`, som viser 20 × 20 m-cellen rundt hvert utvalgspunkt
trukket i AR5 myr. Ingen AR5-polygongrenser er med. Ortofotoet til `VAAT-GJEN-02` er
kommersielt og kan ikke deles. Tabellene fra 20 m-beregningen (summert
per region, 50 km-rute og stratum, uten geometri) ligger i repoet, slik at
leveransene kan lages på nytt uten bildene og uten AR5.

**Mellomlager for `VAAT-CONN-01`.** Avledede data som tar over 20 timer å
beregne (ca. 2 GB) publiseres som Release-filer på GitHub og hentes med
`VAAT-CONN-01/R/download_caches.R`.

- Didan, K. (2021). *MODIS/Terra vegetation indices 16-day L3 global 250m
  SIN grid V061* [Datasett]. NASA EOSDIS Land Processes Distributed Active
  Archive Center. https://doi.org/10.5067/MODIS/MOD13Q1.061
- Tyler, T., Herbertsson, L., Olofsson, J., & Olsson, P. A. (2021).
  Ecological indicator and traits values for Swedish vascular plants.
  *Ecological Indicators, 120*, 106923.
  https://doi.org/10.1016/j.ecolind.2020.106923

### Output

Hver indikator avslutter med `R/export_deliverables.R`, som skriver til
`outputs/deliverables/` (`VAAT-GJEN-02`: `R/export_deliverables_20m_cells.R`,
uten polygonfil fordi AR5 ikke er åpne data):

- `<ID>_indicatorMap_region.rds` – `sf`-objekt i EPSG:25833, én rad per
  landsdel, kolonnene `area, areaId, v_ÅÅÅÅ, sd_ÅÅÅÅ, i_ÅÅÅÅ,
  reference_high, reference_low, thr` (variabelverdi, usikkerhet,
  indikatorverdi 0–1, referanse- og grenseverdi på variabelskalaen, og
  terskel for god tilstand på indikatorskalaen). Finere enheter
  (rutenett, polygoner, flater) skrives i egne filer med de samme
  kolonnene.
- `<ID>_values.csv` / `.xlsx` – samme tabell uten geometri, med nasjonal
  verdi og tilleggskolonner. Regnearket har et `metadata`-ark med
  definisjoner av variabel, skalering, referanseverdier, usikkerhet og
  kilder.
- `<ID>_map.png` – kart over indikatorverdien per landsdel.

Kolonnenavnene følger plattformens eksempelfil (`reference_high`);
plattformens dokumentasjon og kontrakten skriver `referance_high`.

`outputs/results/` inneholder kart, tabeller og diagnostikk fra
beregningen.

## 6. Installasjon / Kjøring

1. Installer R 4.6.1. Klon repoet.
2. Sett opp R-pakkene for indikatoren du skal kjøre. Fra indikatorens mappe:

   ```r
   install.packages("renv")
   renv::restore(lockfile = "renv.lock", library = .libPaths()[1], prompt = FALSE)
   ```

3. Bare for `VAAT-GJEN-02`, og bare for å lage et nytt høydekart: det
   kjøres med Docker på Linux (eller WSL2) med NVIDIA-GPU, se
   `VAAT-GJEN-02/README.md`. Leveransene kan lages fra tabellene i repoet
   uten dette.
4. Kjør skriptene i rekkefølgen indikatorens README angir. Mønsteret er
   det samme for alle:
   1. nedlastingsskriptene i `R/` (`fetch_*`, `build_*`);
   2. beregningen (`NO_<ID>_..._pipeline*.R` eller tilsvarende);
   3. `R/export_deliverables.R`;
   4. `R/make_report_map.R`.

Skriptene kan kjøres fra RStudio, med `Rscript skript.R` eller med
`source()`. De setter selv riktig arbeidsmappe.

**Alternativ: Docker (Linux, macOS, eller Windows via WSL).** Docker-miljøet
låser også R-versjonen og kartbibliotekene, ikke bare R-pakkene, slik at
resultater fra ulike maskiner kan sammenlignes. Fra repoets rotmappe:

```bash
bash docker/build_image.sh        # én gang, noen minutter
bash docker/check_setup.sh        # viser hvilke inndata som må skaffes manuelt
bash docker/run_indicators.sh     # flere timer; kjør i screen eller tmux
```

Detaljer, også for de lange kjøringene (AR5-varianten av konnektivitet og
nye høydeprediksjoner for `VAAT-GJEN-02`), står i
[`docker/README.md`](docker/README.md).

## 7. Lisens / Rettigheter

Copyright (C) 2026 Sállir Natur AS

Koden, dokumentasjonen og resultatene i repoet er lisensiert under GNU
General Public License versjon 3 (GPL-3.0). Se
[**LICENSE**-filen](LICENSE) for hele lisensteksten. Innholdet kan brukes,
endres og videredistribueres på vilkårene i lisensen. Det leveres uten
noen form for garanti.

GPL-3.0 er valgt fordi deler av koden og strukturen i Quarto-dokumentene
er tilpasset fra NINAs ecRxiv, som er lisensiert under GPL-3.0.

**Tredjepartsmateriale**

| Kilde | Lisens | Brukt til |
|---|---|---|
| [NINAnor/ecRxiv](https://github.com/NINAnor/ecRxiv) | GPL-3.0 | Deler av koden for `VAAT-FUNC-01`, `VAAT-GJEN-01`, `VAAT-GJEN-02`, `VAAT-NDVI-01` og `VAAT-CONN-01`, og malen som Quarto-dokumentene følger |
| [NINAnor/ecosystemCondition](https://github.com/NINAnor/ecosystemCondition) | CC BY 4.0 | Regioner og kystlinje, og arbeidsflyten for NDVI i `VAAT-NDVI-01` |
| [NINAnor/eaTools](https://github.com/NINAnor/eaTools) | MIT (Copyright (c) 2022 eaTools authors) | Skaleringsfunksjonen `ec_normalise()`, gjengitt i `VAAT-FUNC-01` |

Data som hentes av skriptene, er underlagt lisensene til de opprinnelige
kildene og omfattes ikke av lisensen for repoet. Indikatorene er ikke
offisielle NINA-produkter.
