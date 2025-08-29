# Standardise
The standardise framework allows input data in different formats to be standardised and stored in an object store. This consists of different APIs which are configured to handle specific data types. Below is the list of data types handled in OpenGHG.
>NOTE: Click on the following API's to learn more
* Surface - [`standardise_surface`](https://github.com/openghg/openghg/wiki/Standardisation-API's#1-standardisation-of-surface-data)
* Column - [`standardise_column`](https://github.com/openghg/openghg/wiki/Standardisation-API's#2-standardisation-of-column-data)
* Boundary Conditions - [`standardise_bc`](https://github.com/openghg/openghg/wiki/Standardisation-API's#3-standardisation-of-boundary-conditions-data)
* Footprints - [`standardise_footprints`](https://github.com/openghg/openghg/wiki/Standardisation-API's#3-standardisation-of-footprints-data)
* Flux - [`standardise_flux`](https://github.com/openghg/openghg/wiki/Standardisation-API's#3-standardisation-of-flux-data)
* Eulerian - [`standardise_eulerian`](https://github.com/openghg/openghg/wiki/Standardisation-API's#3-standardisation-of-eulerian-data)
* Flux Timeseries - [`standardise_flux_timeseries`](https://github.com/openghg/openghg/wiki/Standardisation-API's#7-standardisation-of-flux-timeseries-data)

All of the `standardise_*` functions make use of a generalise `standardise()` function and, based on the `data_type,` this selects the appropriate data type class to be used.

To know more about these data type storage classes, please refer to the [openghg.store module](https://github.com/openghg/openghg/tree/devel/openghg/store).

## Source formats

For each data type there are a list of known source formats recognised by openghg.

***Source format keyword***

***Details on different source formats and when they are relevant***

***Parse functions and how these are created and used***

***Attribute requirements and checking***

 - `attributes_required_keys` and how these are used.


# Transform

The transform framework works in a similar way to the standardise framework but this allows inputs from users to inform the data created in the object store. Using the standardise framework will always produce the same processed datasources (user inputs are used for categorisation only) but the transform framework can create many different objects in an object store depending on the user inputs.

For example, if a global map is supplied specifying different domains can allow different datasources to be created.

The only available transform API available at the moment is:
* Flux - `transform_flux_data`

## EDGAR flux / emissions

The `[transform_flux_data](https://github.com/openghg/openghg/blob/devel/openghg/transform/_transform.py#L15)` function is used to read the emissions/flux database directly and perform relevant transformations on the Edgar data to store it in the object store.
We have these edgar known versions "v432", "v50", "v60", "v70", "v80".

The `transform_data` method serves as the high-level entry point to initiate data transformation and ingestion for emissions and flux databases, including EDGAR. This function determines the appropriate parser dynamically based on the `database` argument, making it highly modular and extensible for different data sources.

For the EDGAR database, this means `transform_data` will internally resolve to `parse_edgar`, which is located in the `openghg.transform.flux` module. The `load_transform_parser` function is used to dynamically import the correct parser based on the `source_format` and `data_type`, here `"edgar"` and `"flux"` respectively.

This architecture ensures that:

- The EDGAR parser is always reached through a standardized mechanism.
- Any required inputs (such as `datapath`, `species`, `year`, etc.) are automatically filtered and passed to the parser.
- The transformed output is validated against expected Flux structure using `Flux.validate_data`.
- The metadata is updated with optional information if provided.
- The final structured dataset is committed using `assign_data`, which handles versioning, compression, and filtering options.

Overall, `transform_data` provides a centralized, version-aware, and extensible mechanism to invoke specific database parsers like EDGAR while handling the complexities of input validation, metadata management, and storage.

# EDGAR Flux File Parser

## Overview
The EDGAR Flux File Parser is part of the `openghg.transform.flux` module in OpenGHG. It is accessed via the `parse_edgar` function and is responsible for reading, interpreting, and standardizing flux data from EDGAR (Emission Database for Global Atmospheric Research) NetCDF files. These files contain annual emissions data across various sectors and resolutions, with important metadata encoded in the filenames.

The parser supports both `.nc` and `.zip` input files, performs unit conversion to `mol/m²/s`, and can optionally regrid the data to match a modeling domain. This ensures consistent formatting and metadata, enabling seamless use within the OpenGHG system.

---

## Features

- Parses `.nc` (NetCDF) EDGAR files, including from within `.zip` archives
- Extracts metadata such as:
  - **Species**
  - **Version**
  - **Year** (required)
  - **Sector**
  - **Resolution**
- Supports annual total and sectoral emissions
- Converts flux units from `kg/m²/s` to `mol/m²/s`
- Optional regridding using area-conservative interpolation
- Automatically infers coordinate names and handles longitude conversion
- Produces xarray `Dataset` with attributes and standardized metadata

---

### `parse_edgar(datapath, date, species=None, domain=None, ...)`
Main function for parsing EDGAR flux files. Returns a structured dictionary:
```python
{
  "<species>_<source>_<domain>_<year>": {
    "data": <xarray.Dataset>,
    "metadata": <dict>,
    "attributes": <dict>
  }
}
```
---

## Supporting Functions
- assemble_edgar_metadata(filepath, species=None, version=None): Parses filenames and extracts structured metadata.
- convert_internal_longitude(ds): Ensures longitudes are in 0–360° format.
- regrid_uniform_cc(...): Applies conservative regridding to match a domain grid.
- get_molar_mass(species): Converts units using molar mass.

---
## Filename Format
The parser supports filenames of the form:
- v6.0_CH4_2015_TOTALS.0.1x0.1.nc
- v6.0_CO2_2020_AGR.1x1.nc
- v7.0_N2O_2018_ENE.1x1.nc

It expects the following fields to be encoded in the filename:
- Version (e.g. v6.0, v7.0)
- Species (e.g. CH4, CO2, N2O)
- Year (e.g. 2015)
- Sector or TOTALS
- Resolution (e.g. 0.1x0.1, 1x1)

Monthly emissions files (e.g. v6.0_CH4_2015_1_ENE.0.1x0.1.nc) are currently unsupported.

---

## Unit Conversion
EDGAR flux values are originally in `kg/m²/s`. The parser converts these to `mol/m²/s` using molar mass values for each species. This ensures emissions are represented in chemically relevant units suitable for atmospheric modeling.

---

## Regridding (Optional)
When `regrid=True`, the parser applies conservative regridding using `regrid_uniform_cc` to align the emissions dataset with a standard domain grid. This is useful when comparing inventories or modeling across specific geographic regions (e.g., Europe, UK, global).
## 
---
## Metadata and Output
Each dataset returned includes structured metadata and global attributes for traceability:
- species, source, version, year, sector, resolution, domain
- start_date, end_date (always annual)
- Bounding box: lat_min, lat_max, lon_min, lon_max
- data_type = flux
- processed timestamp
- author = openghg

These attributes are accessible via `ds.attrs` and are also included in the `metadata` return dictionary.

---
## Known Limitations
- Monthly files are not yet supported.
- Parsing depends on strict filename patterns.
- Only EDGAR versions v432, v50, v60, v70, and v80 are tested.
- Files lacking a recognizable year will be skipped.

