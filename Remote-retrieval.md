# CEDA Remote Retrieval
This module provides functionality to retrieve atmospheric surface observation data from the CEDA (Centre for Environmental Data Analysis) archive, either from a local cache or directly from remote CEDA URLs. It integrates with the OpenGHG data system to store and manage retrieved datasets.

## Key Functions

### `retrieve_surface`
A user-friendly entry point to retrieve surface data by:
- Site code (e.g., "BSD")
- Species name (e.g., "ch4")
- Inlet height
- Remote URL to a CEDA dataset

Automatically determines whether to pull from local object store or download new data.
See [the docs](https://docs.openghg.org/api/devapi_retrieve.html#ceda) for more details.

### `retrieve`
Handles the actual logic for:
- Searching for cached data in the object store
- Downloading NetCDF data from CEDA URL if needed
- Parsing metadata and constructing appropriate attributes
- Storing new datasets into an OpenGHG object store

Returns an `ObsData` object or None.

#### Parameters
- site: (str, optional) Site code like "MHD"
- species: (str, optional) Target species, e.g., "co2"
- inlet: (str, optional) Inlet height like "10m"
- url: (str, optional) Direct download link to a NetCDF file on CEDA
- force_retrieval: (bool) If True, fetches data even if local copy exists
- additional_metadata: (dict) Supplementary metadata such as site/inlet
- store: (str, optional) Name of the object store to use

#### Expected File Type

Currently supports only NetCDF files (.nc) from the CEDA archive.

#### Metadata

If necessary, metadata such as site or inlet is missing, the function attempts to:
- Infer site from station long name
- Use additional_metadata to fill in missing fields

#### Object Store Integration

Successfully parsed datasets are stored in the object store using:
- ObsSurface handler
- get_writable_bucket() for storage configuration

---

# ICOS Remote Retrieval

This module retrieves atmospheric measurement data from the ICOS Carbon Portal, performs standardisation and validation, and stores or returns the data in a standardised ObsData format. If data is already available in the object store, it is retrieved from there; otherwise, it is fetched from the ICOS portal and stored.

## Key Functionalities

- Retrieve ICOS atmospheric measurement data using `retrieve_atmospheric` (see [the docs](https://docs.openghg.org/api/devapi_retrieve.html#icos)).
- If data exists locally and retrieval is not forced, return cached results.
- If not, fetch remote data using `_retrieve_remote`, process it, and store it.
- Handles species, site, inlet, sampling height, date range, and dataset source.
- Manages metadata alignment and updates based on source or predefined values.

## Details on `_retrieve_remote`

This function is called by `retrieve_atmospheric` if the data is not found locally or if retrieval is "forced".
The code for this function is [here](https://github.com/openghg/openghg/blob/4a0b7b43a5880ccd1d4536431c7c279340a0b3d3/openghg/retrieve/icos/_retrieve.py#L139).

### Parameters

- site (str): Site code, e.g. "TAC"
- data_level (int): ICOS data level (1, 2), 1 is for "near real time" data, and 2 is for quality checked data
- species (str or list, optional): Species name, defaults to `["CO", "CO2", "CH4"]`, always converted to list.
- inlet (str, optional): Height of the inlet for sampling in metres.
- sampling_height: Alias for inlet
- dataset_source (str, optional): Dataset source name, for example ICOS, InGOS, European ObsPack. Specify "ICOS Combined" here in order to retrieve the combined timeseries including all Obspack and ICOS
            data (e.g. https://doi.org/10.18160/0HYS-FF7X)
- update_mismatch: This determines how mismatches between the "metadata" derived from stored data and "attributes" derived from ICOS Header are handled.
   
### Logic

1. get station info from `icoscp`, get data, and filter by data level (to get `data_pids`, which is a pandas `DataFrame`)
2. filter data PIDs:
   * the search strings/regexs depend on species and `dataset_source`
   * most of the searching is done on the `specLabel` column
   * filter the sampling height column by `inlet`, if provided
3. get dobj (ICOS data object) URLs
4. retrieve the data and metadata; for each dobj URL (`dobj`):
   * check that `dobj_dataset_source` is the same as the input `dataset_source`
   * get dataframe via `dobj.get()` and `dobj_info` via `dobj.meta`
   * try to get the species from the "specific info" table
   * ...a lot of metadata extraction
   * format data: rename columns, filter by flag, drop NaN, sort and set time as index, convert `pd.DataFrame` to `xr.Dataset`
5. the rest of the steps are similar to other obs. parsers

## Limitations
- Limited to ICOS data with data level 1 or 2.
- Requires a valid internet connection to fetch data from the ICOS Carbon Portal.
- Depends on the ICOS API structure and metadata formatting.
- Handles only species defined or defaulted (`CO`, `CO2`, `CH4`).
- Relies on the correct formatting of inlet/sampling height data.
- Assumes structure of incoming metadata from `icoscp` is consistent.
- `ObsSurface` and `ObsData` compatibility and format expectations must be met.

## Future plans

- The ICOS Python API has been updated, and perhaps we should switch to using that API.
- It would be useful to implement automatic authentication based on a config file (partial attempt: [#1139](https://github.com/openghg/openghg/pull/1139)).
- Refactor to break up long `_retrieve_remote` function (partial attempt: [#1061](https://github.com/openghg/openghg/pull/1061)).
---

# MET Remote Retrieval

Not Implemented. This will store meteorological fields, which are needed for creating footprints.


