# Candidate data sources

The sources below are candidates, not yet approved inputs. A source is approved only after sample retrieval, terms review, schema profiling, and a documented coverage assessment.

| Category | Candidate source | Expected grain | Known questions/limits |
|---|---|---|---|
| Crop area, production, yield | Directorate of Economics & Statistics / UPAg; India Data Portal mirror as a fallback candidate | State or district × crop × season × year | Verify latest obtainable year, crop codes, administrative boundary changes, source lineage, and access requirements. The OGD catalog, mirror, and current DES query service differ in their update coverage. |
| Mandi prices and arrivals | Agmarknet via OGD; CEDA Agmarknet API as a documented access path | Market × commodity/variety × date | Verify usable history, market identifiers, grade/variety consistency, refresh cadence, and access terms. |
| Consumer food prices | Department of Consumer Affairs PMS; CEDA Daily Food Prices as a bulk-download candidate derived from DoCA data | Reporting center × commodity × date historically; state/national × commodity × date in newer reporting | Direct DoCA reports are PDF. Verify CEDA download access, terms/attribution, exact source transformations, units, center history endpoint, and current state-level history before approval. |
| Historical weather | NASA POWER Daily API | Coordinate/grid point × day × parameter | Coarse gridded estimates are contextual weather features, not farm-station observations. Record parameter, units, time standard, and coordinate mapping. |
| Soil nutrients (optional) | Soil Health Card portal / documented public extracts | Soil sample or district aggregate × survey cycle | Verify underlying access and reuse terms, spatial precision, sample representativeness, and whether coordinates are suitable for regional aggregation. |
| Cultivation cost (optional) | DES cost-of-cultivation reports | Crop × state × year | Verify latest available period and which cost definition is reported. Do not treat state estimates as farm-level costs. |

## Known catalog references

- [DES crop area/production/yield query](https://www.data.desagri.gov.in/website/apy-query-report-crop-season-web)
- [OGD district crop production catalog](https://www.data.gov.in/catalog/district-wise-season-wise-crop-production-statistics-0)
- [India Data Portal APY mirror](https://ckandev.indiadataportal.com/dataset/area-production-yield-apy/resource/f980409d-49a2-42ae-9eb0-182365005c04)
- [India Data Portal UPAg APY resource](https://ckandev.indiadataportal.com/dataset/area-production-yield-apy/resource/6f70d961-3a4f-4caa-b08f-f72f708791e1)
- [OGD daily mandi prices](https://data.gov.in/resource/variety-wise-daily-market-prices-data-commodity)
- [CEDA Agmarknet API documentation](https://api.ceda.ashoka.edu.in/documentation/)
- [Department of Consumer Affairs price monitoring](https://consumeraffairs.gov.in/pages/price-monitoring-division)
- [DoCA Price Monitoring System disclaimer](https://fcainfoweb.nic.in/Disclaimer.aspx) (terms need reconciliation with mirror license metadata)
- [CEDA Daily Food Prices data tool](https://dca.ceda.ashoka.edu.in/)
- [CEDA Daily Food Prices coverage and methodology](https://ceda.ashoka.edu.in/data-portal/)
- [India Data Portal bulk DoCA price resource (secondary copy)](https://ckandev.indiadataportal.com/dataset/price-monitoring/resource/45f8c494-03d2-46b5-aa1a-a5e3656c3da6)
- [NASA POWER daily API](https://power.larc.nasa.gov/docs/services/api/temporal/daily/)
- [DES cultivation-cost data](https://desagri.gov.in/document-report/cost-of-cultivation-production-related-data/)

## Join and interpretation rules

- Preserve source commodity names and codes; add explicit crosswalks rather than silently normalizing away varieties.
- Keep the original geography and reporting grain. Any district/market/center mapping must be versioned and auditable.
- Do not equate mandi modal prices with farmgate prices or consumer prices.
- Do not infer intermediary margins by subtracting prices from different markets, dates, grades, or units.
- Do not present correlations or predictive signals as causal effects.
