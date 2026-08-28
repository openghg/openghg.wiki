The *object store* stores data and metadata so that the data can be retrieved by searching the metadata.

One motivation for this is to avoid encoding metadata in filenames.
For instance the file:
- `MHD-10magl_NAME_UKV_EUROPE_inert_201204.nc` encodes the metadata `{"site": "MHD", "inlet": "10m", "model": "NAME", "met_model": UKV, "domain": "EUROPE", "species": "inert"}`.

Storing the metadata as a dictionary makes it easier to search by a subset of the fields, and provides more context for the information by making the "encoding" explicit; this is important for storing data from disparate sources.

A second motivation is to combine related data from multiple inputs, often along the time dimension. If new data became available for e.g. April 2012, this should be stored along with related data from different times. We refer to such a collection of data as a *datasource*. 

# What does the object store do?

- Stores data and metadata
- Metadata stored in a *metastore*, which is a lightweight database
- Records in metastore have UUIDs that point to the data that belongs to
  that record
- Records in metastore correspond to "data sources": logical collections
  of data (e.g. observations at specific site and inlet height, for a
  specific gas, with a specific instrument)
- Stores hashes of the raw files have been standardised
- Keeps versions of the data
- Combines new data with existing

# Current components of the object store

## `Metastore`

See the [meta store](Meta-store) page.

## `Datasource`

- has function for adding data to `LocalZarrStore`
- has metadata that mostly mirrors the metastore record for that
  datasource
- produces UUIDs on creation
- manages versions

## `_BaseStore`

- coordinates adding metadata to `Metastore` and data to `Datasources`
- also base class for data type specific classes that coordinate parsing
  data and adding data to object store
- tracks file hashes

## `DataManager`

- used for editing metadata and data

## `Store` and `LocalZarrStore`

- manages zarr stores containing data
- also manages versions
- has functions for adding and deleting data

# Known issues

- The file hash storing can cause some inconsistencies which need to be resolved
  - The file hashes are not currently stored in association with a version, making this incompatible with the versioning feature. This can cause issues with restoring previous data on a new version.
  - When data is deleted from an object store, the associated file hashes are not also deleted, making it difficult to remove and re-add the same data.
    - Linked to Issue [#1152](https://github.com/openghg/openghg/issues/1152)
  - Overview of some of the problems with the file hashing: Issue [#832](https://github.com/openghg/openghg/issues/832)
  - Current suggestion to remove file hashing: Issue [#1690](https://github.com/openghg/openghg/issues/1690)
