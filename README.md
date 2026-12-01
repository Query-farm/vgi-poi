<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Read & Write Excel Workbooks (Formulas, Types) in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-poi/actions/workflows/test.yml"><img src="https://github.com/Query-farm/vgi-poi/actions/workflows/test.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-poi/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-poi?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/poi/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-poi</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that brings [Apache POI](https://poi.apache.org/)
into DuckDB/SQL: **read** rich Excel data (every cell's value, type, and formula,
across multiple sheets, for both `.xls` and `.xlsx`) and **write** a query result
back out as an `.xlsx` workbook BLOB — all as SQL table and scalar functions.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/poi/">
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

ATTACH 'excel' AS excel (
  TYPE vgi,
  LOCATION 'oci://ghcr.io/query-farm/vgi-poi:0.5.0'
);

-- Export a query result to an .xlsx workbook BLOB and confirm bytes were
-- produced.
SELECT octet_length(xlsx) > 0 AS produced
FROM excel.main.write_xlsx(
  (SELECT 1 AS id, 'Ada' AS name),
  sheet_name := 'People'
);

-- Round-trip: detect that the written bytes are an .xlsx workbook.
SELECT excel.main.detect_excel(xlsx) AS fmt
FROM excel.main.write_xlsx((SELECT 1 AS id, 'Ada' AS name));

-- Export a query result to an .xlsx workbook BLOB on a named sheet and size
-- the bytes.
SELECT octet_length(xlsx) AS bytes
FROM excel.main.write_xlsx(
  (SELECT 1 AS id, 'Ada' AS name),
  sheet_name := 'People'
);
```

## Documentation

- **[Orchard: Read & Write Excel Workbooks (Formulas, Types)](https://query.farm/products/orchard/connectors/poi/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/poi/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make test        # JUnit (./gradlew test) + SQL E2E
make test-unit   # JUnit only
make test-sql    # fat JAR + regenerate fixtures + haybarn-unittest over test/sql/*
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
