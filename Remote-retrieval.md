## CEDA Remote Retrieval
This module provides functionality to retrieve atmospheric surface observation data from the CEDA (Centre for Environmental Data Analysis) archive, either from a local cache or directly from remote CEDA URLs. It integrates with the OpenGHG data system to store and manage retrieved datasets.

## Key Functions

### retrieve_surface
A user-friendly entry point to retrieve surface data by:
- Site code (e.g., "BSD")
- Species name (e.g., "ch4")
- Inlet height
- Remote URL to a CEDA dataset

Automatically determines whether to pull from local object store or download new data.

### retrieve
Handles the actual logic for:
- Searching for cached data in the object store
- Downloading NetCDF data from CEDA URL if needed
- Parsing metadata and constructing appropriate attributes
- Storing new datasets into an OpenGHG object store

Returns an ObsData object or None.

### Parameters
- site: (str, optional) Site code like "MHD"
- species: (str, optional) Target species, e.g., "co2"
- inlet: (str, optional) Inlet height like "10m"
- url: (str, optional) Direct download link to a NetCDF file on CEDA
- force_retrieval: (bool) If True, fetches data even if local copy exists
- additional_metadata: (dict) Supplementary metadata such as site/inlet
- store: (str, optional) Name of the object store to use

### Expected File Type
Currently supports only NetCDF files (.nc) from the CEDA archive.

### Metadata
If necessary, metadata such as site or inlet is missing, the function attempts to:
- Infer site from station long name
- Use additional_metadata to fill in missing fields

### Object Store Integration
Successfully parsed datasets are stored in the object store using:
- ObsSurface handler
- get_writable_bucket() for storage configuration

---

## ICOS Remote Retrieval



