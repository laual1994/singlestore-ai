<h1 align="center">Singlestore AI - Unified SQL Database Engine for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat" alt="Version 2026"></p>
​
<p align="center"><i>Singlestore AI, vector search database, hybrid SQL queries, Windows data platform</i></p>

<p align="center"><img src="./assets/cover.png" alt="Singlestore AI on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Install on Windows 10/11</h2>

<p align="center">
  <a href="https://laual1994.github.io/singlestore-ai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A data platform lead at a small analytics consultancy, using Singlestore AI for about two years. The work is mostly hybrid retrieval: product catalogs, support tickets, and document search where vectors, joins, and keyword matching all live in the same query.

## Opening question

> Q: What does a normal day with Singlestore AI actually look like for you?

Most mornings start in the SQL editor, running hybrid queries that combine a vector similarity score with a relational filter and a full-text match in one statement. The part that still feels unusual is not stitching three systems together. It is that a single `ORDER BY` can rank on all three signals at once.

## On the workflow

> Q: How do you start a new project in Singlestore AI?

Usually with a single database and a schema that already holds the relational tables. I create the vector column with `VECTOR(768)` and load embeddings through the Pipelines feature, which pulls from an S3 bucket or a local file and writes rows straight into the table. No separate vector store to provision.

> Q: What does the middle of a working session look like?

Lots of `EXPLAIN` on hybrid queries, then tuning indexes. The vector index and the full-text index are declared on the same table, so I spend most of the session checking recall against latency. Aggregations over joined tables run in the same session, which saves the usual export-and-reimport dance.

> Q: How do you finish and hand off work?

I package the schema, index definitions, and pipeline configs as SQL scripts in the repo. The team runs those against staging. Dashboards connect over the MySQL wire protocol, so the BI folks point Power BI or Metabase at the cluster and query the same tables the app uses.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Hybrid search | worth learning early |
| Vector index | tune after real data lands |
| Pipelines | underrated for ingestion |
| Row store | best kept at defaults |
| Sharding | overrated below a few million rows |
​
## Closing question

> Q: What would you tell someone starting with Singlestore AI today?

Adopt one habit from day one: write the hybrid query first, before designing indexes. Get the vector, relational, and full-text filters working together on a small table, then add indexes and measure. People who index first tend to over-tune and then rewrite the query anyway.

## Notes

Singlestore AI is a product of SingleStore, Inc. Windows is a trademark of Microsoft Corporation. Query behavior and performance depend on your data, schema, and cluster size.

<!-- m:3a17140023 -->
