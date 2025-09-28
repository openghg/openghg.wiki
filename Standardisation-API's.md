## 1. Standardisation of Surface Data

> **API_NAME** = `standardise_surface`

It handles surface data from these networks:  
**"AGAGE", "BEACO2N", "CRDS", "GCWERKS", "ICOS_CORSO", "ICOS", "NIWA", "NOAA", "NPL", and "OPENGHG"**.

The input keys accepted to the standardise surface API can be categorised as:

- **Data defining arguments** – general metadata associated with the data file.  
- **Data treatment arguments** – configuration for handling and storing the data, metadata tagging, etc.

---

### Data Defining Arguments

| Argument Name       | Description |
|---------------------|-------------|
| `filepath`          | Filepath(s) list of filepaths |
| `dataset`           | Pass in-memory xr.Dataset for source_formats = ['agage', 'openghg', 'co2_games'] |
| `source_format`     | Data format, e.g., `"CRDS"`, `"GCWERKS"` |
| `site`              | Site code/name |
| `network`           | Network name |
| `inlet`             | Inlet height. Format `"NUMUNIT"`, e.g., `"10m"` |
| `data_level`        | The level of quality control applied:<br>- `"0"`: raw sensor output<br>- `"1"`: automated QA<br>- `"2"`: final data set<br>- `"3"`: elaborated products |
| `data_sub_level`    | Used for "L1" data with varied QA steps |
| `dataset_source`    | Dataset source, e.g., `"ICOS"`, `"InGOS"`, `"European ObsPack"`, `"CEDA 2023.06"` |
| `height`            | Alias for `inlet` |
| `instrument`        | Instrument name |
| `sampling_period`   | Sampling period (e.g., `1m` for 1 minute, `1h` for 1 hour) |
| `calibration_scale` | Calibration scale for data |
| `platform`          | Type of platform, e.g., `"surface-insitu"`, `"surface-flask"` |
| `measurement_type`  | Type of measurement. If `platform` is set and `measurement_type` isn't, this will match the platform. |

---

### Data Treatment Arguments

