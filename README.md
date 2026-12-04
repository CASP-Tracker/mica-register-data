# CASP Tracker - ESMA MiCA register data

**Search the MiCA license list in your browser: <https://casptracker.eu>**

[CASP Tracker](https://casptracker.eu) is a free, independent search tool for the EU's MiCA license list (the ESMA CASP register): type the name or website of a crypto exchange and see its licence, regulator and authorisation date. This repository holds the open data behind it.

On the site: [MiCA license list](https://casptracker.eu) · [crypto exchanges with a MiCA license (TOP 100)](https://casptracker.eu/top-cryptocurrency-exchanges/) · [ESMA crypto warning list](https://casptracker.eu/esma-crypto-warning-list/) · [MiCA stablecoins (EMT)](https://casptracker.eu/e-money-token-list-under-mica/) · [licences by country](https://casptracker.eu/crypto-license-in-europe-by-country/) · [methodology](https://casptracker.eu/about/#methodology)

Cleaned, machine-readable datasets from the European Securities and Markets Authority (ESMA) interim registers under the EU's **MiCA** regulation (Markets in Crypto-Assets, Regulation (EU) 2023/1114). Maintained by [CASP Tracker](https://casptracker.eu), a searchable directory of MiCA-licensed crypto-asset service providers.

- Last verified against the live ESMA source: **2026-12-04**
- Newest record date inside the CASP register: **2026-12-03**

## Datasets

| File | Register | Entries | Description |
|---|---|---|---|
| [`data/casps.json`](data/casps.json) | Authorised CASPs | **420** | Crypto-asset service providers holding a MiCA (CASP) authorisation |
| [`data/ncasps.json`](data/ncasps.json) | NCASP warning list | **218** | Non-compliant entities flagged by national regulators |
| [`data/emts.json`](data/emts.json) | EMT issuers | **26** issuers (51 white papers) | E-money token (stablecoin) issuers under MiCA Title IV |
| [`data/arts.json`](data/arts.json) | ART issuers | **0** | Asset-referenced token issuers under MiCA Title III (the register has been empty since launch) |
| [`data/corrections.json`](data/corrections.json) | Corrections log (derived) | **24** defects | Defects CASP Tracker found in ESMA's register files, with the evidence, the dates and ESMA's own status. Readable version: [`CORRECTIONS.md`](CORRECTIONS.md). No ESMA counterpart |
| [`data/countries.json`](data/countries.json) | Licences by country (derived) | **30** EEA states | Per-country statistics derived from the three datasets above: licences by home state, providers passported in, licensed exchanges, regulators, warnings, EMT issuers. No ESMA counterpart |

`source/` holds the raw ESMA CSV snapshots the datasets are built from (`CASPS.csv`, `NCASP.csv`, `EMTWP.csv`, `ARTZZ.csv`). Filenames are stable, so **the git history of this repository doubles as a changelog of the ESMA registers**: every refresh commit shows exactly which entries were added or changed. ESMA itself does not publish register history.

## Why not use the raw ESMA CSVs directly?

The official interim CSVs are hard to consume programmatically. The cleaning scripts fix, among other things:

- mojibake and stray U+FFFD characters in names and addresses;
- invalid country codes (`EL` used for Greece, `SL` as a source typo for Slovenia);
- inconsistent separators in the passporting column (`|`, ` I `, `/`, `,`);
- junk in the website columns (a postal code parsed as a URL, page titles, `https.//` typos);
- duplicate rows for the same entity (the register re-lists an entity under the same LEI and legal name when its authorisation is extended, e.g. DekaBank, EUWAX): these are merged into one entry with a union of services and markets and the earliest authorisation date;
- the 10 MiCA services are detected by distinctive phrases in the text, because the letter prefixes in the source are unreliable and often missing;
- service labels that arrive cut short (the AMF submits `d. exchange of crypto-assets for other`, the Bulgarian FSC `d. exchange of crypto-assets`), which a plain phrase match drops without a trace. Until 2026-09-17 that cost 16 providers their service d in this dataset. Every one was checked against the home regulator's own register before the fix, and the cleaning script now prints any label it cannot place;
- dates converted from `dd/mm/yyyy` to ISO 8601.

We normalise, and we change a value only against a second, named source. A row that vanishes from ESMA's file while a second, named source shows the authorisation still stands is kept with the values ESMA last printed and marked `kept` (so far once: ILIRIKA, 18 November 2026). Every defect we have found in ESMA's files, whether we corrected it or only flagged it, is logged in [`CORRECTIONS.md`](CORRECTIONS.md) (as data: [`data/corrections.json`](data/corrections.json)) with the evidence, the commit of this repository in which our fix first appeared, and whether ESMA has since corrected its own file. On 2026-12-01 the log held 24 defects. ESMA had corrected 9 of them in its own file, and in 5 cases our fix was public here first, between 4 and 102 days before ESMA's. Every correction in the scripts is coded to switch itself off the moment ESMA fixes the row, and the build stops if a correction has no entry in the log. Run `git log -p source/CASPS.csv` to see a defect and its later fix in ESMA's own file.

Full methodology: the **CASP Tracker Verification Protocol**, described at <https://casptracker.eu/about/#methodology>. Each refresh starts by downloading the live CSVs from esma.europa.eu and comparing SHA-256 hashes byte for byte; the datasets are regenerated whenever the source changes.

## Schema

All JSON files share the same top level: `generatedAt` (build timestamp), `lastChanged`, `source` (the ESMA CSV URL, or for the derived `countries.json` the three URLs it is built from), `count`, and `items[]`. `casps.json` additionally carries `lastDataUpdate` (the newest record date inside the register), `sourceRows` (the data rows in ESMA's current CSV) and `keptRows` (rows that file no longer prints and we keep, see `kept` below), so `count` equals `sourceRows` minus the merged duplicate rows plus `keptRows`.

Three dates that are easy to confuse, and deliberately are not the same thing:

- **`lastChanged`** is the date this dataset's content last actually changed. A refresh that finds the register unchanged does not move it, so it is the honest answer to "when was this modified" and it is what feeds `dateModified` in the site's structured data.
- **`lastDataUpdate`** (`casps.json` only) is the newest record stamp *inside* ESMA's register. It says how current the source records are, not when we published them: ESMA can stamp a batch weeks before we pick it up.
- **`generatedAt`** is merely when the build ran, and moves on every rebuild even when nothing changed.

The date each dataset was last verified against the live ESMA source, whether or not anything changed, is published at the top of this file and on the site.

### `data/casps.json` (authorised CASPs)

| Field | Meaning |
|---|---|
| `slug` | Stable URL-safe identifier assigned by CASP Tracker |
| `name` | Display name (commercial name preferred over legal name) |
| `legalName` | Registered legal name |
| `authority` | Full name of the authorising national regulator |
| `homeState` | Home member state, ISO 3166-1 alpha-2 |
| `lei` | Legal Entity Identifier (ISO 17442) |
| `leiCountry` | Country of the LEI registration |
| `address` | Registered address as listed by ESMA |
| `website`, `websiteHref` | Display URL and normalised `https://` link (empty when the source has no usable URL) |
| `services` | Authorised MiCA services as letters `a`-`j` (see below) |
| `countries` | EEA markets the authorisation is passported into (ISO codes) |
| `authDate`, `authDateRaw` | Authorisation date, ISO and as printed in the source |
| `endDate` | End of authorisation, `null` while active |
| `comments` | Free-text comments from the register |
| `lastUpdate`, `lastUpdateRaw` | Last update date of the record |
| `companyRegisterNumber`, `companyRegisterName`, `companyRegisterCountry` | The entity's national commercial-register identifier (e.g. a German Handelsregister number, a Dutch KvK number), resolved from [GLEIF](https://www.gleif.org)'s public API by LEI. This is **not** the LEI and **not** a MiCA-specific number: every company has one, licensed or not. Present for most, but not all, entries. |
| `ncaNumberStatus` | Whether the home regulator assigns a MiCA-specific reference number at all: `register` (a public, browsable register exists), `informal` (only per-decision references exist, no browsable register), or `none` (confirmed not to assign a separate number). |
| `ncaNumber`, `ncaNumberLabel` | The regulator-assigned MiCA reference number and its label (e.g. `"41000007"` / `"AFM authorisation number"`), where known. An entity in a `register`-status country without a value here simply means we have not sourced that specific number yet, not that one doesn't exist. |
| `kept` | Present only on an entry whose row ESMA's current file no longer prints, while a second, named source shows the authorisation still stands: `missingSince` (the first ESMA file without the row), `lastInSource` (the last file that had it) and `correction` (the id of its entry in the corrections log). Every other field holds the value ESMA last printed. The entry returns to ESMA's own values the day ESMA lists it again |

ESMA's own register carries only the LEI (MiCA Art. 109(5)(a)); the two extra identifier fields above are purely national artifacts, researched and joined by CASP Tracker per-country. See `scripts/fetch-register-numbers.mjs` and `scripts/fetch-nca-numbers.mjs` below.

The 10 MiCA crypto-asset services (Art. 3(1)(16) MiCA):

| Letter | Service |
|---|---|
| a | Custody and administration of crypto-assets |
| b | Operation of a trading platform |
| c | Exchange of crypto-assets for funds |
| d | Exchange of crypto-assets for other crypto-assets |
| e | Execution of orders on behalf of clients |
| f | Placing of crypto-assets |
| g | Reception and transmission of orders |
| h | Advice on crypto-assets |
| i | Portfolio management of crypto-assets |
| j | Transfer services for crypto-assets |

### `data/ncasps.json` (warning list)

| Field | Meaning |
|---|---|
| `authority` | National regulator that flagged the entity |
| `homeState` | Regulator's country |
| `leiName`, `commercialName` | Names as listed |
| `website` | Raw website value from the source (may hold several URLs separated by `\|`) |
| `domains` | Parsed domain list; **use these for exact matching**, the list contains look-alike scam domains that imitate real exchanges |
| `reason`, `comments` | Free text from the register |
| `decisionDate`, `lastUpdate` | ISO dates |

The top level of this file additionally carries `regulators`: one object per national authority that has filed at least one entry (`authority`, `short`, `homeState`, `count`), sorted by entries filed. It is derived from the rows on every build, and the `note` field quotes it, so neither can drift from the data.

Note: the warning list is fed by a small number of national authorities. Currently 7 have filed entries: 181 of 218 come from Italy's CONSOB, 27 from the Bank of Lithuania (LSC), 6 from Belgium's FSMA, and one each from the Dutch AFM, the Czech National Bank, Estonia's Finantsinspektsioon (EFSA) and Slovakia's NBS. FSMA and the Czech National Bank filed their first entries in September 2026, the Bank of Lithuania and Estonia's Finantsinspektsioon in November 2026. Until September the list had three contributors. It is **not** a complete EU-wide blacklist, and absence from it is not a clean bill of health.

### `data/emts.json` (e-money token issuers)

One item per issuer, merged by LEI and legal name from ESMA's register of EMT white papers (one source row per white paper). `wpCount` is the number of white-paper rows in the register itself; the per-issuer `whitepapers` arrays hold slightly fewer entries (currently 47 of 51), because an issuer can notify the same white paper more than once under an identical URL, date and note, and those are collapsed. Same distinction as `sourceRows` vs `count` in `casps.json`: the register's figure and ours are not the same number.

| Field | Meaning |
|---|---|
| `lei`, `leiName`, `name` | Identifier, legal name, display name |
| `homeState`, `authority`, `address` | Home state, regulator, registered address |
| `website`, `websiteHref` | Issuer website |
| `type` | `emi` (e-money institution) or `credit` (credit institution, i.e. a bank) |
| `ex484`, `ex485`, `exempt` | Art. 48(4)/48(5) MiCA exemption flags |
| `tokens` | Token tickers from a hand-verified map (the source has **no** ticker column; see `scripts/clean-token-issuers.mjs`, issuers we could not verify get an empty list) |
| `currencies` | Reference currency (ISO 4217) of each token in `tokens`, as an object keyed by ticker. Read from the issuer's own white paper or page where one exists, otherwise inferred from the ticker |
| `entityAuthDate` | Date of the underlying e-money or banking licence (can far predate MiCA) |
| `firstWpDate`, `lastUpdate` | First white paper notification and last record update |
| `whitepapers` | Every notified white paper: `{url, date, note}` |
| `dti`, `dtiFfg` | ISO 24165 Digital Token Identifiers and functionally fungible group codes |
| `caspSlug`, `caspWebsite` | Join keys to `casps.json` when the issuer also holds a CASP authorisation |

### `data/arts.json` (asset-referenced token issuers)

Same top-level shape; `items` is empty because no ART issuer has been authorised in the EU yet.

### `data/countries.json` (MiCA licences by country, derived)

Unlike the four datasets above, this one has no ESMA counterpart: every figure is derived by CASP Tracker from `casps.json`, `ncasps.json` and `emts.json`, one item per EEA state (EU-27 plus Iceland, Liechtenstein and Norway), sorted by licences issued. It feeds <https://casptracker.eu/crypto-license-in-europe-by-country/>. Next to `count` and `items` the top level carries `totals` (register-wide figures: `count`, `sourceRows`, `keptRows`, `lastDataUpdate`, `states`, `countriesWith`, `zeroStates`, `regulators`, `futureDated`, `exchanges`, `banks`), and `source` lists the three ESMA CSVs the inputs come from. "Last verification" below means the date at the top of this file.

| Field | Meaning |
|---|---|
| `cc`, `name`, `slug` | ISO 3166-1 alpha-2 code, English name, URL segment of the country page (`/crypto-license-in-<slug>/`) |
| `licences` | Entries whose home state (`ae_homeMemberState`) is this country. Authorisations and Article 60 notifications are counted together, exactly as ESMA lists them in `ac_authorisationNotificationDate` |
| `share` | `licences` as a percentage of all entries in `casps.json`, one decimal |
| `passportedIn` | Entries licensed in another EEA state that list this country in their passporting column (`ac_serviceCode_cou`) |
| `serving` | `licences` + `passportedIn`: every provider allowed to serve the country's residents |
| `exchanges`, `exchangesServing` | Licences covering a trading platform or exchange services (MiCA services b, c or d), among home licences and among `serving` |
| `tradingPlatforms`, `custody` | Home licences covering service b, and service a |
| `banks` | Home licences whose legal name reads as a bank (bank, Volksbank, Raiffeisen, Sparkasse, eG and similar). A heuristic, not a register field |
| `onlyExecution` | Home licences whose only service is e (execution of orders) |
| `capitalClasses` | `[class 1, class 2, class 3]` counts per MiCA Annex IV (EUR 50,000 / 125,000 / 150,000), the highest class implied by each service set |
| `avgServices`, `medianMarkets`, `homeOnly` | Average number of services per home licence, median number of EEA markets a home licence is notified to (no passporting counts as 1), and home licences notified to no other market |
| `first`, `latest`, `future`, `last12mo` | Earliest and most recent authorisation dates (`latest` ignores rows dated after the last verification), rows dated after the last verification (still counted in `licences`), and rows dated within 12 months before the newest record |
| `regulators` | Distinct authorities among home licences: `{full, short}` |
| `ncaNumberStatus` | Whether the home regulator assigns a MiCA reference number (`register`, `informal`, `none`), `null` for states with no licences |
| `warnings` | NCASP entries filed by this country's regulator. Only seven regulators report to that list, so 0 means none reported, not none issued |
| `emtIssuers` | Authorised e-money token issuers based in the country |

### `data/corrections.json` (corrections log, derived)

One item per defect found in ESMA's files. The top level carries `summary` (counts by kind and status, and the range of days by which our fixes came first). Readable version with the same content: [`CORRECTIONS.md`](CORRECTIONS.md).

| Field | Meaning |
|---|---|
| `id`, `title`, `kind` | Stable key, a one-line headline, and `corrected` (a value we publish differs from ESMA's, backed by a second, named source), `repaired` (a format defect read correctly without changing any fact) or `flagged` (reported, not changed) |
| `register`, `field` | Which ESMA file (`CASPS`, `NCASP`, `EMTWP`) and which field |
| `entities`, `leis`, `count` | The providers concerned |
| `esmaValue`, `ourValue`, `evidence` | What ESMA's file says, what we publish, and the named source behind it |
| `foundOn`, `inSourceSince` | When we found it, and the first ESMA file in which we saw it (this repository starts on 2026-07-20) |
| `publicSince` | First commit of this repository whose data carries our fix (`date`, `commit`, `url`), `null` when we did not change the value |
| `esmaFixed` | The last of our ESMA downloads that still had the defect (`after`) and the first that no longer did (`by`), with the commit |
| `status`, `aheadOfEsma`, `leadDays` | Recomputed against ESMA's current files on every build: `open` or `fixed-by-esma`, whether our fix was public before ESMA's, and by how many days (`min` to `max`) |
| `check`, `override`, `note` | The test run against the source, the place in the scripts that applies the fix, and remarks |

## Scripts

`scripts/` contains the cleaning scripts exactly as used in the casptracker.eu build pipeline, published for transparency of the methodology:

- `clean-data.mjs`: `CASPS.csv` to `casps.json` (also joins in the company-register and NCA-reference numbers below)
- `clean-ncasp.mjs`: `NCASP.csv` to `ncasps.json`
- `clean-token-issuers.mjs`: `EMTWP.csv` + `ARTZZ.csv` to `emts.json` + `arts.json`
- `build-country-stats.mjs`: `casps.json` + `ncasps.json` + `emts.json` to `countries.json` (the derived per-country statistics; the field definitions are in its header)
- `build-corrections.mjs`: checks every logged defect against the current ESMA files, writes `corrections.json` and `CORRECTIONS.md`, and stops the build if a correction in the cleaning scripts has no entry in the log
- `fetch-register-numbers.mjs`: resolves every CASP's national company-register number from the free public GLEIF API by LEI
- `fetch-nca-numbers.mjs`: fetches MiCA-specific regulator reference numbers in bulk from the five national sources confirmed machine-readable so far (Netherlands/AFM, France/AMF, Luxembourg/CSSF, Croatia/HANFA, Denmark/Finanstilsynet); prints a diff against the hand-curated overrides in `clean-data.mjs` rather than writing data directly, so each new number gets a sanity check before it ships

They expect the website project's directory layout (input CSVs in the project root under their local names, output to `src/data/`), so they are reference material here rather than a ready-to-run toolchain.

## Licensing and attribution

- **Scripts** (`scripts/`): [MIT License](LICENSE).
- **Cleaned datasets** (`data/`): [Creative Commons Attribution 4.0](LICENSE-DATA.md). Please attribute **"CASP Tracker (casptracker.eu)"** and acknowledge ESMA as the underlying source.
- **Raw CSV snapshots** (`source/`): (c) European Securities and Markets Authority (ESMA), reproduced with source acknowledgment in line with ESMA's legal notice. Official register page: <https://www.esma.europa.eu/esmas-activities/digital-finance-and-innovation/markets-crypto-assets-regulation-mica>

This repository is informational only and is not legal or financial advice. Always verify against the official ESMA register before making decisions.

Note on source stability: ESMA has announced that the interim CSV registers will move into its IT systems during 2026, so the source URLs may change.

## Links

- Searchable MiCA license list: <https://casptracker.eu>
- ESMA crypto warning list: <https://casptracker.eu/esma-crypto-warning-list/>
- MiCA stablecoin (EMT) list: <https://casptracker.eu/e-money-token-list-under-mica/>
- Asset-referenced tokens (ART): <https://casptracker.eu/asset-referenced-tokens-art/>
- MiCA licences by country: <https://casptracker.eu/crypto-license-in-europe-by-country/>
- Contact: <contact@casptracker.eu>
