# Biodiversity Viewer Serverless

Portable, self-hostable tooling for turning GBIF occurrence data and biodiversity checklists into cloud-optimized data packages and static web viewers.

## Project Status

This repository is the early public home for a new serverless and portable generation of the Biodiversity Viewer project.

The current public Biodiversity Viewer implementation is the original **R Shiny-based v1**, available at:

- <https://uncg.org.ua/biodiversity-viewer/>

This new repository is intended to develop a separate product: a reusable data package builder and static reference viewer that can be adapted to different countries, regions, conservation checklists and interface languages.

The first demo target is **Kyiv Oblast, Ukraine**, using GBIF occurrence data and selected GBIF checklist datasets.

## What This Project Does

Biodiversity Viewer Serverless aims to make open biodiversity data easier to publish, inspect and reuse without requiring a permanent geospatial backend, database administration or expensive hosting.

The core idea is:

1. Define a territory, checklist sources and data-quality rules in a reproducible configuration.
2. Download and process relevant GBIF occurrence data.
3. Match scientific names and checklist records in an auditable way.
4. Export the result as a portable biodiversity data package.
5. Publish the package as static files.
6. Explore the package in a browser-based viewer.

The project is designed for NGOs, researchers, public institutions, educators, biodiversity data maintainers and local conservation groups that need practical access to biodiversity data but may not have resources to operate a full geospatial server stack.

## Gap Addressed

Existing biodiversity portals and services, including GBIF.org, national Living Atlas portals, EUNIS, NatureServe Explorer, Map of Life and similar systems, provide valuable access to occurrence records, species profiles, maps and conservation information. Their common interaction model is still species-centric or portal-centric: a user searches for a taxon, inspects records, downloads data or uses an API.

Biodiversity Viewer Serverless focuses on a different conservation-planning need: producing territorial outputs for an entire protected or policy-relevant species list, such as Appendix II of the Bern Convention, a national Red Data Book list, a Habitats Directive annex or another checklist-defined conservation category.

Today this often requires custom R or Python work: resolving names against GBIF ChecklistBank/backbone taxonomy, downloading occurrence records for many taxa, filtering them spatially, joining them back to legal or conservation-status lists, and preparing maps, tables and exports. This project packages that workflow around protected species lists so the result can be reused, audited and self-hosted.

## Planned Components

### Data Package Builder

A command-line tool for creating reproducible biodiversity data packages.

Planned responsibilities:

- retrieve GBIF occurrence records for a bounded scope;
- ingest biodiversity and conservation checklist sources;
- perform taxonomic matching and name normalisation;
- separate problematic taxonomic matches for human review;
- apply spatial filtering by area of interest;
- add quality flags and provenance metadata;
- create processing logs with sources, parameters, timestamps and warnings;
- export cloud-optimized data files and metadata.

### Biodiversity Data Package

A portable file-based package for publishing processed biodiversity data.

Planned package contents:

- occurrence data in GeoParquet as the primary analytical format;
- optional FlatGeobuf export for geospatial exchange workflows;
- JSON metadata/catalog files;
- source and provenance information;
- schema version and processing parameters;
- quality flags and package statistics;
- configuration for territory, checklist sources and local labels.

### Static Reference Viewer

A browser-based viewer that can read published biodiversity data packages without a required backend.

Planned viewer features:

- load package metadata;
- query GeoParquet/Parquet data with DuckDB-WASM;
- display occurrences on a MapLibre GL JS map;
- filter by taxon, checklist/source, status, date and quality flags;
- show tabular results;
- export filtered records to CSV;
- support configurable interface labels and localisation.

The viewer should also explore interactive geospatial analytics in the browser: working with large GeoParquet/FlatGeobuf files, filtering and selecting from many objects, retrieving large relevant result sets, and building aggregated indicators, analytical tables and exports without server-side processing.

## Why Serverless

The first Biodiversity Viewer proved that the workflow is useful: users can select an area of interest, inspect GBIF-based observations, connect records to conservation statuses, view maps and tables, and export results.

Recent usage statistics for the Ukraine-only R Shiny-based v1 show practical demand for this kind of specialist tool:

- January 1-December 31, 2025: **3,240 sessions** and **768 active users**;
- January 1-May 30, 2026: **1,804 sessions** and **525 active users**.

These figures do not by themselves prove global adoption, but they support the assumption that a portable and localisable version can be useful beyond the original Ukrainian context.

The serverless approach focuses on making this kind of workflow easier to reproduce and deploy:

- no mandatory application server;
- no required PostgreSQL/PostGIS database;
- static hosting is enough for many use cases;
- data can be stored in open, cloud-optimized formats;
- institutions and communities can host their own packages;
- the same tooling can be adapted to different territories and languages.

This does not aim to replace full database-backed biodiversity infrastructure where that is needed. It provides a lighter publication and access path for bounded datasets, regional viewers, educational use cases, local conservation work and reusable demonstrations.

The project also deliberately avoids creating a new central platform dependency. Biodiversity data packages should be publishable on infrastructure chosen by the community using the package: object storage, a static hosting service, a local HTTP server or a small VPS.

## Initial Demo Scope

The first reproducible demo package is planned for **Kyiv Oblast, Ukraine**.

