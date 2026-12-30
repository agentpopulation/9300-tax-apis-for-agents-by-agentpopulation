<p align="center"><img src="assets/banner.svg" width="100%" alt="Tax districts: 9,370 API endpoints for AI agents. agentpopulation.com."></p>

# Tax districts API endpoints

**9,370 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1,574 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Tax_districts_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 9,370.

Selection rule: rows whose title contains one of these words: `tax, taxes`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Tax_districts_API_Endpoints_AgentPopulation_part01.csv.gz` | 9,370 |
| `data/Tax_districts_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Tax_districts_API_Services_AgentPopulation.csv` | 1,574 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| statutoryinstruments-api.parliament.uk | statutoryinstruments-api.parliament.uk | 373 |
| data.ssb.no | data.ssb.no | 357 |
| open.canada.ca | open.canada.ca | 337 |
| malegislature.gov | malegislature.gov | 332 |
| data.ny.gov | data.ny.gov | 165 |
| data.cityofnewyork.us | data.cityofnewyork.us | 140 |
| gis.cookcountyil.gov | gis.cookcountyil.gov | 136 |
| data.montgomerycountymd.gov | data.montgomerycountymd.gov | 134 |
| datacatalog.cookcountyil.gov | datacatalog.cookcountyil.gov | 133 |
| data.ct.gov | data.ct.gov | 130 |

## Examples

- [TIF (Tax Increment Financing) Districts](https://data.kcmo.org/resource/2ppv-ewvf.json?$limit=5) · data.kcmo.org · 2026-12-16
- [lsa tax towns](https://data.ct.gov/api/v3/views/twqg-ydix/query.xml?accessType=DOWNLOAD) · data.ct.gov · 2026-12-16
- [Tax Incentive Program Streets](https://services7.arcgis.com/LKVg1cdjyJ1xKLIY/arcgis/rest/services/BasemapFeatureService_PublicView/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · City of Niles (ArcGIS Online) · 2026-12-19
- [Tax/RevaluationReview / Effective Flood Hazard Areas](https://gisservices.chathamcountync.gov/projects/rest/services/Tax/RevaluationReview/MapServer/11/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gisservices.chathamcountync.gov · 2026-12-24
- [Intermap/Air\_Photo\_Map / Tax Lots](https://gispub.co.washington.or.us/server/rest/services/Intermap/Air_Photo_Map/MapServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gispub.co.washington.or.us · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 8,541, xml 394, csv 303, geojson 132.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
