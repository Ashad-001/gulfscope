# GulfScope

**How has the Gulf changed since 1981?** Explore 45 years of NASA weather records and compare six study points across Bahrain, Riyadh, Muscat, Kuwait City, Doha and Abu Dhabi.

[**Open the live app**](https://gulfscope.vercel.app) · [Regional atlas](https://gulfscope.vercel.app/#region) · [Field Desk](https://gulfscope.vercel.app/investigate?mode=series) · [Bahrain grid cell](https://gulfscope.vercel.app/investigate?mode=native-cell)

[![GulfScope Earth Observatory opening screen](docs/images/earth.jpg)](https://gulfscope.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js-16-111827) ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6) ![React](https://img.shields.io/badge/React-19-087EA4) ![NASA](https://img.shields.io/badge/Data-NASA_POWER-0B3D91)

## A finding from Bahrain

Annual mean air temperature at the Bahrain study point rose by an estimated **0.425 °C per decade** from 1981 to 2025. The same analysis found no statistically significant precipitation trend. The estimates describe one sampled grid cell. They cannot establish what caused the changes.

[![Bahrain annual mean air temperature from 1981 to 2025 and the estimated slope of 0.4248 °C per decade](docs/images/chart.jpg)](https://gulfscope.vercel.app/investigate?mode=series)

[Read the original analysis](docs/ANALYSIS_RESULTS.md) · [Check the methods](docs/ANALYSIS_METHOD.md)

## Explore the evidence

GulfScope began as an independent NASA Space Apps 2026 project. In the Field Desk, choose a location, measurement and time period. Compare temperature, rainfall, soil moisture, humidity, wind or sunlight, then trace the result back to its NASA source.

| [Choose a location in the atlas](https://gulfscope.vercel.app/#region) | [Inspect the Bahrain MERRA-2 grid cell](https://gulfscope.vercel.app/investigate?mode=native-cell) |
| --- | --- |
| ![Regional atlas showing the Arabian Gulf](docs/images/atlas.jpg) | ![February and March 2025 temperature readings for the Bahrain grid cell](docs/images/native.jpg) |

## How it works

```mermaid
flowchart LR
    A["NASA archives"] --> B["Verify checksums and coverage"]
    B --> C["Generate local snapshots"]
    C --> D["Next.js study API"]
    C --> E["Interactive charts and maps"]
```

The build reads archived data, so the app can display its evidence without live NASA requests or credentials. React and TypeScript power the interface, with MapLibre for maps and Recharts for charts.

<details>
<summary><strong>Datasets, coverage and statistical methods</strong></summary>

| Evidence | Coverage and interpretation |
| --- | --- |
| NASA POWER meteorology (MERRA-2) | Six variables at all six points, January 1981–December 2025; 540 valid months and 45 complete years per variable and point. The underlying grid is 0.5° latitude × 0.625° longitude. |
| NASA POWER solar | 1984–2025, 1° grid. Trends spanning the 2001 GEWEX SRB–CERES transition are exploratory. |
| GPM IMERG via NASA POWER | 2001–2025; 9,131 valid UTC days, 300 complete months and 25 complete years per point. Monthly and annual precipitation totals are in mm. NASA documents a 0.1° grid. |
| NASA POWER high-resolution SMAP Level-4 | Surface and root-zone moisture, daily source from March 2015 through December 2025; 128 complete months and nine complete years (2016–2024) per variable and point. Values are descriptive satellite-constrained model estimates in m³/m³, at approximately 9 km. |
| Native Bahrain MERRA-2 pilot | February and March 2025 only, with a derived native-cell footprint and separate provenance. Comparison with POWER is a processing-consistency check, not independent station validation. |

The records are representative point or cell estimates, not national averages or neighbourhood observations. Incomplete hydrology periods are omitted. Field Desk trends require at least 20 consecutive complete annual observations and use Sen's slope, Hamed–Rao modified Mann–Kendall, Holm adjustment across the six points for the selected variable and period, and an approximate moving-block bootstrap slope interval. A trend does not establish causation.

</details>

## Run locally

Use Node.js 22 and npm.

```sh
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). For a production build, run `npm run build` followed by `npm start`. The build generates snapshots, runs the test suite and audits the POWER archive before compiling. Run `npm test` to check the tests separately.

## Documentation

- [Data sources](docs/DATA_SOURCES.md) and [scientific catalog](docs/SCIENTIFIC_CATALOG.md)
- [Hydrology source verification and limitations](docs/HYDROLOGY_INTEGRATION.md)
- [Architecture and data contract](docs/ARCHITECTURE.md)
- [Original Bahrain analysis methods](docs/ANALYSIS_METHOD.md) and [results](docs/ANALYSIS_RESULTS.md)
- [NASA source validation](docs/DATA_VALIDATION.md) and [challenge resources](docs/CHALLENGE_RESOURCE_COMPLIANCE.md)
- [Deployment checklist](docs/DEPLOYMENT_CHECKLIST.md)

## License

GulfScope’s original source code is available under the [MIT License](LICENSE).

The license covers the code only. It excludes NASA data and derived datasets, OpenStreetMap tiles, the orbital illustration, and third-party dependencies. See [Submission references](docs/SUBMISSION_REFERENCES.md) for sources and attribution. Third-party materials retain their respective terms.
