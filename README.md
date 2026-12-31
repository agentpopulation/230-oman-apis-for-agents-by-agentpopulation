<p align="center"><img src="assets/banner.svg" width="100%" alt="Oman: 237 API endpoints for AI agents. agentpopulation.com."></p>

# Oman API endpoints

**237 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Oman_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 237 rows; the `part` files hold all 237.

Selection rule: rows where `country` is `OM` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-25 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Oman_API_Endpoints_AgentPopulation_part01.csv.gz` | 237 |
| `data/Oman_API_Endpoints_AgentPopulation_Sample.csv` | 237 |
| `data/Oman_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| sdmx.marsa.gccstat.org | sdmx.marsa.gccstat.org | 237 |

## Examples

- [GCC Statistical Atlas](https://sdmx.marsa.gccstat.org/FusionRegistry/ws/public/sdmxapi/rest/data/GCCSTAT.DCD,DF_ATLAS,1.0/all/all/?format=csv&firstNObservations=1) · sdmx.marsa.gccstat.org · 2026-12-25
- [Eggs Production](https://sdmx.marsa.gccstat.org/FusionRegistry/ws/public/sdmxapi/rest/data/GCCSTAT.MOBILE,MOBILE_DF_AGR_Eggs,1.0/all/all/?format=csv&firstNObservations=1) · sdmx.marsa.gccstat.org · 2026-12-25
- [Non-citizen Male Deaths](https://sdmx.marsa.gccstat.org/FusionRegistry/ws/public/sdmxapi/rest/data/GCCSTAT.MOBILE,MOBILE_DF_DTH_NON_CITIZEN_MALE,1.0/all/all/?format=csv&firstNObservations=1) · sdmx.marsa.gccstat.org · 2026-12-25
- [Non-citizen Male Population](https://sdmx.marsa.gccstat.org/FusionRegistry/ws/public/sdmxapi/rest/data/GCCSTAT.MOBILE,MOBILE_DF_POP_NON_CITIZEN_MALE,1.0/all/all/?format=csv&firstNObservations=1) · sdmx.marsa.gccstat.org · 2026-12-25
- [Reused Water](https://sdmx.marsa.gccstat.org/FusionRegistry/ws/public/sdmxapi/rest/data/GCCSTAT.MOBILE,MOBILE_DF_WTR_REUSED_WATER,1.0/all/all/?format=csv&firstNObservations=1) · sdmx.marsa.gccstat.org · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: csv 211, xml 26.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
