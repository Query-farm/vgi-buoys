<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-buoys</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-buoys/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-buoys/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-buoys/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-buoys?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/buoys/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-buoys</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Read NOAA NDBC buoy and coastal-station observations from SQL, with no API key required.
Discover stations, inspect the latest network observations, and query recent station
histories; fixed, moored and drifting standard-meteorological layouts are supported.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/buoys/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'buoys' AS buoys (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-buoys'
);

-- Discover stations with meteorological data
SELECT station_id, name, latitude, longitude
FROM buoys.main.stations()
WHERE has_met
ORDER BY station_id
LIMIT 20;

-- List directory stations flagged has_met that have no row in the latest
-- observations file, with owner and station type
SELECT s.station_id, s.name, s.owner, s.station_type
FROM buoys.main.stations AS s ANTI
JOIN buoys.main.latest_observations() AS o USING (station_id)
WHERE s.has_met
ORDER BY s.station_id;

-- Find the largest reported seas and their wave periods
SELECT station_id, time, wave_height_m, dominant_period_s
FROM buoys.main.latest_observations()
WHERE wave_height_m IS NOT NULL
ORDER BY wave_height_m DESC, station_id
LIMIT 10;
```

## Documentation

- **[Orchard: vgi-buoys](https://query.farm/products/orchard/connectors/buoys/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/buoys/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
