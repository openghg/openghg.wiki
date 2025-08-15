The *object store* stores data and metadata so that the data can be retrieved by searching the metadata.

One motivation for this is to avoid encoding metadata in filenames.
For instance the file `MHD-10magl_NAME_UKV_EUROPE_inert_201204.nc` encodes the metadata
`{"site": "MHD", "inlet": "10m", "model": "NAME", "met_model": UKV, "domain": "EUROPE", "species": "inert"}`.
Storing the metadata as a dictionary makes it easier to search by a subset of the fields, and provides more context
for the information by making the "encoding" explicit; this is important for storing data from disparate sources.

A second motivation is to combine data along the time dimension. If new data became available for e.g. April 2012, this
should be stored along with related data from different times. We refer to such a collection of data as a *datasource*. 

# What does the object store do?

- Stores metadata and data
- Metadata stored in *metastore*
- Records in metastore have UUIDs that point to the data that belongs to
  that record
- Records in metastore correspond to "data sources": logical collections
  of data (e.g. observations at specific site and inlet height, for a
  specific gas, with a specific instrument)
- Tracks what raw files have been standardised
  - stores hash of files added
  - idea is that hashes can be checked before data is processed
  - this is somewhat incompatible with versioning: we don't know what
    files have been added to a specific version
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