| Argument Name       | Description |
|---------------------|-------------|
| `verify_site_code`  | Verify the site code |
| `site_filepath`     | Optional path to site info JSON file (see [`openghg_defs`](https://github.com/openghg/openghg_defs)) |
| `store`             | Name of object store to write to (required if multiple stores exist) |
| `update_mismatch`   | Handle mismatches between attributes and metadata:<br> - `"never"`: raise error<br> - `"from_source"` / `"attributes"`: update from attributes<br> - `"from_definition"` / `"metadata"`: update from metadata |
| `if_exists`         | If data already exists:<br> - `"auto"`: checks for overlap<br> - `"new"`: only add new data<br> - `"combine"`: merge with existing |
| `save_current`      | Whether to save current version:<br> - `"auto"`: depends on `if_exists`<br> - `"y"` / `"yes"`: save version<br> - `"n"` / `"no"`: allow update |
| `overwrite`         | **Deprecated** – replaced by `if_exists="new"` |
| `force`             | Force adding of data even if this is identical to data stored |
| `compression`       | Enable compression in the store |
| `compressor`        | Custom compressor. Defaults to `Blosc(cname="zstd", clevel=5, shuffle=Blosc.SHUFFLE)`<br>See [Zarr compressor docs](https://zarr.readthedocs.io/en/stable/api/codecs.html) |
| `filters`           | Filters to apply to data. Defaults to no filtering.<br>See [Zarr filters](https://zarr.readthedocs.io/en/stable/tutorial.html#filters) |
| `chunks`            | Chunking schema, e.g., `{"time": 100}`.<br>If `None`, set automatically.<br>To disable, pass `{}`.<br>See [chunking guide](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#chunking) |
| `optional_metadata` | Metadata tags, e.g., `{"project": "openghg_internal"}` |
| `sort_files`        | Sorts multiple files by date |

---

## 2. Standardisation of Column Data

> **API_NAME** = `standardise_surface`

Column data processed in OpenGHG is of 2 types:

1. Column observations at site  
2. Column observations using satellite

These can be distinguished by setting the `platform`.  
e.g., `platform="satellite"` will trigger satellite processing using the appropriate parser and rules.

Currently, all column data is passed through the `openghg` parser.

---

### Data Defining Arguments

| Argument Name   | Description |
|-----------------|-------------|
| `filepath`      | Path to the input observation file |
| `species`       | Species name or synonym (e.g., `"ch4"`) |
| `platform`      | Type of platform (default is `"satellite"`). Can be:<br> - `"satellite"`<br> - `"site"` |
| `obs_region`    | Geographic region (e.g., `"BRAZIL"`, `"INDIA"`, `"UK"`) |
| `site`          | Site name or code (if site-based platform) |
| `satellite`     | Satellite name (if satellite-based) |
| `domain`        | For satellite data, defines geographical domain |
| `selection`     | Unique ID for data selection, e.g., `"land"`, `"glint"` |
| `network`       | Measurement network name, e.g., `"TCCON"` |
| `instrument`    | Instrument name, e.g., `"TANSO-FTS"` |

---

### Data Treatment Arguments

| Argument Name       | Description |
|---------------------|-------------|
| `source_format`     | Format of the input data (default is `"openghg"`) |
| `store`             | The name of the store to write the processed data to |
| `if_exists`         | Determines behavior if data already exists:<br> - `"auto"`: checks for overlap<br> - `"new"`: add new data only<br> - `"combine"`: merge with existing |
| `save_current`      | Save current version:<br> - `"auto"`: based on `if_exists`<br> - `"yes"` / `"y"`: save version<br> - `"no"` / `"n"`: allow update |
| `overwrite`         | **Deprecated**. Replaced by `if_exists="new"` |
| `force`             | Forces data addition even if identical |
| `compression`       | Enables compression (default is `True`) |
| `compressor`        | Custom compressor (default: `Blosc(...)`)<br>See [Zarr docs](https://zarr.readthedocs.io/en/stable/api/codecs.html) |
| `filters`           | Apply filters to data (default: none)<br>See [Zarr filters](https://zarr.readthedocs.io/en/stable/tutorial.html#filters) |
| `chunks`            | Chunking schema, e.g., `{"time": 100}`<br>See [chunking guide](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#chunking) |
| `optional_metadata` | Extra metadata (e.g., `{"project": "paris"}`) |

## 3. Standardisation of Boundary Conditions data

> **API_NAME** = `standardise_bc`
---

### Data Defining Arguments

| Argument Name       | Description |
|---------------------|-------------|
| `filepath`          | Path of boundary conditions file |
| `species`           | Species name |
| `bc_input`          | Input used to create boundary conditions. For example:<br> - Model name such as `"MOZART"` or `"CAMS"`<br> - Description such as `"UniformAGAGE"` (uniform values based on AGAGE average) |
| `domain`            | Region for boundary conditions |
| `source_format`     | Type of data being input, e.g., `"openghg"` (internal format) |
| `period`            | Period of measurements; inferred from time coordinates if not passed |
| `continuous`        | Whether time stamps must be continuous |

### Data Treatment Arguments
| Argument Name       | Description |
|---------------------|-------------|
| `store`             | Name of store to write to |
| `if_exists`         | What to do if existing data is present:<br> - `"auto"`: checks for overlap<br>&nbsp;&nbsp;&nbsp;&nbsp;- Adds if no overlap<br>&nbsp;&nbsp;&nbsp;&nbsp;- Raises `DataOverlapError` if there is an overlap<br> - `"new"`: Only include new data<br> - `"combine"`: Merge new data into existing |
| `save_current`      | Whether to save the current data form:<br> - `"auto"`: Depends on `if_exists`<br> - `"yes"` / `"y"`: Save current version as previous<br> - `"no"` / `"n"`: Allow current to be updated or deleted |
| `overwrite`         | **Deprecated** – replaced by `if_exists="new"` |
| `force`             | Force adding of data even if identical to stored data |
| `compression`       | Enable compression in the store |
| `compressor`        | Custom compressor to use (default is `Blosc(cname="zstd", clevel=5, shuffle=Blosc.SHUFFLE)`)<br>See [Zarr compressor docs](https://zarr.readthedocs.io/en/stable/api/codecs.html) |
| `filters`           | Filters to apply on storage (default: none)<br>See [Zarr filters](https://zarr.readthedocs.io/en/stable/tutorial.html#filters) |
| `chunks`            | Chunking schema for storage, e.g., `{"time": 100}`.<br>If `None`, OpenGHG sets it automatically.<br>To disable chunking, pass an empty dictionary.<br>See [chunking guide](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#chunking) |
| `optional_metadata` | Additional tags to distinguish added data, e.g., `{"project": "Paris" }|

## 4. Standardisation of Footprints data

> **API_NAME** = `standardise_footprints`
---
It handles footprint data from these projects:  
**"ACRG" and "PARIS"**.

The footprints are of two types site and satellite.
To process satellite footprints arguments like : `satellite`, `obs_region`, `selection` are required to be passed
 
---
### Data Defining Arguments

| Argument Name       | Description |
|---------------------|-------------|
| filepath            | Path(s) of file to standardise |
| model               |  Model used to create footprint (e.g. NAME or FLEXPART)|
| domain| Domain of footprints|
| site| Site name|
| satellite| Satellite name|
| obs_region| The geographic region covered by the data ("BRAZIL", "INDIA", "UK").|
| selection| For satellite only, identifier for any data selection which has been performed on satellite data. This can be based on any form           of filtering, binning etc. but should be unique compared to other selections made e.g. "land", "glint", "upperlimit".|
| inlet| Height above ground level in metres. Format 'NUMUNIT' e.g. "10m"|
| height| Alias for inlet. One of height or inlet must be included.|
| met_model| Underlying meteorlogical model used (e.g. UKV)|
| species| Species name. Only needed if footprint is for a specific species e.g. co2 (and not inert)|
| network| Network name|
| source_format| Format of the input data format, for example acrg_org|
| period| Period of measurements. Only needed if this can not be inferred from the time coords|


### Data Treatment Arguments
| Argument Name       | Description |
|---------------------|-------------|
|chunks|Chunk schema to use when storing data. It expects a dictionary of dimension name and chunk size, for example {"time": 100}. If None then a chunking schema will be set automatically by OpenGHG. See documentation for guidance on chunking: https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#chunking by OpenGHG as per the TODO RELEASE: add link to documentation. To disable chunking pass an empty dictionary. |
|continuous|Whether time stamps have to be continuous.|
|retrieve_met|Whether to also download meterological data for this footprints area.|
|high_spatial_resolution|Indicate footprints include both a low and high spatial resolution.|
|time_resolved|Indicate footprints are high time resolution (include H_back dimension). Note this will be set to True automatically for Carbon Dioxide data.|
|short_lifetime|Indicate footprint is for a short-lived species. Needs species input. Note this will be set to True if species has an associated lifetime.|
|high_time_resolution|This argument is deprecated and will be replaced in future versions with time_resolved.|
|store|Name of store to write to|
|if_exists|What to do if existing data is present. - "auto" - checks new and current data for timeseries overlap - adds data if no overlap - raises DataOverlapError if there is an overlap - "new" - just include new data and ignore previous - "combine" - replace and insert new data into current timeseries|
|save_current|Whether to save data in current form and create a new version. - "auto" - this will depend on if_exists input ("auto" -> False), (other -> True) - "y" / "yes" - Save current data exactly as it exists as a separate (previous) version - "n" / "no" - Allow current data to updated / deleted |
|overwrite| Deprecated. This will use options for if_exists="new".|
|force|Force adding of data even if this is identical to data stored.|
|sort|Sort data in by time|
|drop_duplicates|Drop duplicate timestamps, keeping the first value|
|compression| Enable compression in the store|
|compressor| A custom compressor to use. If None, this will default to `Blosc(cname="zstd", clevel=5, shuffle=Blosc.SHUFFLE)`. See https://zarr.readthedocs.io/en/stable/api/codecs.html for more information on compressors.
|filters| Filters to apply to the data on storage, this defaults to no filtering. See https://zarr.readthedocs.io/en/stable/tutorial.html#filters for more information on picking filters.|
|optional_metadata| Allows to pass in additional tags to distinguish added data. e.g {"project":"paris", "baseline":"Intem"}|
|sort_files| Sort multiple files datewise|

## 5. Standardisation of Flux Data

> **API_NAME** = `standardise_flux`

---
This module is used to standardise locally stored flux files.
This module handles the processing of "InTEM" emissions data files as well as files that are already in "OpenGHG" format.

### Data Defining Arguments

| Argument Name       | Description |
|---------------------|-------------|
|filepath| Path of flux/emissions file |
|species| Species name|
|source | Flux   / Emissions source|
|domain | Flux / Emissions domain|
|source_format | Data format, for example openghg,   intem|
|date | Date as a string e.g."2012" or "201206" associated with emissions as a string.Only needed if this can not be inferred from the time coords |  
|time_resolved | If this is a high-resolution file|
|high_time_resolution | This argument is deprecated and will be replaced in future versions with time_resolved.|
|period | Period of measurements, if not   passed this is inferred from the time coords|

### Data Treatment Arguments
| Argument Name       | Description |
|---------------------|-------------|
| `if_exists`         | What to do if existing data is present:<br> - `"auto"`: checks for overlap<br>&nbsp;&nbsp;&nbsp;&nbsp;- Adds if no overlap<br>&nbsp;&nbsp;&nbsp;&nbsp;- Raises `DataOverlapError` if there is an overlap<br> - `"new"`: Only include new data<br> - `"combine"`: Merge new data into existing |
| `save_current`      | Whether to save the current data form:<br> - `"auto"`: Depends on `if_exists`<br> - `"yes"` / `"y"`: Save current version as previous<br> - `"no"` / `"n"`: Allow current to be updated or deleted |
| `overwrite`         | **Deprecated** – replaced by `if_exists="new"` |
| `force`             | Force adding of data even if identical to stored data |
| `compression`       | Enable compression in the store |
| `compressor`        | Custom compressor to use (default is `Blosc(cname="zstd", clevel=5, shuffle=Blosc.SHUFFLE)`)<br>See [Zarr compressor docs](https://zarr.readthedocs.io/en/stable/api/codecs.html) |
| `filters`           | Filters to apply on storage (default: none)<br>See [Zarr filters](https://zarr.readthedocs.io/en/stable/tutorial.html#filters) |
| `chunks`            | Chunking schema for storage, e.g., `{"time": 100}`.<br>If `None`, OpenGHG sets it automatically.<br>To disable chunking, pass an empty dictionary.<br>See [chunking guide](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#chunking) |
| `optional_metadata` | Additional tags to distinguish added data, e.g., `{"project": "Paris" }|

## 6. Standardisation of Eulerian data

> **API_NAME** = `standardise_eulerian`
---
It handles eulerian modelled data. Currently works on internal openghg format  

---
### Data Defining Arguments

| Argument Name       | Description |
|---------------------|-------------|
|filepath| Path of Eulerian model species output|
|model| Eulerian model name|
|species| Species name|
|source_format| Data format, for example openghg (internal format)|
|start_date| Start date (inclusive) associated with model run|
|end_date| End date (exclusive) associated with model run|
|setup| Additional setup details for run|

### Data Treatment Arguments
| Argument Name       | Description |
|---------------------|-------------|
| `if_exists`         | What to do if existing data is present:<br> - `"auto"`: checks for overlap<br>&nbsp;&nbsp;&nbsp;&nbsp;- Adds if no overlap<br>&nbsp;&nbsp;&nbsp;&nbsp;- Raises `DataOverlapError` if there is an overlap<br> - `"new"`: Only include new data<br> - `"combine"`: Merge new data into existing |
| `save_current`      | Whether to save the current data form:<br> - `"auto"`: Depends on `if_exists`<br> - `"yes"` / `"y"`: Save current version as previous<br> - `"no"` / `"n"`: Allow current to be updated or deleted |
| `overwrite`         | **Deprecated** – replaced by `if_exists="new"` |
| `force`             | Force adding of data even if identical to stored data |
| `compression`       | Enable compression in the store |
| `compressor`        | Custom compressor to use (default is `Blosc(cname="zstd", clevel=5, shuffle=Blosc.SHUFFLE)`)<br>See [Zarr compressor docs](https://zarr.readthedocs.io/en/stable/api/codecs.html) |
| `filters`           | Filters to apply on storage (default: none)<br>See [Zarr filters](https://zarr.readthedocs.io/en/stable/tutorial.html#filters) |
| `chunks`            | Chunking schema for storage, e.g., `{"time": 100}`.<br>If `None`, OpenGHG sets it automatically.<br>To disable chunking, pass an empty dictionary.<br>See [chunking guide](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#chunking) |
| `optional_metadata` | Additional tags to distinguish added data, e.g., `{"project": "Paris" }|

## 7. Standardisation of Flux/ timeseries data

> **API_NAME** = `standardise_flux_timeseries`
---
This API is designed to handle the data with a single dimension of time. Currently, it supports 'CRF data files'. These data are published by the UK Government Inventories team to be submitted to [UNFCCC](https://unfccc.int/).

---
### Data Defining Arguments

| Argument Name       | Description |
|---------------------|-------------|
|filepath | Path of flux time-series file|
|species | Species name|
|source | Flux / Emissions source|
|region | Region/Country of the CRF data|
|source_format | Type of data being input e.g.   openghg (internal format)|
|period | Period of measurements. Only   needed if this can not be inferred from the time coords|
|domain | If flux is related to pre-existing   domain (e.g. "EUROPE") with defined latitude-longitude bounds this can be used to flag that. Otherwise, use `region` input to describe the name   of a region (e.g. "UK").|
|database | Name of database source for this   input (if relevant)|
|database_version | Name of database version (if   relevant)|


### Data Treatment Arguments
| Argument Name       | Description |
|---------------------|-------------|
| `if_exists`         | What to do if existing data is present:<br> - `"auto"`: checks for overlap<br>&nbsp;&nbsp;&nbsp;&nbsp;- Adds if no overlap<br>&nbsp;&nbsp;&nbsp;&nbsp;- Raises `DataOverlapError` if there is an overlap<br> - `"new"`: Only include new data<br> - `"combine"`: Merge new data into existing |
| `save_current`      | Whether to save the current data form:<br> - `"auto"`: Depends on `if_exists`<br> - `"yes"` / `"y"`: Save current version as previous<br> - `"no"` / `"n"`: Allow current to be updated or deleted |
| `overwrite`         | **Deprecated** – replaced by `if_exists="new"` |
| `force`             | Force adding of data even if identical to stored data |
| `compression`       | Enable compression in the store |
| `compressor`        | Custom compressor to use (default is `Blosc(cname="zstd", clevel=5, shuffle=Blosc.SHUFFLE)`)<br>See [Zarr compressor docs](https://zarr.readthedocs.io/en/stable/api/codecs.html) |
| `filters`           | Filters to apply on storage (default: none)<br>See [Zarr filters](https://zarr.readthedocs.io/en/stable/tutorial.html#filters) |
| `chunks`            | Chunking schema for storage, e.g., `{"time": 100}`.<br>If `None`, OpenGHG sets it automatically.<br>To disable chunking, pass an empty dictionary.<br>See [chunking guide](https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#chunking) |
| `optional_metadata` | Additional tags to distinguish added data, e.g., `{"project": "Paris" }|