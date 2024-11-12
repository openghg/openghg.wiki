
# Table of Contents

1.  [What does the object store do?](#org458c945)
2.  [Current components of the object store](#org74bd52c)
    1.  [`Metastore`](#org6eb14d4)
    2.  [`Datasource`](#org5c002b9)
    3.  [`_BaseStore`](#org2708177)
    4.  [`DataManager`](#org847e7fe)
    5.  [`Store` and `LocalZarrStore`](#orgf36e6fd)
3.  [Refining `Store` and `LocalZarrStore`](#org11211c4)
    1.  [Proposed `Store`](#org3e39920)
    2.  [Protocol for netCDF-like data](#org3e3f3a8)
    3.  [Proposed `VersionedStore` ABC](#org6733cec)
    4.  [Implementation of `VersionedStore`: `SimpleVersionedStore`](#orgbfc35c3)
    5.  [How `Datasource` would use `VersionedStore`](#org88fd586)
4.  [Proposed Object Store functionality](#org467d60c)
    1.  [Terminology](#org6b17d49)
    2.  [Core functionality: CRUD operations](#org3acf2d1)
    3.  [Ensuring uniqueness of MDDPs](#orgc02dce2)
    4.  [Non-core functionality](#orge4c9c7b)
        1.  [Storing auxiliary data](#org5ad6e3f)
        2.  [Configuration/organization of metastore, files, datasources](#orgd901632)
        3.  [Managing data with a time dimension](#org3be285d)
        4.  [Versioning](#org0d3918e)
        5.  [Permissions](#org02e7345)
    5.  [User interface](#org2d88c1d)
    6.  [Things the object store does **not** do](#org42f2047)
5.  [Proposed Object Store architecture](#org7082227)
    1.  [Two key components: metastore and `Datasource`](#org3876490)
        1.  [metastore](#org352addf)
        2.  [`Datasource`](#org8f65dcf)
    2.  [`ObjectStore` class](#org5026bfc)
    3.  [`DataObject` and `DataObjectContainer`](#org63e8a4a)
        1.  [`DataObject`](#orgcb649e4)
        2.  [`DataObjectContainer`](#org4f9a81c)



<a id="org458c945"></a>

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


<a id="org74bd52c"></a>

# Current components of the object store


<a id="org6eb14d4"></a>

## `Metastore`


<a id="org5c002b9"></a>

## `Datasource`

-   has function for adding data to `LocalZarrStore`
-   has metadata that mostly mirrors the metastore record for that datasource
-   produces UUIDs on creation
-   manages versions


<a id="org2708177"></a>

## `_BaseStore`

-   coordinates adding metadata to `Metastore` and data to `Datasources`
-   also base class for data type specific classes that coordinate parsing data and adding data to object store
-   tracks file hashes


<a id="org847e7fe"></a>

## `DataManager`

-   used for editing metadata and data


<a id="orgf36e6fd"></a>

## `Store` and `LocalZarrStore`

-   manages zarr stores containing data
-   also manages versions
-   has functions for adding and deleteing data


<a id="org11211c4"></a>

# Refining `Store` and `LocalZarrStore`

-   The `Store` ABC has CRUD operation for storing data, as well as methods for handling versions
-   Separating the CRUD operations and the versioning operations into two simpler classes could make the structure clearer.


<a id="org3e39920"></a>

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


<a id="org3e3f3a8"></a>

## Protocol for netCDF-like data

Currently we store data so that it can be added from and retrieved as an `xr.Dataset`.
So the data has variables, coordinates, dimensions, and attributes.
Allowing some basic operations like renaming variables, and modifying attributes, without loading the data into memory and overwriting the existing data would be useful.

A protocol that defines `rename` and reading/writing attributes would encode this behaviour without making it a strict requirement of `Store`.
(Although maybe we want it to be part of the `Store` ABC.)


<a id="org6733cec"></a>

## Proposed `VersionedStore` ABC

This would be similar to the existing `Store` ABC


<a id="orgbfc35c3"></a>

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


<a id="org88fd586"></a>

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


<a id="org467d60c"></a>

# Proposed Object Store functionality

The main purpose of the Object Store should be to store data and metadata, so that the data can be retrived by searching metadata.

Once an `ObjectStore` object has been created, it should act as if the metadata and data are stored in memory.
Specifically, code that uses an `ObjectStore` object shouldn&rsquo;t need to deal with file paths, UUIDs (except as a convenient way to select metadata/data),
or opening the metastore or `Datasource` objects directly.

This means that the implementation of `ObjectStore` is isolated from how it is used. In particular, we can test generic operations on the `ObjectStore` using an in-memory metastore and in-memory `Datasources`.

The object store is essentially the &ldquo;storage layer&rdquo; of OpenGHG. A typical architecture for applications is split into three levels:

1.  The &ldquo;presentation&rdquo; layer: user interface, displaying information, e.g. `search_`, `get_`, `standardise_` functions
2.  The &ldquo;domain&rdquo; layer: domain specific logic, e.g. parsers, metadata handling, data schemas, standardising data, transforming data
3.  The &ldquo;storage&rdquo; layer:


<a id="org6b17d49"></a>

## Terminology

We will use &ldquo;MDDP&rdquo; to mean &ldquo;metadata/data pair&rdquo;.

For a MDDP stored in the object store, this is essentially synonymous with &ldquo;datasource&rdquo;, but since we have a `Datasource` class that primarily stores data, we&rsquo;ll use MDDP for clarity.


<a id="org3acf2d1"></a>

## Core functionality: CRUD operations

The core storage functionality of the object store should include:

-   creating a new MDDP: given a MDDP (e.g. produced by standardisation), store that in the object store for later retrieval
-   retrieve MDDPs: return stored MDDPs matching a search query
-   updated stored MDDP: update metadata/data of a MDDP stored in the object store
-   delete stored MDDP: delete metadata and data, any other artefacts

Note: we may not use these names exactly.


<a id="orgc02dce2"></a>

## Ensuring uniqueness of MDDPs

Currently we use `datasource_lookup` to decide if incoming data belongs with an existing MDDP, or should be stored as a new MDDP.

This does not need to be intrinsic to the object store: it can sit in the &ldquo;domain&rdquo; layer.

The implementation could:

1.  use search on a selected set of keys to see if any matching MDDPs are stored.
2.  If no matching MDDPs are found, tell the object store to `create` a new MDDP
3.  If a single matching MDDP is found, tell the object store to `update` that MDDP
4.  If multiple matching MDDPs are found, raise a `DatasourceLookupError`

One catch is that we currently store a &ldquo;metakey config&rdquo; in the object store that is used by `datasource_lookup`.
We address this in the next section.


<a id="orge4c9c7b"></a>

## Non-core functionality


<a id="org5ad6e3f"></a>

### Storing auxiliary data

Our current object store has features beyond this core funtionality:

-   storing the &ldquo;metakeys&rdquo; config
-   storing hashes of files previously stored
-   storing copies of raw data files

Other things we might want to include:

-   storing log files
-   storing user permissions for the object store

Where possible, this logic should be outside the object store.
To facilitate this, we can have the object store provide &ldquo;auxiliary&rdquo; storage.

For instance, `datasource_lookup` could do something like `metakeys = object_store.aux["metakey_config"]`
Or perhaps

    object_store = get_object_store(...)
    
    with object_store.aux["metakey_config"] as f:
        metakeys = json.load(f)

or

    object_store = get_object_store(...)
    
    with open(object_store.aux["metakey_config"], "r") as f:
        metakeys = json.load(f)


<a id="orgd901632"></a>

### Configuration/organization of metastore, files, datasources

-   Is metadata for each data type stored in a separate database? Or are they all &ldquo;tables&rdquo; in a single database? (More generally, what type of database is used?)
-   What type of `Datasource` is used for each data type? (e.g. do we want to resolve conflicts differently for flux and obs. data?)
-   Where is metadata for `Datasources` store?
-   Where is auxiliary data stored?
-   How will the configuration of an object store be specified?


<a id="org3be285d"></a>

### Managing data with a time dimension

Since we may want to store unstructured (&ldquo;generic&rdquo;) data, we can&rsquo;t assume that all data has a time coordinate.
(Or even that all data is netCDF, zarr, or `xr.Dataset`.)

So managing data with a time dimension shouldn&rsquo;t necessarily be part of the interface for the object store.

On the other hand, in our current set-up, the most accurate information about what times we have data for is stored in `Datasource`.
It would be convenient for `start_time` and `end_time` to be handled by the object store.


<a id="org0d3918e"></a>

### Versioning

Similar to managing data with a time dimension, we can&rsquo;t necessarily assume that all of our data has versions.

On the other hand, if our data does have versions, we want the implementation of versioning to be hid from the user.


<a id="org02e7345"></a>

### Permissions

This is probably best implemented closed to the &ldquo;presentation&rdquo; layer. But, the object store could store a document mapping user IDs to permissions as an auxiliary file.


<a id="org2d88c1d"></a>

## User interface

In this context, &ldquo;user&rdquo; mostly means &ldquo;domain layer code&rdquo;.

-   create/update: should accept metadata as dict, data as `xr.Dataset`, or an object that satisfies the `HasMetadataAndData` protocol
-   retrieve: could return `DataObject` objects, which act as a dictionary of metadata, with additional methods to get data

How should we specify what MDDP should be updated or deleted?

-   one option is to have functions that accept search terms as well as the metadata/data to update with
-   another option is to have the `DataObjects` returned by retrieve have methods for updating and deleting themselves


<a id="org42f2047"></a>

## Things the object store does **not** do

-   format metadata or data (formatting metadata keys, or storage details like chunking, compressions is okay)


<a id="org7082227"></a>

# Proposed Object Store architecture


<a id="org3876490"></a>

## Two key components: metastore and `Datasource`


<a id="org352addf"></a>

### metastore

We already have an interface for this, the `Metastore` abstract base class.


<a id="org8f65dcf"></a>

### `Datasource`

-   We have a class for this.
-   We should make an ABC.
-   We should probably have a more specific version that handles data with a time coordinate.


<a id="org5026bfc"></a>

## `ObjectStore` class

-   has an instance of `Metastore`
-   has a `Datasource` &ldquo;factory&rdquo;: a function or class that can create or load `Datasource` objects given a UUID.
    -   other details of create/load are included in the factory function/class
    -   the UUID will be provided by the object store
-   has &ldquo;auxiliary&rdquo; data mapping: maybe this should be implemented as a separate class; it should map names to files, or possible names to data (so manner of storage and retrieval is hidden)
-   CRUD methods:
    -   create: store given MDDP as new entry in metastore, linked to new `Datasource`
        -   although this is implementation specific, at this point, a UUID can be generated and stored in the metadata
        -   the UUID could be in the current form, or could just be the index number generated by `TinyDB` for a new entry
    -   retrieve: given a dictionary of search terms, return a list of stored MDDPs matching the search terms
        -   we should decide on the format for search terms, and then make sure the `Metastore` can interpret them
        -   the items in the list returned should represent both the metadata and data; we propose using a `DataObject`, defined below.
        -   the list holding these items could have additional functionality; see `DataObjectContainer`, defined below.
    -   update: there are (at least) two options here:
        -   have a function that takes the new metadata/data to update with, as well as search terms (possibly a UUID), and then searches for stored MDDPs that match, and then updates them
        -   making updating a method of `DataObject`; the previous option can be implemented as a convenience function.
    -   delete: same options as update


<a id="org63e8a4a"></a>

## `DataObject` and `DataObjectContainer`


<a id="orgcb649e4"></a>

### `DataObject`

-   holds single metadata record and corresponding datasource
-   acts like a dictionary of metadata, but can include metadata from datasource
-   created and returned from searches by `ObjectStore`
-   can be updated, deleted


<a id="org4f9a81c"></a>

### `DataObjectContainer`

-   container class for `DataObjects`
-   `SearchResults` and `DataManager` can subclass `DataObjectContainer`

