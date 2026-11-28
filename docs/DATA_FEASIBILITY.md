# Data feasibility gate

**Status: IN PROGRESS — UPAg APY and state-level consumer prices are profiled; mandi coverage/units/terms for candidate crops, consumer-price reuse terms, and cross-source feasibility remain open.**

The data gate is a hard prerequisite for any agriculture ingestion pipeline, dashboard, or model. Public documentation establishes that candidate datasets and APIs exist, but that is not proof that the project can fetch and legally use the records at the needed grain.

## Environment check

On 2026-11-28, the user ran NASA POWER and OGD requests from a network-enabled terminal and received records. Earlier probes from this workspace could not resolve DNS for public data hosts. GitHub CLI also reported an invalid token, and GitHub API DNS resolution failed.

### Retrieved sample: NASA POWER weather

- Request: daily point endpoint for latitude 28.6, longitude 77.2, dates 2023-01-01 through 2023-01-03; parameters `PRECTOTCORR` and `T2M`; community `AG`.
- Retrieval date: 2026-11-28 (user-run probe; exact local time not captured).
- Result: HTTP 200, `application/json`; 3 daily observations for each parameter.
- Values: precipitation corrected `0.0 mm/day` on all three dates; temperature at 2 meters `12.9`, `12.26`, and `9.98 C`.
- Metadata: NASA/POWER API v2.10.5, source MERRA2, time standard LST, point elevation 206.37 m, fill value -999.0.
- Limitations: this is a three-day, single-point connectivity sample only. It does not establish historical coverage, appropriate spatial aggregation, quality over the full period, or comparability with the other source grains. Do not use it as analytical evidence.
- Terms/access: NASA's Registry of Open Data on AWS lists POWER data as having no restrictions on use, access, or download and displays CC BY 4.0. NASA's [POWER referencing guide](https://power.larc.nasa.gov/docs/referencing/) requests citation with the service name, version, and access date, and requests notification when data are redistributed. Record attribution in any published output; see the [POWER registry entry](https://registry.opendata.aws/nasa-power/).
- Extended-history profile: the user downloaded the daily JSON for 2019-01-01 through 2023-12-31 at the same point (longitude 77.2, latitude 28.6), with `PRECTOTCORR` and `T2M` in LST. NASA POWER/MERRA2 returned all 1,826 expected dates for both parameters, with no absent date keys, null values, or `-999.0` fill values. Units are mm/day and C; observed min/max/mean were 0.0/72.53/2.175 for precipitation and 7.48/40.26/25.106 for temperature. The full response is ignored at `data/raw/feasibility/weather-power-2019-2023.json`.
- Spatial limitation: (77.2, 28.6) is the Delhi point used in the initial connectivity probe. It is not representative weather for the West Bengal Rice pilot. The complete time series passes the point-level access and missingness check only.
- A source-backed point candidate is the Hooghly district headquarters, Chinsurah: the [Hooghly district administration](https://hooghly.nic.in/district-stat/) lists 22°55′N, 88°24′E (22.9167, 88.4). This is a representative point near the district headquarters, not a district-wide weather average.
- The user fetched that Hooghly headquarters point for 2019-01-01 through 2023-12-31. NASA POWER returned coordinates [88.4, 22.917, 15.81 m], MERRA2, LST, and all 1,826 dates for both variables with no missing date keys, nulls, or fill values. PRECTOTCORR (mm/day) min/max/mean: 0.0/131.43/4.167; T2M (C): 11.58/36.92/25.901. The ignored response is `data/raw/feasibility/weather-power-hooghly-hq-2019-2023.json`. This is a complete point series near the district HQ, not district-wide weather.

### OGD mandi prices

- Resource: [Variety-wise Daily Market Prices Data of Commodity](https://data.gov.in/resource/variety-wise-daily-market-prices-data-commodity), resource ID `35985678-0d79-46b4-9ed6-6f13308a1d24`.
- Retrieved on 2026-11-28 with `limit=5`; API response reported total `83,375,064` records. Five default-order sample rows include potato at Sheoraphuly market, Hooghly, West Bengal, dated 11/11/2009 through 15/11/2009. A separate descending-date request returned five records dated 27–28/11/2026. Local samples are in the ignored `data/raw/feasibility/` directory.
- Observed fields: `Arrival_Date`, `Commodity`, `Commodity_Code`, `District`, `Grade`, `Market`, `Max_Price`, `Min_Price`, `Modal_Price`, `State`, `Variety`. No arrival-quantity field appears in this resource schema.
- On 2026-11-28, commodity-filtered ascending/descending probes returned Rice (1,888,430 records; earliest sampled date 12/03/2001, latest 27/11/2026) and Wheat (3,561,502 records; earliest sampled date 10/01/2001, latest 27/11/2026). These are first/last rows from sorted API queries, not a verified continuous date range; each query returned five rows. The actual samples are in ignored files `mandi-rice-{asc,desc}.json` and `mandi-wheat-{asc,desc}.json` under `data/raw/feasibility/`.
- Filter diagnostic: filtering Rice by West Bengal alone returned 412,833 rows. An exact date filter for `27/11/2026` returned 53 Rice rows across India and 21 Rice rows in West Bengal. Both `27/11/2026` and `2026-11-27` matched. The earlier exact-date probes for 15 January 2019, 2020, and 2022 returned zero for both Rice and Wheat in West Bengal; this establishes no rows on those particular dates, not absence of historical overlap. Diagnostic responses are saved locally as `mandi-filter-*.json`.
- Attempts to locate historical overlap by repeatedly querying the OGD API timed out, first during sorted offset access and then on an exact-date request. Treat this as an access/performance limitation, not evidence of missing historical observations. Do not use the OGD API for date-by-date backfill until a reliable extraction method is established.
- Alternative identified: CEDA's documented [Agri Market Data API](https://api.ceda.ashoka.edu.in/documentation/) exposes Agmarknet price and quantity endpoints; the CEDA portal describes Agri Market coverage since 2001 and monthly updates. Inspect its request schema and terms, then test a narrow historical query before deciding which mandi source to use.
- The CEDA documentation page is reachable, but the guessed `https://api.ceda.ashoka.edu.in/openapi.json` URL returned HTTP 404 on 2026-11-28. The expected schema file was therefore not created; use the interactive documentation page to inspect the endpoint contract rather than assuming a conventional OpenAPI path.
- The user inspected `POST /agmarknet/prices` and found a request example with `commodity_id`, `state_id`, array-valued `district_id` and `market_id`, and `from_date`/`to_date`. The example selects Wheat in Rajasthan/Alwar for two markets and dates 2025-03-01 through 2025-06-01. This is more complete than the earlier minimal body; use the live endpoint's full schema. Price units and response granularity still need confirmation.
- The CEDA API returned `Unauthorised, no api key passed` when called without a key. The official API home page provides email/OTP registration and key generation. Obtain a key there and apply it through the Swagger UI's authentication control before querying the commodity and geography catalogs. Do not paste the key into chat or commit it.
- The user clarified that the key-like value in the pasted curl command was fake, not their real CEDA API key; no real credential exposure was reported. The `/v1/agmarknet/markets` call authenticated but returned `Invalid indicator specified` for the body without an `indicator`; retry with `indicator: "price"`, as shown in the endpoint request example.
- A subsequent `/v1/agmarknet/markets` request with `district_id: [338]` and `indicator: "price"` returned a server error because PostgreSQL could not cast `{"338"}` to integer. This endpoint expects a scalar integer `district_id`; the array shape in the separate prices request example should not be copied to markets without checking that endpoint's schema.
- After changing `district_id` to scalar `338`, the user received HTTP 504 from nginx while querying CEDA markets for Rice/West Bengal/Hugli with `indicator: "price"`. This is an upstream timeout, not evidence that the market or historical price data is absent. Retry once; if it recurs, use a CEDA data-tool download or pause CEDA API integration pending service/access clarification rather than issuing repeated broad requests.
- After authentication, the user retrieved the CEDA commodity and geography catalogs. Commodity IDs: Wheat `1`, Rice `3`. The sample geography IDs `state_id=3`, `district_id=41` identify Punjab and Ludhiana, not West Bengal. CEDA lists West Bengal as state `19`; the 2011-census geography row for Hugli is district `338`. Check how this legacy district mapping aligns to APY's Hooghly geography before joining.
- A local cross-check found 696 UPAg Rice rows for West Bengal, across 22 district names, in all 12 years from 2013-2014 through 2024-2025. The retail-price CSV has 3,121 nonmissing West Bengal Rice daily prices from 2015-01-02 through 2023-11-03. These establish candidate temporal and state-level coverage, not mandi overlap or a valid district-level join.
- A deeper local profile found no missing production or yield in West Bengal Rice APY rows. However, row coverage changes: 18 districts appear in 2013-2014 through 2015-2016; 21–22 appear in subsequent years; and Rabi Rice rows are absent in both 2023-2024 and 2024-2025 (43 rows per year versus 64 in 2016-2017 through 2022-2023). Do not interpret missing season rows as zero production or sum these years as complete annual totals without resolving coverage.
- The retail CSV has 257 West Bengal Rice observations in 2015, 365/366 in each full calendar year 2016–2022, and 307 in 2023 through its 2023-11-03 endpoint; there are no null Rice prices in this state series. Calendar-year counts document source observations only. A crop-year/season-to-calendar-date alignment rule is still needed before analysis.
- Open checks: price units and terms still need verification. The commodity probes establish that both Rice and Wheat are present and have long apparent histories, but not usable 2015–2023 overlap, stable market-level coverage, duplicates, null rates, revisions, or whether the large totals are stable/paginable. Filter by a specific market/state and date range before ingestion planning.

### DoCA consumer-price source investigation

- On 2026-11-28, the official DoCA Price Monitoring Division page described daily retail and wholesale prices for 41 essential commodities collected from 579 reporting centers. This establishes the stated program scope, not the availability of a downloadable historical center-level extract.
- The official PMS report menu was reachable and exposed report options (price, average/month-end, variation) plus a CAPTCHA. Direct requests to the linked daily-price and daily-summary pages timed out in the web access environment; no actual consumer-price record was retrieved.
- The user reports that the report can only be downloaded as PDF, so it is not machine-readable at download time.
- A one-page PDF sample was present at `data/raw/feasibility/consumer-sample` (reported date shown as `12/11/2026`). On macOS, built-in PDFKit extracted 9,414 characters into the ignored `consumer-sample.txt`; no OCR was needed. The PDF contains all-India average, maximum, minimum, and modal price rows plus state-level rows across 41 commodity columns. It does not expose reporting-center rows in this sample. Extracted layout puts wrapped column labels and values into flattened text, and the unit heading extracts as `₹₹/Kg`; visual validation and reliable table-to-column alignment are still required.
- Status: one-date, state/all-India sample retrieval and text extraction confirmed; reporting-center availability, historical span, exact units, terms, and repeatable structured extraction remain unverified. The date format is recorded as displayed and not normalized yet.
- Bulk-download alternative identified: CEDA's Daily Food Prices tool says users can download underlying raw data at commodity-centre-zone grain. CEDA documents centre-level daily data from 2009 through September 2023 and state/national daily data from 2014 onward, with reporting changes beginning September 2023. The CEDA download host `dca.ceda.ashoka.edu.in` was unreachable from the user's network on 2026-11-28; the current download interface and terms therefore remain uninspected. Its Data Portal API page advertises API access for Agmarknet only, so do not assume a consumer-price API exists. This remains a promising no-per-day-download candidate if access can be restored, but provenance, licensing/attribution, units, transformations, and a sample download need validation.
- Bulk state-level alternative verified through CKAN: on 2026-11-28 the user successfully called `status_show`, `resource_show`, and `datastore_search` at the India Data Portal CKAN host. `status_show` identified CKAN 2.11.4 with the DataStore extension. The resource is `Daily Retail Prices Of Essential Commodities`, resource ID `45f8c494-03d2-46b5-aa1a-a5e3656c3da6`, CSV, DataStore active, file size 94,120,926 bytes (~89.7 MiB), reported DataStore total 1,901,416 rows.
- Observed sample schema: `date`, `state_name`, `state_code`, `commodity`, `price`; the API reports price units `Rs/Kg`. The five-row sample is dated 2015-01-01 for Rice in several states, and one of those five price values is null. This is state grain (not center grain), and is a secondary republication rather than the DoCA host.
- The user downloaded the single CSV to ignored path `data/raw/feasibility/doca-state-prices.csv` and profiled it: 1,901,416 rows; 2015-01-01 through 2023-11-03; 3,135 distinct dates; 34 states/UTs; 22 commodities. There are 75,288 null/blank prices (3.96%). No duplicate keys were found for `(date, state_code, commodity)`.
- Missing prices are uneven by commodity: Groundnut Oil 18,026/86,428; Palm Oil 15,903/86,428; Soya Oil 10,939/86,428; Wheat 8,472/86,428. Rice has 94/86,428 missing. Missingness by year ranged from 4,268 in 2023 to 10,291 in 2018; these are counts, not adjusted rates.
- State missingness is also uneven: Mizoram 22.71%, Arunachal Pradesh 19.83%, Tripura 17.49%, and Manipur 16.71% are highest. These likely reflect reporting/availability patterns and need source-methodology review before modeling; do not impute them silently. At the other end, Madhya Pradesh had 1 missing value in 68,860 rows.
- Highest monthly missing counts were July 2018 (1,180/20,394; 5.79%), December 2020 (999/20,174; 4.95%), September 2016 (997/17,798; 5.60%), and November 2015 (986/14,542; 6.78%). These counts do not yet identify whether missingness clusters by particular state/commodity combinations within those months.
- The resource page lists an Open Data Commons Attribution license, but `resource_show` returned no `license_title` or `license_url`. The DoCA [official privacy/disclaimer page](https://fcainfoweb.nic.in/Disclaimer.aspx) says reported data is for monitoring and not commercial use, and that material reproduction requires permission with acknowledgement. This creates a terms conflict/uncertainty for a public project: the mirror's ODC-BY label does not itself establish that upstream DoCA granted those rights. Do not redistribute the CSV or publish derived outputs from it until provenance and applicable reuse permission are reconciled. Other open checks: source transformations, update cadence, commodity/state history gaps, and outliers. This state-grain source may support state-level joins if approved; it does not provide center-level variation.

### APY crop production candidate

- The official DES [APY query report](https://www.data.desagri.gov.in/website/apy-query-report-crop-season-web) supports state, district, crop, season, year range, contribution type, and report format selection. Its live form could not be fetched by the web access tool, and no sample has yet been retrieved.
- The official OGD catalog describes district × crop × season × year coverage with area in hectares and production in tonnes and links to an annual resource updated October 2024. The OGD page's live resource view has been inconsistent in the web access environment, so retrieve actual rows and latest year before relying on it.
- A secondary CKAN resource is listed by India Data Portal as `Crop Wise Area Production Yield`, with 1997–2023 coverage, 34 states/UTs, 740 districts, annual frequency, 53.6 MiB CSV, and area, production, and yield fields. It lists an Open Data Commons Attribution license and warns that crop names may be mapped to crop codes. This is a candidate for a bulk sample, not yet validated against official DES. Its package name is `area-production-yield-apy`; resolve the resource ID dynamically via CKAN `package_show`, then inspect `resource_show` and `datastore_search` as described below.
- On 2026-11-28, the user successfully called `package_show` and `datastore_search`. The package license is Open Data Commons Attribution License; resource ID returned was `f980409d-49a2-42ae-9eb0-182365005c04`; API reported 455,359 rows.
- Sample fields: `year`, `state_name`, `state_code`, `district_name`, `district_code`, `crop_name`, `crop_code`, `crop_type`, `season`, `area`, `area_unit`, `production`, `production_unit`, `yield`, `yield_unit`. The first records were from Andhra Pradesh, Ananthapuramu, Kharif 1997-1998. Area is Hectare, production Tonnes, yield Tonnes/Hectare.
- Preserve codes: sample crop codes are returned as strings like `202.0`; retain the original representation and create a separate audited crosswalk if normalization is needed. The sample alone does not establish latest year, missingness, duplicate keys, or whether `Total` season rows duplicate seasonal data.
- Next checks: query latest years and seasons, inspect nulls/duplicate keys and crop code mappings, compare selected rows with the official DES query output, and record attribution. The mirror metadata reports 1997–2023, 34 states/UTs, 740 districts, and 53.6 MiB; confirm actual rows rather than relying solely on those metadata fields.
- The same CKAN package also contains a second resource, `Crop-wise Area, Production & Yield (UPAG)`, ID `6f70d961-3a4f-4caa-b08f-f72f708791e1`, DataStore active, 16.9 MiB, last modified 2026-10-12. The API reports 156,189 rows. Fields include year, state/district names and codes, season, crop category/name/code, area, production, and yield. Units are exposed in field metadata: Hectares, Tonnes, and Kg per Hectare. One sample record has a null crop code (`Other Pulses`); determine how common this is and whether a stable name-based mapping exists.
- The UPAG first-page sample and full CSV start at 2013-2014; a descending API query returned records for 2024-2025. Filtering `season=Total` returned zero rows, so no explicit Total-season subtotal was found. The full file has no duplicate keys at the proposed grain. Compare it with the legacy APY resource for source revision history before choosing.
- The user downloaded and profiled the full UPAG CSV: 156,189 rows, 2013-2014 through 2024-2025, 34 states/UTs, 751 state-district combinations, and 30 crop name/code combinations. There are zero duplicate keys at `(year, state_code, district_code, season, crop_code-or-name)`.
- Missing values: 9,344 crop codes (all are `Other Pulses`), 1,114 production values, 1,126 yield values, and 10 area values. This is 5.98% missing crop codes, 0.71% missing production, 0.72% missing yield, and 0.006% missing area. Keep missing values explicit; do not silently impute.
- Rice has 48/12,974 missing production and yield values each; Wheat has 11/6,321 each. The largest annual count is 2019-2020 (198 production/yield gaps); 2018-2019 has 181. Rice and Wheat are relatively complete candidate crops, subject to a documented missingness policy.
- The observed season categories are Kharif, Rabi, and Summer; the `Total` filter returned no records. Exact normalized commodity names shared with the state-level consumer-price CSV are Rice and Wheat. Mandi availability for those commodities and code/variety alignment still need confirmation. This makes Rice or Wheat plausible pilot candidates, subject to complete joins and reuse terms.
- CKAN API commands used successfully:

```zsh
export IDP_BASE='https://ckandev.indiadataportal.com'
export IDP_RESOURCE_ID='45f8c494-03d2-46b5-aa1a-a5e3656c3da6'
curl --fail --silent --show-error "$IDP_BASE/api/3/action/status_show" | python3 -m json.tool
curl --fail --silent --show-error --get \
  "$IDP_BASE/api/3/action/resource_show" \
  --data-urlencode "id=${IDP_RESOURCE_ID}" \
  --output data/raw/feasibility/idp-consumer-resource.json
curl --fail --silent --show-error --get \
  "$IDP_BASE/api/3/action/datastore_search" \
  --data-urlencode "resource_id=${IDP_RESOURCE_ID}" \
  --data-urlencode 'limit=5' | python3 -m json.tool
```

For the API semantics, see [CKAN API docs](https://docs.ckan.org/en/2.11/api/index.html) and [CKAN DataStore docs](https://docs.ckan.org/en/2.11/maintaining/datastore.html). The `ckanapi` README describes a client for CKAN Action API calls; it does not guarantee a particular host exposes that API.

```zsh
export IDP_BASE='https://ckandev.indiadataportal.com'
export IDP_RESOURCE_ID='45f8c494-03d2-46b5-aa1a-a5e3656c3da6'
curl --fail --silent --show-error "$IDP_BASE/api/3/action/status_show" | python3 -m json.tool
curl --fail --silent --show-error --get \
  "$IDP_BASE/api/3/action/resource_show" \
  --data-urlencode "id=${IDP_RESOURCE_ID}" \
  --output data/raw/feasibility/idp-consumer-resource.json
python3 - <<'PY'
import json
from pathlib import Path
response = json.loads(Path('data/raw/feasibility/idp-consumer-resource.json').read_text())
print('success:', response.get('success'))
resource = response.get('result', {})
for key in ('name', 'format', 'url', 'datastore_active', 'size', 'last_modified'):
    print(f'{key}: {resource.get(key)}')
PY
```

If `success` is true and `datastore_active` is true, query a few rows with `datastore_search`; if it is a file resource, use the `url` returned by `resource_show` to download the CSV once. Do not assume the API is enabled until this probe succeeds. The `ckanapi` README describes a client library/CLI for CKAN Action API calls; it does not guarantee a particular host exposes that API.
- References: [DoCA Price Monitoring Division](https://consumeraffairs.gov.in/pages/price-monitoring-division), [PMS report menu](https://fcainfoweb.nic.in/reports/report_menu_web.aspx), [daily prices](https://fcainfoweb.nic.in/Reports/DB/Dailyprices.aspx), [daily summary](https://fcainfoweb.nic.in/Reports/DB/DailySummary.aspx).

## Interim assessment (2026-11-28)

**Decision: keep the feasibility gate open; do not start production ingestion or modeling yet.**

The West Bengal Rice candidate has meaningful annual APY coverage (2013-2014 through 2024-2025), daily state-level consumer-price coverage (2015-01-02 through 2023-11-03), and a complete daily NASA POWER point series near Hooghly headquarters (2019-01-01 through 2023-12-31). These records establish overlapping periods at state/year and point/day grains. They do not establish a valid join between district production, market prices, state consumer prices, and point weather.

The candidate is not ready for an analytical pipeline because (1) UPAg Rice has no Rabi rows in 2023-2024 and 2024-2025, which must remain missing rather than be interpreted as zero; (2) the DoCA mirror's ODC-BY metadata conflicts with the official DoCA disclaimer, so reuse and redistribution permission need resolution; and (3) neither the OGD probes nor the timed-out CEDA request has yet produced a reliable historical Rice mandi slice with confirmed price units and stable geography. NASA POWER's terms are documented, but its Hooghly HQ point must be labeled as a point estimate and not represented as a district average.

### Remaining gate actions

1. Resolve whether the DoCA mirror can be used and what outputs may be published; record the decision and supporting terms.
2. Obtain a bounded, reproducible historical mandi-price extract for Rice in West Bengal, with returned dates, fields, units, and market/district identifiers. Treat timeouts as access failures, not evidence that observations are absent.
3. Compare the mandi geography to the APY district geography and state-level retail grain. Document any unmatched geography and keep source grains separate where they cannot be aligned.
4. Decide whether the pilot is a state-level descriptive data-quality/coverage observatory or whether a defensible market-to-district analysis is feasible. Keep price series distinct and make no causal or margin claims.
5. Once those points are resolved, write the gate decision, then create a GitHub issue for the first implementation. No remote is currently configured, so code work remains issue-gated under `AGENTS.md`.

## Required evidence to pass

For each of the four core categories (APY, mandi, consumer prices, weather), record:

- Successful retrieval of actual source records with URL/request, retrieval timestamp, and permitted access terms.
- Schema, units, temporal coverage, spatial coverage, update cadence, and record count.
- Missingness, duplicates, key stability, and any source revisions or data-quality warnings.
- At least one commodity and compatible geographic/temporal aggregation that can be compared across crop production, mandi, consumer-price, and weather sources.
- Enough observed historical overlap to support a defensible retrospective analysis. If history is only available from the date of collection, state that and defer forecasting until history accumulates.

No synthetic or fabricated records may be used to pass the gate. If a core source cannot be accessed under documented terms, pause and return to planning before choosing a substitute.

## Gate outcome template

| Source | Retrieved? | Terms documented? | Date range | Geography/grain | Rows | Missingness/quality | Joinable fields | Decision |
|---|---|---|---|---|---:|---|---|---|
| Official DES APY | Pending | Pending | Pending | Pending | Pending | Pending | Pending | Pending |
| Agmarknet | Yes (2026-11-28) | Pending | Rice: 12/03/2001–27/11/2026; Wheat: 10/01/2001–27/11/2026 (sorted five-row endpoint samples) | Daily market × commodity/variety | Rice total 1,888,430; Wheat total 3,561,502 | Sample access and commodity filters confirmed; coverage continuity and quality checks pending | State, district, market, commodity/code, variety, date; price unit pending | Candidate crop availability confirmed; filtered period/geography and terms pending |
| India Data Portal APY mirror | Yes (CKAN API, 2026-11-28) | ODC-BY listed | Sample 1997-1998; metadata reports 1997–2023 | Annual district × crop × season | 5 sampled; total reported 455,359 | Sample fields/units present; full missingness, duplicate and Total-season checks pending | District/crop code, year, season; grain join pending | Sample access confirmed; coverage and official-source comparison pending |
| India Data Portal UPAg APY resource | Yes (CKAN API and CSV, 2026-11-28) | ODC-BY package metadata | 2013-2014 to 2024-2025 | Annual district × crop × season | 156,189 | No duplicate keys; 5.98% crop codes missing (all Other Pulses), 0.71% production and 0.72% yield missing; Rice and Wheat missing production/yield: 48/12,974 and 11/6,321 | Year, state/district and crop codes, season; units Hectares/Tonnes/Kg per Hectare | Strong APY candidate; lineage/revision comparison and pilot missingness policy pending |
| DoCA consumer prices | Yes (PDF, 2026-11-28) | Pending | One report date shown as 12/11/2026 | State and all-India summaries in sample PDF | One page; 41 commodity columns; data-row count pending | Text extraction succeeds; column alignment/unit need visual validation | State and commodity labels; no center rows in sample; date interpretation pending | PDF usable for investigation; history/terms/structured extraction pending |
| India Data Portal DoCA mirror | Yes (CKAN API and CSV, 2026-11-28) | Page lists ODC-By; upstream terms reconciliation pending | 2015-01-01 to 2023-11-03 | Daily state × commodity | 1,901,416 | 75,288 null prices (3.96%); no duplicate `(date,state,commodity)` keys | Date, state/code, commodity, price (`Rs/Kg`) | Bulk file profiled; secondary provenance/terms and source-quality checks pending |
| NASA POWER weather | Yes (2026-11-28) | Documented: registry states no restrictions and lists CC BY 4.0; citation requested | 2019-01-01 to 2023-12-31 | Daily, point near Hooghly HQ (22.917, 88.4); Delhi point also probed | 1,826 dates × 2 parameters at each point | No absent dates, nulls, or fill values at either point; ranges profiled | Date/coordinate; HQ point is not a district-wide aggregate | Access/terms documented; record attribution and assess spatial representativeness before analysis |

## Recheck commands

Run these from a network-enabled environment when available. These are access probes only; they do not write project data.

```bash
python - <<'PY'
from urllib.request import urlopen

url = (
    "https://power.larc.nasa.gov/api/temporal/daily/point"
    "?parameters=PRECTOTCORR,T2M&community=AG"
    "&longitude=77.2&latitude=28.6&start=20230101&end=20230103&format=JSON"
)
with urlopen(url, timeout=30) as response:
    print(response.status, response.headers.get("content-type"))
    print(response.read(1000).decode("utf-8", errors="replace"))
PY
```

The NASA request above is only a weather connectivity probe. It does not pass the complete gate.

## End-to-end feasibility sequence

Run these probes from a network-enabled terminal. Keep sample files under the ignored `data/raw/feasibility/` directory; do not commit them. Record the retrieval date, resource page, API request, terms page, row count, fields, and errors. Start with a small sample, then test coverage after access and terms are understood.

### 1. Weather history and metadata

The point API returns daily JSON or CSV. NASA documents daily coverage from 1981 to near real time, and the API defaults to Local Solar Time; specify the time standard explicitly. See the [NASA POWER Daily API documentation](https://power.larc.nasa.gov/docs/services/api/temporal/daily/).

After choosing a candidate district/market coordinate and time window from the market sample, rerun the request for a longer period. A single point is not district-wide station data. Capture response metadata (source, units, fill value, time standard) and check missing/fill values.

### 2. Mandi prices (OGD India)

The [Variety-wise Daily Market Prices resource](https://data.gov.in/resource/variety-wise-daily-market-prices-data-commodity) is updated daily and lists state, district, market, commodity, and variety. On its page, open **Data API** and copy the resource identifier shown in the API request. Use the portal's [API details page](https://www.data.gov.in/apis/940af02e-d15e-4ed4-8d01-afd57d81ed2b) to generate an OGD API key. Keep the key out of command history and Git.

In zsh, enter the key without echoing it, set the resource ID copied from the official API panel, then fetch five records:

```zsh
read -s "OGD_API_KEY?Paste your data.gov.in API key: "
echo
export OGD_API_KEY
export OGD_MANDI_RESOURCE_ID='paste-resource-id-here'
mkdir -p data/raw/feasibility
curl --fail --silent --show-error --get \
  "https://api.data.gov.in/resource/${OGD_MANDI_RESOURCE_ID}" \
  --data-urlencode "api-key=${OGD_API_KEY}" \
  --data-urlencode 'format=json' \
  --data-urlencode 'limit=5' \
  --output data/raw/feasibility/mandi-sample.json
python3 -m json.tool data/raw/feasibility/mandi-sample.json | head -100
```

If the API panel provides a different base URL or parameters, follow that official request exactly and record it. Confirm whether dates, min/max/modal price, arrivals, units, and revisions are included; do not assume fields from another Agmarknet feed.

### 3. Crop production (OGD India / DES)

Open the [district-wise season-wise crop production resource](https://data.gov.in/resource/district-wise-season-wise-crop-production-statistics-1997) and inspect its **Data API** request. The catalog describes district/crop/season/year coverage and area/production, but update coverage may lag the DES query service. Fetch a small API sample using the same key, substituting the crop resource ID:

```zsh
export OGD_APY_RESOURCE_ID='paste-resource-id-from-the-official-api-panel'
curl --fail --silent --show-error --get \
  "https://api.data.gov.in/resource/${OGD_APY_RESOURCE_ID}" \
  --data-urlencode "api-key=${OGD_API_KEY}" \
  --data-urlencode 'format=json' \
  --data-urlencode 'limit=5' \
  --output data/raw/feasibility/apy-sample.json
python3 -m json.tool data/raw/feasibility/apy-sample.json | head -100
```

Record the latest year and exact crop/season/district codes. If the API does not return records or is stale, use the DES query page listed in `DATA_SOURCES.md` as a separate candidate and document its download method and terms; do not silently combine the two sources.

If the official OGD resource is inaccessible or stale, probe the India Data Portal's secondary APY bulk resource through its CKAN API. This discovers the current resource UUID instead of hard-coding one:

```zsh
curl --fail --silent --show-error --get \
  "$IDP_BASE/api/3/action/package_show" \
  --data-urlencode 'id=area-production-yield-apy' \
  --output data/raw/feasibility/apy-package.json
python3 - <<'PY'
import json
from pathlib import Path
package = json.loads(Path('data/raw/feasibility/apy-package.json').read_text())
print('success:', package.get('success'))
for resource in package.get('result', {}).get('resources', []):
    print(resource.get('id'), resource.get('name'), resource.get('format'),
          'datastore_active=', resource.get('datastore_active'),
          'size=', resource.get('size'))
PY
```

After choosing the APY CSV resource ID printed above:

```zsh
export IDP_APY_RESOURCE_ID='paste-resource-id-from-package-show'
curl --fail --silent --show-error --get \
  "$IDP_BASE/api/3/action/datastore_search" \
  --data-urlencode "resource_id=${IDP_APY_RESOURCE_ID}" \
  --data-urlencode 'limit=5' \
  --output data/raw/feasibility/apy-idp-sample.json
python3 -m json.tool data/raw/feasibility/apy-idp-sample.json | head -160
```

This is a third-party copy attributed to DES, not direct DES output. Verify source provenance and license; inspect crop codes as well as names, and check whether a `Total` season is a precomputed subtotal before aggregating seasonal records.

### 4. Consumer prices (DoCA Price Monitoring System)

The [DoCA PMS report menu](https://fcainfoweb.nic.in/reports/report_menu_web.aspx) currently presents report choices and a CAPTCHA. In a browser, select a center-level daily price report and a small date range, solve the CAPTCHA, and download/export the result if offered. Save the sample under `data/raw/feasibility/`. If the site only permits a rendered report, record the fields and whether a lawful machine-readable download is available; do not automate CAPTCHA or scrape around access controls. The [DoCA division page](https://consumeraffairs.gov.in/pages/price-monitoring-division) describes the daily price program but does not prove historical downloadable access.

Record whether values are retail or wholesale, commodity labels, unit, center and geography identifiers, date, missing reporting days, provisional notes, and the accessible historical span. If no center-level historical extract is available, mark that source as an unresolved blocker and return to planning before substituting another dataset.

### 5. Profile and make the join decision

For each actual sample, fill the outcome table above. Choose a candidate commodity appearing in all three economic sources, map crop districts, mandi markets, and consumer reporting centers explicitly, and document the spatial/temporal aggregation needed before joining weather. Report unmatched labels/geographies and the overlap period. Passing the gate requires documented source terms and enough observed overlap for the proposed retrospective analysis; three weather days or current-only market prices are connectivity evidence, not analytical readiness.

When finished, remove local secrets from the shell (`unset OGD_API_KEY`) and keep downloaded raw files ignored by Git. Do not add ingestion, modeling, or dashboard code until the written gate outcome is reviewed in planning.
