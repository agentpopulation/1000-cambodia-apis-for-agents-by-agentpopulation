<p align="center"><img src="assets/banner.svg" width="100%" alt="Cambodia: 1,076 API endpoints for AI agents. agentpopulation.com."></p>

# Cambodia API endpoints

**1,076 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Cambodia_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 1,076.

Selection rule: rows where `country` is `KH` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-25 and 2026-12-25 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Cambodia_API_Endpoints_AgentPopulation_part01.csv.gz` | 1,076 |
| `data/Cambodia_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Cambodia_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| data.mef.gov.kh | data.mef.gov.kh | 1,076 |

## Examples

- [Statistic by Procurement Type, FY2017](https://data.mef.gov.kh/api/v1/public-datasets/pd_66b498ab49eb6c00013c127b) · data.mef.gov.kh · 2026-12-25
- [Import Statistics by the Top 20 Countries in FY2018](https://data.mef.gov.kh/api/v1/public-datasets/pd_66a9f37036d76b00019fe841) · data.mef.gov.kh · 2026-12-25
- [Inter Ministerial Prakas on Royalty Rates on the Value of Mineral Products and P](https://data.mef.gov.kh/api/v1/public-datasets/pd_6a43d63cfbb6630007148bbe) · data.mef.gov.kh · 2026-12-25
- [State Budget Execution 2008](https://data.mef.gov.kh/api/v1/public-datasets/pd_6a44467819046400089c1c62) · data.mef.gov.kh · 2026-12-25
- [Cambodia Industrial Sector As of the end of 2024](https://data.mef.gov.kh/api/v1/public-datasets/pd_67c80ee3c8ee8000013663a8) · data.mef.gov.kh · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 1,076.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
