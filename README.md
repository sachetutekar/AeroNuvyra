<div align="center">

# <img src="logo.svg" alt="AeroNuvyra logo" width="44" height="44" align="absmiddle"> AeroNuvyra
### Aviation Operations Intelligence

**A connected research cockpit for live airspace awareness, airport intelligence, airline performance and operational scenario analysis.**

[**Launch the live application**](https://aeronuvyra.onrender.com) · [Explore releases](https://github.com/sachetutekar/AeroNuvyra/releases) · [Report an issue](https://github.com/sachetutekar/AeroNuvyra/issues)

![Version](https://img.shields.io/badge/version-1.1.1-20b8a6)
![Data](https://img.shields.io/badge/data-real%20aviation-175a60)
![Python](https://img.shields.io/badge/Python-3.12-3776AB)
![Hosting](https://img.shields.io/badge/Render-free%20tier-5765d7)

Created by **Sachet Sandeep Utekar** · © 2027

</div>

> **Public project showcase.** This repository contains the original project documentation, technical report, data and visual evidence. The application source, tests and deployment configuration are maintained separately in a private repository. Historical implementation and development descriptions below provide technical context; they are not runnable from this public repository.

[**Live application**](https://aeronuvyra.onrender.com/) · [**Technical documentation**](Technical-Documentation.pdf) · [**Public datasets**](DATASETS.md) · [**Dashboard preview**](Dashboard.jpg)



---

## The challenge

Aviation information lives across separate systems: transponder receivers report aircraft positions, weather stations describe current conditions, FAA notices describe U.S. airspace constraints, and government datasets describe historical airline performance. AeroNuvyra brings these complementary sources together in a single, interactive research workspace with clear timestamps, provenance, and coverage limitations.

The project asks a practical question: **what is happening in the airspace now, what do official records reveal about network performance, and how can changing demand and capacity affect an illustrative operational queue?**

| 🌐 | ✈️ | 📊 | ◷ |
| :---: | :---: | :---: | :---: |
| **3,955** | **30 sec** | **2,433,662** | **4 months** |
| Airport reference entries | Active flight tracker polling interval | Official BTS flight records | July–October 2026 |

## Explore the cockpit

| Workspace | Capabilities |
| --- | --- |
| **Control room** | Map-centered regional activity, aircraft count, altitude distribution, airport weather category, U.S. FAA advisory feed and evidence brief. |
| **Airspace explorer** | Interactive pan and zoom, 40/80/120/200 NM regional coverage queries, selectable reported aircraft, speed, heading and altitude, CSV export. |
| **Live Flight Tracker** | Look up an airline-style ADS-B callsign directly, choose an actual live example or follow a selected regional report, view evolving observed positions on an interactive map, inspect timestamped telemetry, pause/resume and export an observation log. |
| **Airport intelligence** | Search worldwide scheduled-service airports, review raw METAR weather observations, inspect U.S. FAA advisories and maintain a local airport watchlist. |
| **Network performance** | Filter official domestic airline performance by month, reporting carrier and origin airport; inspect on-time arrival share, cancellations, delay and export aggregates. |
| **Operations planner** | Simulate an hourly demand/capacity queue, change assumptions and capture research follow-ups in a local task board. |
| **Data & methodology** | Review source attribution, observation times, availability states, metric definitions and limitations. |

## Try a real-world example: New York JFK

Open [AeroNuvyra](https://aeronuvyra.onrender.com). No account or API key is required.

1. In the **Control room**, change the focus airport to **JFK — John F. Kennedy International Airport**. Review the latest available reported aircraft, airport weather and FAA advisories.
2. Open **Airspace explorer**, select a currently reported airborne aircraft, and press **Track selected flight**. Alternatively, open **Live Flight Tracker** and press **Use live example**. The app selects a currently reported airline-style callsign from the focus-airport feed rather than inventing a demo flight.
3. The tracker requests the latest matching callsign position directly from the ADS-B provider. Leave the tracker visible for one or two minutes: a new lookup is attempted every 30 seconds, and distinct, sufficiently fresh observations extend the session trail. Reported altitude, ground speed, track, position age and time remain visible. Pause/resume, focus the map or export the observation CSV.
4. Switch to **Network performance** and select **October 2026** with **JFK** as your origin airport. The official BTS cohort has **8,457 reported scheduled flights** departing JFK, with **28 cancellations**, **8,417 measured arrivals**, and **1,294 arrivals delayed by 15 or more minutes**. On-time arrival share is **84.6%**, using the measured-arrivals denominator. The regional live position feed and historical cohort have different scopes.
5. In **Operations planner**, test an illustrative assumption of **40 arrivals/hour**, **35 completed/hour**, an initial backlog of **10**, and a **6-hour** horizon. The model calculates **210 completions** and a remaining **40-flight queue**. This is a mathematical scenario, not JFK's actual capacity or a dispatch recommendation.

For manual tracking, enter a currently reported **ADS-B callsign** in the form (format example: `DAL123`). A ticket flight number may differ from the actual transponder callsign, and an aircraft may be inactive or outside receiver coverage. A past example is not guaranteed to be trackable today.

## Live tracking: how it works

- **Direct lookup:** the server requests the provider's callsign endpoint, normalizes matching airline-style position reports, and retains only valid geographic positions with sufficiently recent reported position ages.
- **Automatic refresh:** 30-second polling during a visible, active 10-minute session. Use Resume for an additional session; sessions pause if the tab is hidden or the user navigates away. Regional feeds keep their separate automatic cache (180 seconds for traffic and weather; 120 seconds for FAA). The global Refresh feeds button explicitly requests a new provider fetch when the shared cooldown has elapsed (30 seconds for regional traffic, 60 seconds for weather and FAA). A visible status line distinguishes new fetches, recent cached responses and unavailable feeds, and shows the last dashboard check time. Provider observation times remain separate and may be unchanged even after a successful request.
- **Truthful telemetry:** position timestamp is derived from the provider's snapshot time minus its reported position age. A shared 30-second cache and UTC timestamps make observation age transparent. A successful response may contain no matching aircraft.
- **Observed trails, not invented trajectories:** only newer, timestamped observations from the same reported aircraft extend a trail; ambiguous matches require user selection. Dashed lines connect samples for visual context, not a reconstructed path, and gaps longer than two minutes are not joined.
- **Explicit availability:** fresh, stale, paused, unavailable and no-report states are distinct. Previous session points are retained when the provider returns no fresh position. No predicted trajectory, origin/destination, scheduled route, ETA or actual flight delay is inferred.
- **Free-tier guardrails:** shared process-local limits of 450 upstream ADS-B requests per UTC day and 12/minute, with provider throttling backoff, shared cache and bounded storage. Coverage, latency and uptime depend on the external provider and hosting service. No guaranteed continuous monitoring; no paid mapping or required subscription.

## Data and provenance

| Source | Data used | Coverage / freshness |
| --- | --- | --- |
| [adsb.lol](https://www.adsb.lol/docs/open-data/api) | ADS-B positions, altitude, ground speed, heading and vertical rate | Direct callsign lookups; regional radius queries; 30s and 180s caches respectively. Worldwide receiver coverage varies. Optional `ADSB_LOL_API_KEY`. |
| [NOAA Aviation Weather Center](https://aviationweather.gov/data/api/) | METAR airport observations | 180s cache; raw observation and report time displayed. |
| [FAA National Airspace System Status](https://nasstatus.faa.gov/) | U.S. airport advisories | 120s cache; source text and update time. |
| [OurAirports](https://ourairports.com/data/) | Scheduled-service airport reference catalog with IATA and ICAO identifiers | 3,955 entries in the December 30, 2026 local-date snapshot; public domain. |
| [US DOT Bureau of Transportation Statistics](https://www.transtats.bts.gov/TableInfo.asp?gnoyr_VQ=FGJ) | Reporting Carrier On-Time Performance, domestic nonstop flights | July, August, September and October 2026 official monthly reports; October was the latest located at build time. 2,433,662 records. |
| [Natural Earth](https://www.naturalearthdata.com/) | Simplified 1:110m country boundaries | Bundled public-domain geographic geometry. |

Current feeds are fetched on demand and refresh while the relevant workspace is active. Historical releases have a publication lag; the included data is versioned rather than represented as current-day historical statistics. Dated Detroit, NOAA and FAA observations are retained as clearly labeled stale fallback data if the corresponding feeds fail. Provider data is never fabricated, and no registration lookup is offered.

### Historical metric semantics

- **Scheduled flights:** total records in a filtered reporting-carrier cohort.
- **Cancellation rate:** cancelled / scheduled records.
- **On-time arrival share:** 1 − (arrivals delayed 15+ minutes / measured, non-diverted, non-cancelled arrivals).
- **Mean arrival delay:** signed arrival delay minutes / measured arrivals; early arrivals can be negative.
- Groups by airport refer to **origin**; arrival outcomes describe flights departing that airport.
- Monthly totals reconcile to both carrier and origin cohorts.

## Architecture

```mermaid
flowchart LR
    ADSB["adsb.lol: regional + callsign"] --> S["Source adapters"]
    NOAA["NOAA METAR"] --> S
    FAA["FAA NAS notices"] --> S
    BTS["Official BTS monthly CSV"] --> ETL["Streaming aggregation"]
    OA["OurAirports + Natural Earth"] --> ETL
    ETL --> DATA["Versioned JSON assets"]
    S --> CACHE["Validation + shared TTL cache + quota"]
    CACHE --> API["Python HTTP API"]
    DATA --> API
    API --> UI["Responsive aviation cockpit"]
    UI --> TRACK["Live tracking / observed trail"]
    UI --> MAP["Canvas airspace map"]
    UI --> ANALYTICS["Historical performance"]
    UI --> MODEL["Deterministic queue model"]
    UI --> LOCAL["Local watchlist / action board / exports"]
```

**Technology:** Python 3.12 standard library · JavaScript · HTML5 · CSS · Canvas API · JSON · GitHub Actions · Render free-tier web service.

No mandatory paid API, mapping subscription, database, cloud credentials or browser framework. The backend validates query parameters, uses fixed source endpoints, shares a provider budget and cache, and never sends server credentials to the browser.

### API reference

| HTTP GET endpoint | Output |
| --- | --- |
| `/api/health` | Deployment health and version |
| `/api/catalog` | Airport catalog and provenance |
| `/api/traffic?airport=JFK&radius=80` | Recent region-based observed flight positions |
| `/api/flight?callsign=DAL123` | Matching callsign report(s), timestamps and freshness status |
| `/api/weather?airport=JFK` | Airport METAR observations |
| `/api/faa` | U.S. NAS advisories |
| `/api/history` | Aggregated BTS monthly data |
| `/api/scenario?arrivals=40&capacity=35&backlog=10&hours=6` | Illustrative hourly queue projection |

## Project structure

```text
AeroNuvyra/
├── app.py                  # HTTP API, data adapters, caching and scenario engine
├── static/
│   ├── index.html          # Seven cockpit workspaces
│   ├── app.js              # Navigation, regional maps and analytics
│   ├── tracker.js          # Live callsign tracking and observed session trails
│   ├── style.css           # Original responsive visual design
│   └── world.json          # Simplified geographic geometry
├── data/                   # Catalog, BTS aggregates, dated fallback observations
├── scripts/prepare_data.py # Reproducible data preparation
├── tests/test_app.py       # Backend regression tests
├── .github/workflows/ci.yml
└── render.yaml             # Free-tier deployment configuration
```

## Development and validation

```bash
python -m unittest discover -s tests -v
python app.py
```

Open http://localhost:8000. Use `scripts/prepare_data.py --help` to prepare versioned datasets from official source files. GitHub Actions runs deterministic backend checks; Render follows the main branch for automatic deployment.

The test suite covers catalog coverage, BTS reconciliation, normalization, position age, exact callsign matching, stale fallback, cache reuse, provider request throttling/backoff, FAA parsing and scenario calculations.

## Attribution and intended use

ADS-B data © adsb.lol contributors, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/); exported/derived ADS-B data retain attribution and applicable licensing. OurAirports and Natural Earth source data are public domain. NOAA, FAA and BTS remain the respective data providers. No provider endorsement is implied.

**AeroNuvyra is a research, education and portfolio application, not a certified aviation system.** It is not intended for flight navigation, separation, dispatch, air traffic control, actual capacity determination, weather safety decisions or other operational use. It does not integrate flight schedules, bookings, crew, maintenance or real aircraft-control systems. Watchlists and action boards are browser-local; trail observations are session-local until exported.

---

<div align="center">

**AeroNuvyra — Aviation Operations Intelligence**  
Designed and maintained by **Sachet Sandeep Utekar**.

[Live application](https://aeronuvyra.onrender.com) · [GitHub repository](https://github.com/sachetutekar/AeroNuvyra)

</div>


### Source access

The original implementation is maintained privately by Sachet Sandeep Utekar. The public documentation, data, architecture and live demo are available for evaluation. Original application source is not licensed for redistribution by this showcase. Third-party data and other material remain governed by their own applicable licenses.
