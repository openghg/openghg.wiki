
# Table of Contents

1.  [What does the object store do?](#orge62a50d)
2.  [Current components of the object store](#orgdd8911b)
    1.  [`Metastore`](#org4d8ccf9)
    2.  [`Datasource`](#orgbd33b15)
    3.  [`_BaseStore`](#org2b51fac)
    4.  [`DataManager`](#org18c4a4d)
    5.  [`Store` and `LocalZarrStore`](#org032d959)
3.  [Refining `Store` and `LocalZarrStore`](#org5c1614a)
    1.  [Proposed `Store`](#orgd2ef911)
    2.  [Protocol for netCDF-like data](#orgfa45fb3)
    3.  [Proposed `VersionedStore` ABC](#orge78692d)
    4.  [Implementation of `VersionedStore`: `SimpleVersionedStore`](#org025a858)
    5.  [How `Datasource` would use `VersionedStore`](#org1818767)



<a id="orge62a50d"></a>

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


<a id="orgdd8911b"></a>

# Current components of the object store


<a id="org4d8ccf9"></a>

## `Metastore`


<a id="orgbd33b15"></a>

## `Datasource`

-   has function for adding data to `LocalZarrStore`
-   has metadata that mostly mirrors the metastore record for that datasource
-   produces UUIDs on creation
-   manages versions


<a id="org2b51fac"></a>

## `_BaseStore`

-   coordinates adding metadata to `Metastore` and data to `Datasources`
-   also base class for data type specific classes that coordinate parsing data and adding data to object store
-   tracks file hashes


<a id="org18c4a4d"></a>

## `DataManager`

-   used for editing metadata and data


<a id="org032d959"></a>

## `Store` and `LocalZarrStore`

-   manages zarr stores containing data
-   also manages versions
-   has functions for adding and deleteing data


<a id="org5c1614a"></a>

# Refining `Store` and `LocalZarrStore`

-   The `Store` ABC has CRUD operation for storing data, as well as methods for handling versions
-   Separating the CRUD operations and the versioning operations into two simpler classes could make the structure clearer.


<a id="orgd2ef911"></a>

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


<a id="orgfa45fb3"></a>

## Protocol for netCDF-like data

Currently we store data so that it can be added from and retrieved as an `xr.Dataset`.
So the data has variables, coordinates, dimensions, and attributes.
Allowing some basic operations like renaming variables, and modifying attributes, without loading the data into memory and overwriting the existing data would be useful.

A protocol that defines `rename` and reading/writing attributes would encode this behaviour without making it a strict requirement of `Store`.
(Although maybe we want it to be part of the `Store` ABC.)


<a id="orge78692d"></a>

## Proposed `VersionedStore` ABC

This would be similar to the existing `Store` ABC


<a id="org025a858"></a>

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


<a id="org1818767"></a>

## How `Datasource` would use `VersionedStore`

-   `Datasource` would create a `VersionedStore`, with root that combines a bucket and UUID.
-   `Datasource` would interpret the flags passed to `assign_data` and decide:
    -   should a new version be created?
    -   should a new version be empty, or should the current version be copied to the new version?
    -   what mode should be used to add/update data?
-   `Datasource` would be responsible for deciding what times overlap
    -   could use times exactly as the are
    -   could round times or use nearest-neighbor
    -   could use period or frequency information

