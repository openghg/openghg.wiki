
# Table of Contents

1.  [What does the object store do?](#orgb4a74f0)
2.  [Current components of the object store](#orgd07944c)
    1.  [`Metastore`](#org0c591e3)
    2.  [`Datasource`](#org5a456cb)
    3.  [`_BaseStore`](#org1f69128)
    4.  [`DataManager`](#org818c922)
    5.  [`Store` and `LocalZarrStore`](#orgd7bfcba)
3.  [Refining `Store` and `LocalZarrStore`](#org6189290)
    1.  [Proposed `Store`](#orgce6498f)
    2.  [Protocol for netCDF-like data](#org03fc328)
    3.  [Proposed `VersionedStore` ABC](#orgaf2dc35)
    4.  [Implementation of `VersionedStore`: `SimpleVersionedStore`](#org80babed)
    5.  [How `Datasource` would use `VersionedStore`](#orgc3c79b1)



<a id="orgb4a74f0"></a>

# What does the object store do?

-   Stores metadata and data
-   Metadata stored in *metastore*
-   Records in metastore have UUIDs that point to the data that belongs to that record
-   Records in metastore correspond to &ldquo;data sources&rdquo;: logical collections of data (e.g. observations at specific site and inlet height, for a specific gas, with a specific instrument)
-   Tracks what raw files have been standardised
    -   stores hash of files added
    -   idea is that hashes can be checked before data is processed
    -   this is somewhat incompatible with versioning: we don&rsquo;t know what files have been added to a specific version
-   Keeps versions of the data
-   Combines new data with existing


<a id="orgd07944c"></a>

# Current components of the object store


<a id="org0c591e3"></a>

## `Metastore`


<a id="org5a456cb"></a>

## `Datasource`

-   has function for adding data to `LocalZarrStore`
-   has metadata that mostly mirrors the metastore record for that datasource
-   produces UUIDs on creation
-   manages versions


<a id="org1f69128"></a>

## `_BaseStore`

-   coordinates adding metadata to `Metastore` and data to `Datasources`
-   also base class for data type specific classes that coordinate parsing data and adding data to object store
-   tracks file hashes


<a id="org818c922"></a>

## `DataManager`

-   used for editing metadata and data


<a id="orgd7bfcba"></a>

## `Store` and `LocalZarrStore`

-   manages zarr stores containing data
-   also manages versions
-   has functions for adding and deleteing data


<a id="org6189290"></a>

# Refining `Store` and `LocalZarrStore`

-   The `Store` ABC has CRUD operation for storing data, as well as methods for handling versions
-   Separating the CRUD operations and the versioning operations into two simpler classes could make the structure clearer.


<a id="orgce6498f"></a>

## Proposed `Store`

This store does not have versions, so all operations are on one dataset.

-   constructor: load a `Store` object, or create one if it doesn&rsquo;t exist
    -   in memory: just create a store
    -   Zarr store on file: pass a path to `__init__`
-   adding/updating data:
    -   `insert`: add non-conflicting data. On conflict, this could raise an error, or only add non-conflicting times from new data.
    -   `update`: over-write existing values with values in new data. If new data has values at coordinates that aren&rsquo;t in the existing data, this could raise an error, or ignore the values outside the existing coordinates.
    -   `delete_existing`: delete existing data before writing
    -   `upsert`: combination of `insert` and `update`
-   deleting data: delete the data
-   retrieving data:
    -   `get/open`: return full dataset as `xr.Dataset`
    -   `get_times` (or `time` property): just return the times stored in the dataset, as a `pd.DatetimeIndex`
    -   default for `get_times` would be to open the dataset and retrieve the times; ideally, a faster method would be implemented
-   `copy`: copy `Store` to a new `Store` object
    -   this is important for versioning
    -   default version could be:
        1.  load data into memory
        2.  create a new store
        3.  insert data into new store
    -   if possible, a more efficient version could be created


<a id="org03fc328"></a>

## Protocol for netCDF-like data

Currently we store data so that it can be added from and retrieved as an `xr.Dataset`.
So the data has variables, coordinates, dimensions, and attributes.
Allowing some basic operations like renaming variables, and modifying attributes, without loading the data into memory and overwriting the existing data would be useful.

A protocol that defines `rename` and reading/writing attributes would encode this behaviour without making it a strict requirement of `Store`.
(Although maybe we want it to be part of the `Store` ABC.)


<a id="orgaf2dc35"></a>

## Proposed `VersionedStore` ABC

This would be similar to the existing `Store` ABC


<a id="org80babed"></a>

## Implementation of `VersionedStore`: `SimpleVersionedStore`

This would manage a dictionary mapping version keys to `Store` objects.
It would be generic in the type of `Store`, so we could define `LocalZarrStore = SimpleVersionedStore[ZarrDirectoryStore]`, where `ZarrDirectoryStore` implements the `Store` interface.

Versions are linearly ordered: `v1`, `v2`, etc.

The operations of `VersionedStore` would be:

-   create version: create a new `Store` object (after the latest version number)
    -   the versioned store should have a &ldquo;root&rdquo; path
    -   versions are stored relative to this &ldquo;root&rdquo; path
    -   this messes up the separation between `VersionedStore` and `Store` slightly&#x2026;
        -   maybe `Store` needs a classmethod to construct a new instance given a &ldquo;version root&rdquo; and &ldquo;version key&rdquo; (by default, it just calls `Store()`, could be overridden in specific cases)
        -   alternatively a `Store` &ldquo;factory function&rdquo; could be provided to create `Store` objects (this might be somewhat complicated)
-   delete version: delete a specified version
-   delete (all): delete all versions and clean-up artefacts (if any)
-   retrieve version: retrieve the `Store` object at the given version
-   copy version A to version B: uses the `Store` copy method to copy one version to another
    -   this will probably just be used to copy the current version to a new version
-   list versions
-   check if version exists


<a id="orgc3c79b1"></a>

## How `Datasource` would use `VersionedStore`

-   `Datasource` would create a `VersionedStore`, with root that combines a bucket and UUID.
-   `Datasource` would interpret the flags passed to `assign_data` and decide:
    -   should a new version be created?
    -   should a new version be empty, or should the current version be copied to the new version?
    -   what mode should be used to add/update data?

