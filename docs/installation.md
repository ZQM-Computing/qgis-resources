# Installation and runtime prerequisites

## Supported runtime

QGIS-dependent scripts, Processing algorithms, notebooks, and the plugin require the QGIS application with its matching Python/PyQGIS bindings and Processing provider. A generic Python installation with `pip install qgis` is not a supported substitute.

The repository's historical runtime evidence references QGIS 3.40.15 on Linux; its documentation also references QGIS 3.44.15 on Windows fleet hosts. These are separate observations, not a cross-platform compatibility guarantee. Select and record one exact QGIS build before validating.

## Install QGIS

Use the official [QGIS download and installation guide](https://qgis.org/download/) for the operating system. Prefer the supported OS package/repository or official installer; keep QGIS, Python, GDAL, GEOS, and PROJ components from the same distribution stack. Do not overlay pip-installed native GIS libraries onto the QGIS Python environment.

Verify from the QGIS Python Console:

```python
from qgis.core import Qgis
print(Qgis.QGIS_VERSION)
```

For standalone PyQGIS scripts, use the environment and launch configuration documented for that exact QGIS distribution; paths and environment variables differ by OS and package type.

## Repository content checks

The content CI uses Python 3.12 and pytest, which are separate from the QGIS runtime. In a dedicated development environment:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip pytest
python -m pytest -q
```

This does not install QGIS and does not validate QGIS-dependent examples. Use the matching QGIS Python environment for those.

## Install the bundled plugin

Follow [the plugin installation instructions](../zqm_geospatial_tools/README.md): copy the entire `zqm_geospatial_tools/` directory into the active QGIS profile's Python plugins directory, restart/refresh QGIS, then enable **ZQM Geospatial Tools**. Validate provider registration and processing output using disposable synthetic layers before production data.

## Status

**QGIS vendor installation and plugin setup documented; exact builds and all runtime paths require fresh target-platform validation.**
