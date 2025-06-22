## NOAA

The `add_noaa_obspack` function is designed to process and ingest atmospheric measurement data from the NOAA ObsPack dataset into an object store. This is part of the OpenGHG data ingestion pipeline, primarily dealing with standardized surface measurements (e.g., flask, insitu, pfp) that are suitable for further analysis or archiving.

---

Key Features and Workflow:

1. **Input Handling**:
   - Accepts a directory path to the NOAA ObsPack data archive.
   - Allows optional filtering based on a specific `project` type (e.g., "surface" or "surface-flask").

2. **Supported Project Types**:
   - Currently supports a subset of data types (e.g., "surface-flask", "surface-insitu", "tower-insitu").
   - Excludes unsupported types like aircraft or shipboard data, but raises meaningful errors if encountered.

3. **File Discovery and Filtering**:
   - Scans specified directories for `.nc` or `.txt` files that conform to NOAA naming conventions.
   - Filters and selects files that match supported project types.

4. **Metadata Extraction**:
   - Uses file naming conventions to extract parameters like species, site code, and measurement type.

5. **Data Standardization and Ingestion**:
   - Passes selected files to the `standardise_surface` function to reformat and ingest data into the object store.
   - Tracks processed data and collects it in a summary list.

6. **Error Handling and Logging**:
   - Logs information and warnings using the `logging` module.
   - Captures files that couldn't be processed and logs their filenames.

Helper Functions:
- `_param_from_filename`: Parses metadata from filenames using NOAA naming standards.
- `_create_project_names`: Generates valid project name combinations from type and measurement method.
- `_find_noaa_files`: Locates `.nc` or `.txt` data files in expected subdirectories within the ObsPack archive.

This function is crucial for transforming raw NOAA observational data into a standardized, queryable format that integrates with the OpenGHG platform.

---
 ## Not Implemented / Known Limitations
* Incomplete Support for All Data Types
* Currently, the function only supports a subset of NOAA ObsPack project types (e.g., surface, tower-insitu).
* Projects like:

 * aircraft-pfp, aircraft-insitu

 * shipboard-flask

 * aircorenoaa


## Multiple Heights in Files
* The tower-insitu data type is technically compatible with the surface standardization, but is excluded due to multi-height complexities, which are not yet handled.
