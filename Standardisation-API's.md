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