Initial checklist/status sources:

- <https://www.gbif.org/dataset/791db02e-ea8b-4343-81a6-ff5651023e55>
- <https://www.gbif.org/dataset/ca01982f-a0b1-4599-a71e-f82ee43f848d>
- <https://www.gbif.org/dataset/cece1953-23d1-4fe9-a153-8dfd8355c6f9>
- <https://www.gbif.org/dataset/e4576d89-8dad-481b-8e53-8d449ffb94f9>
- <https://www.gbif.org/dataset/bca0cf23-b459-4164-a552-9b90825ee255>
- <https://www.gbif.org/dataset/3edaa397-c3b2-427e-949f-47774a13056e>

This demo scope is intentionally bounded. It is meant to prove the data package format, generator workflow, metadata/provenance model and static viewer pattern before expanding to other regions or checklist sets.

## Project History

Biodiversity Viewer started as an open web-based biodiversity conservation decision-support tool developed with:

- [The Habitat Foundation](https://thehabitatfoundation.org/)
- [Ukrainian Nature Conservation Group](https://uncg.org.ua/)

The original implementation was supported by:

- [NLBIF: The Netherlands Biodiversity Information Facility](https://www.nlbif.nl/)
- grant `nlbif2022.014`

Public materials about the first version:

- <https://www.nlbif.nl/gbif-viewer/>
- <https://thehabitatfoundation.org/projects/gbif-viewer/>
- <https://thehabitatfoundation.org/presenting-the-gbif-biodiversity-viewer/>
- <https://thehabitatfoundation.org/empowering-biodiversity-research-with-the-biodiversity-viewer/>
- <https://www.thehabitatfoundation.org/wp-content/docs/EBR_III_conference_poster_Biodiversity_Viewer_25-03-2024.pdf>
- <https://www.researchgate.net/publication/379819760_Biodiversity_Viewer_-_an_open_tool_for_data-driven_policy_making_Ukrainian_GBIF_data_work>
- <https://uncg.org.ua/biodiversity-viewer/>

Legacy repositories preserved by UNCG:

- <https://github.com/uncg-ukraine/biodiversity-viewer-shiny-v1>
- <https://github.com/uncg-ukraine/biodiversity-viewer-data-pipeline-v1>

These repositories preserve the R Shiny viewer and R-based GBIF occurrence data-preparation pipeline from the first generation of the project.

## Design Principles

- **Open data**: build on public biodiversity data sources such as GBIF and biodiversity checklists.
- **Open formats**: use GeoParquet, FlatGeobuf, JSON and standard web technologies.
- **Portability**: avoid hard-coding one country, checklist system or legal framework.
- **Self-hostability**: make static hosting and local HTTP serving first-class deployment paths.
- **Commons protection**: use AGPL-3.0 to reduce the risk of commercial enclosure and cloud lock-in.
- **Transparency**: keep provenance, processing parameters and quality flags visible.
- **Human review**: do not silently accept problematic taxonomic matches.
- **Localisation**: make interface text and local labels configurable.
- **Accessibility**: treat documentation and viewer usability as part of the core project quality.
- **Low operational cost**: support useful biodiversity data access without requiring a full server stack.

## Planned Technology Stack

Data tooling:

- Python
- GBIF APIs and checklist data sources
- GeoParquet
- FlatGeobuf
- JSON metadata
- DuckDB-compatible outputs

Viewer:

- TypeScript
- DuckDB-WASM
- MapLibre GL JS
- static web deployment

The exact implementation details may change as the prototype evolves.

## Roadmap

Initial development roadmap:

1. Biodiversity Data Package specification and metadata schema.
2. Python data package builder MVP.
3. GeoParquet export and package validation.
4. Optional FlatGeobuf export.
5. Reproducible demo package.
6. Static TypeScript reference viewer.
7. Map, filters, table and CSV export.
8. Browser-side analytical tables and summary indicators where feasible.
9. Localisation configuration mechanism.
10. Deployment documentation and example workflows.
11. Webinar/tutorial examples for early adopters.

## Repository Status

This repository is an early-stage planning and implementation workspace. Early commits may include specifications, prototypes, sample configurations and documentation before a stable release is available.

Until the first usable release, APIs, data schemas and package layout should be treated as experimental.

## License

This project is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**.

AGPL-3.0 was chosen to protect the project from commercial enclosure and cloud lock-in. If the tool is improved and offered as a hosted or network service, those improvements should remain available under the same free software terms.

The goal is to keep Biodiversity Viewer Serverless a free digital commons for the ecological community: useful for NGOs, researchers, educators, public institutions, local initiatives and biodiversity data maintainers without forcing them into a closed platform or a single cloud provider.

## Acknowledgements

This project builds on the work and experience of the first Biodiversity Viewer / GBIF Viewer implementation and the organisations and contributors involved in that effort.

The first version was developed with The Habitat Foundation and Ukrainian Nature Conservation Group, with support from NLBIF.

---

## AI Assistance Disclosure

This README was authored and reviewed by the project maintainer. Codex / OpenAI coding assistant was used as an editorial assistant for selected parts of the text, including English translation, wording suggestions and clarity improvements. The project maintainer remains responsible for the content, structure and claims made in this document.
