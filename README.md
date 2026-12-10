# EKZ (Elektrizitätswerke des Kantons Zürich)

[![VSE 1.0.0](https://img.shields.io/endpoint?url=https%3A%2F%2Fdata.strompreise-schweiz.ch%2Fekz%2Fbadges%2Fvse-1.0.0.json)](data/checks.json)
[![VSE 1.0.1](https://img.shields.io/endpoint?url=https%3A%2F%2Fdata.strompreise-schweiz.ch%2Fekz%2Fbadges%2Fvse-1.0.1.json)](data/checks.json)

The badges show whether the yearly tariff file the utility publishes follows the
[OpenAPI definitions of the VSE](https://github.com/Strompreise-Schweiz/tariff-core/tree/main/schemas/vse). Details in [`data/checks.json`](data/checks.json).

Tariff data of EKZ (Elektrizitätswerke des Kantons Zürich), published by the
[Strompreise Schweiz](https://github.com/Strompreise-Schweiz) initiative. All logic lives in
[`tariff-core`](https://github.com/Strompreise-Schweiz/tariff-core); this repo holds configuration,
corrections and data.

Everything is listed in `https://data.strompreise-schweiz.ch/ekz/index.json`.

## Where what is

| Folder | Holds | Changed by |
|---|---|---|
| [`config/source.json`](config/source.json) | where the data comes from | a person |
| `curation/<year>.json` | corrections and customer groups, each with a reason | a person |
| `data/sources/` | the files of EKZ, unchanged: `ekz-all.json` and in `days/` what the APIs sent | GitHub Actions |
| `data/tariffs/` | all tariffs, repaired to VSE 1.0.1 and corrected, with the day prices of the dynamic tariffs | GitHub Actions |
| [`data/checks.json`](data/checks.json) | what is wrong with all of the above | GitHub Actions |

## Customer groups

`customerGroups` in `https://data.strompreise-schweiz.ch/ekz/tariffs/<year>.json` says which tariffs
belong together. `standard` is the basic supply of a household: the electricity and grid tariff the
utility marks with `standardBasegroup`, the usual metering tariff and the regional fees. Only ids,
nothing is summed. A customer of a group pays electricity + grid + metering + every entry of its
`regionalFees` tariffs for their canton and municipality. `derived` names what was read from the names
of the tariffs.

Besides `standard`, the curation adds the dynamic tariffs: EKZ Energie Dynamisch with EKZ Netz 400D
(2026) or with one of its four clusters (2027). They are not checked against the price sheet yet.

EKZ lists two cantonal fees for Zurich: 0.16 Rp./kWh up to 500 MWh a year, and CHF 66.67 per month
above, which the groups exclude. Menzingen (ZG) has its own fee of 0.49 Rp./kWh; EKZ lists no cantonal
fee for Zug.

## Fixing the data

1. [`data/checks.json`](data/checks.json) lists what is wrong, per year. `owner` says who has to act:
   `utility` (wrong in the file of the utility), `project` (curation or configuration here) or `none`.
2. Fix it in `curation/<year>.json`, each change with a `reason`. The
   [table in tariff-core](https://github.com/Strompreise-Schweiz/tariff-core#what-a-person-does) says
   which entry fixes what.
3. Push. "Update tariffs" rebuilds `data/`. The file of the utility stays unchanged in `data/sources/`.

## Tariffs

| What | Stable URL |
|---|---|
| All tariffs of the current year | `https://data.strompreise-schweiz.ch/ekz/tariffs/current.json` |
| All tariffs of a given year | `https://data.strompreise-schweiz.ch/ekz/tariffs/<year>.json` |
| Day prices of a dynamic tariff, today and tomorrow | `https://data.strompreise-schweiz.ch/ekz/tariffs/current/<tariff>.json` |
| Day prices of a dynamic tariff, one day | `https://data.strompreise-schweiz.ch/ekz/tariffs/<year>/<tariff>/<date>.json` |

The yearly file is the VSE format (OpenAPI 1.0.1) with additional fields: `tariffs[].id`,
`customerGroups` and `_meta` (sources, repairs and corrections). For a dynamic tariff, `prices.dynamic.url` points to
its day prices. These are an addition to the yearly file: `tariffs/2026/<tariff>/` holds the days of
the tariff `<tariff>` in `tariffs/2026.json`. The dynamic tariffs of EKZ are
`electricity-ekz-energie-dynamisch`, `grid-ekz-netz-400d-…` (2026) and the four grid clusters (2027).

Timestamps are Swiss local time with an offset, for example `2026-11-02T00:00:00+01:00`.
Parse the offset and do not assume 96 intervals: a day has 92 in March and 100 in October.
Check `_meta.complete` before you use a day. The site serves the days of the current year; all years
are in git under `https://raw.githubusercontent.com/Strompreise-Schweiz/ekz/main/data/`.

EKZ also publishes `integrated_400D`, the sum of energy and grid. It is stored in `data/sources/days/`
but not published as a tariff: a program that adds energy and grid gets the same sum.

## Grid clusters from 2027

From 2027 the grid tariff 400D has four variants. A cluster is a group of transformer stations with a
similar load pattern, not a region. EKZ assigns each customer for one tariff year and shows the
assignment in myEKZ. EKZ publishes no list, so it cannot be derived from an address or municipality.
Use the customer group of your cluster.

Format details: [`SCHEMA.md`](https://github.com/Strompreise-Schweiz/tariff-core/blob/main/SCHEMA.md).

## License

See [`data/LICENSE`](data/LICENSE) for the data and [`LICENSE`](LICENSE) for the code.
