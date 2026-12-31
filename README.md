# qgis-resources — QGIS & PyQGIS Resources for GIS Analysts and Geospatial Developers

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![GitHub](https://img.shields.io/github/stars/ZQM-Computing/qgis-resources?style=social)

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

[![Validate resources](https://github.com/ZQM-Computing/qgis-resources/actions/workflows/ci.yml/badge.svg)](https://github.com/ZQM-Computing/qgis-resources/actions)

## Purpose and scope

A practical **QGIS and PyQGIS resource library** for GIS analysts and geospatial developers: QGIS expressions, Python Console utilities, Processing scripts, QML map styles, QField field-collection workflows, raster/vector dataset QA, and reproducible GIS automation. Each resource should identify its runtime, coordinate reference system (CRS) assumptions, inputs, outputs, and limitations; static CI checks do not replace execution inside the supported QGIS runtime.

## Status

**Status:** Active, public.

This repository is the QGIS-specific part of the ZQM Computing geospatial portfolio. Examples use synthetic data where practical. Scripts intended for the QGIS Python Console or a QGIS Python environment are labelled accordingly. Static CI checks do not substitute for executing algorithms inside QGIS.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- QGIS with its matching Python/PyQGIS bindings for console scripts, Processing algorithms, and the plugin. A generic Python environment without QGIS bindings is not sufficient for QGIS-dependent examples.
- Python 3.12 is used by the documentation/content CI workflow; that workflow installs pytest and checks documentation, resource contracts, Python syntax, notebooks, and QML.
- Runtime validation uses an installed QGIS environment on the self-hosted Linux runner. See `.github/workflows/qgis-runtime.yml`; this workflow's environment is not a universal QGIS version guarantee.

## Quickstart

- **Expressions:** use [expressions/README.md](expressions/README.md); verify layer CRS and field names before using measurement expressions.
- **PyQGIS:** run scripts from the QGIS Python Console after reviewing configuration constants.
- **Processing script:** add [patterns/clip_and_reproject.py](patterns/clip_and_reproject.py) through Processing Toolbox → Scripts → Add Script from File.
- **Styles:** load .qml files through Layer Properties → Symbology → Style → Load Style. These are starting styles, not validated thematic classification schemes.
- **Dataset inventory and QA:** see [docs/DATASET_QA.md](docs/DATASET_QA.md). The initial CLI reads supported datasets through GDAL/OGR and writes JSON plus optional Markdown reports; it does not modify inputs. A synthetic GeoPackage/GeoTIFF integration test and a separate synthetic DEM reprojection/clip/slope test are wired into the QGIS runtime workflow. Coverage includes semantic CRS equivalence, safe repeat audits, invalid/empty mask rejection, and source immutability. These synthetic runtime tests passed on QGIS 3.40.15 at commit `4d1b5c7` on October 31, 2026; later changes require fresh exact-head results.
- **Examples:** see [examples/](examples/). QGIS-dependent examples must run in a QGIS Python environment with Processing initialized.
- **ZQM Geospatial Tools plugin:** see [zqm_geospatial_tools/README.md](zqm_geospatial_tools/README.md) for installation. The initial Processing tool buffers selected vector layers into separate GeoPackages.
- **Notebooks:** notebooks require a Python kernel with QGIS bindings available; they will not run in a generic Python kernel without QGIS.

## Examples / Patterns

### What we are building

The roadmap prioritizes trustworthy runtime validation, a read-only dataset inventory/QA report, a reproducible preparation workflow, focused Processing algorithms, and one end-to-end synthetic reference project. See the [product roadmap](docs/PRODUCT_ROADMAP.md) for priorities and exit criteria and the [workflow contracts](docs/WORKFLOW_CONTRACTS.md) for input/output safety, spatial semantics, and test expectations. These documents describe intended direction; they do not imply every planned capability is implemented.

### What's inside

| Resource | What you get | Folder |
|---|---|---|
| Expressions | Area, overlay, label, and coordinate expression guidance | [expressions/](expressions/) |
| PyQGIS utilities | GeoPackage export, XYZ basemaps, PDF layout export | [pyqgis/](pyqgis/) |
| Processing workflows | Clip/reproject algorithm and Graphical Modeler recipe | [patterns/](patterns/) and [processing/](processing/) |
| Styles | QML starting styles and cartographic palettes | [styles/](styles/) |
| Field collection | QField offline-collection and packaging guidance | [qfield/](qfield/) |
| Worked examples | Expression basics, Processing, spatial join, CRS transform, buffering, plugin lifecycle | [examples/](examples/) |
| Dataset QA | Read-only GDAL/OGR vector/raster inventory and JSON/Markdown findings | [dataset QA guide](docs/DATASET_QA.md) and [scripts/dataset_qa.py](scripts/dataset_qa.py) |
| Validation | Documentation checks, static audits, unit/contract tests, and QGIS runtime tests | [scripts/](scripts/) and [tests/](tests/) |
| Engineering plan | Prioritized product roadmap and geospatial workflow contracts | [docs/PRODUCT_ROADMAP.md](docs/PRODUCT_ROADMAP.md) and [docs/WORKFLOW_CONTRACTS.md](docs/WORKFLOW_CONTRACTS.md) |
| QGIS plugin | Processing provider with batch-buffer tool | [zqm_geospatial_tools/](zqm_geospatial_tools/) |

### Verified runtime scope

The [October 31, 2026 QGIS runtime run](https://github.com/ZQM-Computing/qgis-resources/actions/runs/41242191186)
passed on commit `4d1b5c72dc811d8c1a8325a544f888ad102b8242`
with QGIS 3.40.15 installed on a Linux runner. It exercised the plugin,
read-only vector/raster QA, and synthetic DEM reprojection, clipping and slope
outputs. The current runtime workflow includes additional synthetic parcel-atlas
and screening checks, but this historical run does not prove those later checks
passed on the current `main` head. This is version- and commit-specific evidence,
not a certification for Windows, other QGIS versions, or production client
datasets. See the
[dataset QA guide](docs/DATASET_QA.md) for tested output and report-write safety.

### Reviewable GIS figure-set handoff (synthetic)

Environmental consultants and engineering teams can inspect the
[buyer-readable two-parcel handoff example](exhibit-production/BUYER_HANDOFF_SAMPLE.md),
then use the [figure-set brief and acceptance worksheet](docs/ENVIRONMENTAL_GIS_BRIEF_TEMPLATE.md)
to agree inputs, maps, source rights, coverage gaps, output formats,
review/revisions and quote drivers before committing to a project.

The example is synthetic and does **not** claim real client delivery, a
generated PDF downloadable from GitHub, a fixed rate, an accepted bid or
professional/regulatory approval. The linked QGIS workflow gives the
reproduction steps and tested output contract.

### Rank 1 environmental GIS exhibit QA (synthetic)

[Exhibit production review notes](docs/RANK1_EXHIBIT_PRODUCTION.md) describe
how an environmental consultant could review synthetic PostGIS/GeoPandas
screening data, source coverage and QA flags in QGIS layouts. The
[parcel atlas implementation](exhibit-production/README.md) now consumes the
GeoPandas handoff and generates a portable QGIS project, XML layout template,
PDF figure series and delivery manifest. Its synthetic two-parcel export and
failure cases were tested locally on Linux/QGIS 3.40.6; the PR's own CI must
also pass. This is not evidence of a completed client engagement. All data is synthetic, desktop-only;
not a field wetland delineation, jurisdictional determination, Phase I ESA,
survey, professional certification or permit approval. Source/retrieval
records and uncertainty flags are mandatory before any real-world use.

## Validation

Use [workflow contracts and test strategy](docs/WORKFLOW_CONTRACTS.md) when adding or changing a tool. Use [the product roadmap](docs/PRODUCT_ROADMAP.md) to prioritize work; do not add snippets solely to increase repository size.

Validation levels, from lightest to strongest:

- **Static checks:** Python syntax, notebook structure and cell parsing, QML structure, empty/placeholder implementation checks, existing-script contracts, and internal Markdown links.
- **Unit tests:** repository contracts and deterministic checks that do not require QGIS.
- **QGIS runtime:** the QGIS-enabled workflow executes the expression and synthetic examples, checks file-backed vector/join/CRS/batch patterns, runs clip/reproject, loads existing QML styles, and exercises the packaged batch-buffer algorithm. It also runs synthetic dataset-QA, parcel-atlas, utility-corridor proximity, source-gated polygon-overlap, quarantined NWI-topology, and DEM reprojection/clip/slope checks. These fixtures validate bounded code paths, not real-world environmental determinations or representative client datasets. Representative-data validation and a successful exact-head CI run remain outstanding. GUI-driven plugin interactions require manual checks. A green static workflow does not imply complete production validation.

## Coordinate reference systems and spatial semantics

Coordinate reference system policy: coordinate transformations change coordinates; CRS assignment does not. Area, distance, and buffer values use the relevant geometry or algorithm units. Do not assume degrees are metres or that EPSG:3857 is suitable for measurement. Select a local or regional projected CRS appropriate to the study area and state the choice in analysis outputs. EPSG:4326 is used for interchange examples, not as a universal measurement CRS.

## Data provenance and licensing

Examples and integration fixtures use synthetic data where documented. Synthetic runtime checks demonstrate bounded code paths; they are not environmental determinations, parcel-level facts, representative client-data validation, or permission to use third-party data. Review the provenance, terms, source dates, and intended use of any external dataset independently. Repository code is MIT-licensed as stated in [LICENSE](LICENSE); upstream software and data retain their own licenses and terms.

## Performance and operational limits

The repository is a resource library, not a hosted GIS service or performance guarantee. Runtime and memory depend on QGIS, GDAL, provider, data size, geometry complexity, and hardware. Static checks and synthetic fixtures do not establish scale behavior on representative production datasets. GUI-driven plugin interactions and broader representative-data validation remain separate review tasks.

## Security

Treat project files, layer paths, credentials, private datasets, and field-collected personal information as sensitive. Review scripts and configuration constants before running them; prefer read-only inputs and explicit output locations. Do not commit credentials, private datasets, or identifiable field records. Report vulnerabilities through [SECURITY.md](SECURITY.md), not a public issue.

## Relationships

- **Documentation and pattern references:** the related PostGIS, GeoPandas, GDAL, and OGC API repositories are independently maintained resources; links do not imply a shared runtime or deployment dependency.
- **Workflow contracts:** [docs/WORKFLOW_CONTRACTS.md](docs/WORKFLOW_CONTRACTS.md) defines input/output safety, CRS/units, overwrite behavior, cancellation, and cleanup expectations.
- **Portfolio index:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) is the umbrella documentation index.

### Related geospatial repositories

- [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) — umbrella index.
- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — spatial SQL and PostGIS.
- [geopandas-cookbook](https://github.com/ZQM-Computing/geopandas-cookbook) — Python vector analysis.
- [gdal-cookbook](https://github.com/ZQM-Computing/gdal-cookbook) — raster and vector conversion.
- [geospatial-api-reference](https://github.com/ZQM-Computing/geospatial-api-reference) — OGC API Features reference implementation.

For shared documentation conventions, see the [geospatial-cookbooks documentation standard](https://github.com/ZQM-Computing/geospatial-cookbooks/blob/main/docs/repository-documentation-standard.md).

## Maintenance

Maintained by ZQM Computing. The [product roadmap](docs/PRODUCT_ROADMAP.md) and workflow contracts define intended scope and acceptance boundaries. Current exact-head CI runs are the source of truth for automated validation; historical QGIS runtime results in this README do not establish that later commits passed. Revalidate against the QGIS version and data providers used in the target environment.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions should include tool versions, synthetic test data where possible, expected outputs, and documented CRS and boundary assumptions.

## License

MIT — see [LICENSE](LICENSE).

*Part of [ZQM Computing](https://github.com/ZQM-Computing) — geospatial engineering, scientific computing, and infrastructure patterns.*


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
