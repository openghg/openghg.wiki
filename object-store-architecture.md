
# Table of Contents

1.  [What does the object store do?](#org0b20291)
2.  [Current components of the object store](#orgced0e20)
    1.  [`Metastore`](#org7424a1e)
    2.  [`Datasource`](#org6321078)
    3.  [`_BaseStore`](#org612e46e)
    4.  [`DataManager`](#orgfcabd54)
    5.  [`Store` and `LocalZarrStore`](#org4321e5f)
3.  [Refining `Store` and `LocalZarrStore`](#org176c72e)
    1.  [Proposed `Store`](#orgf77bb7c)
    2.  [Protocol for netCDF-like data](#org76608b3)
    3.  [Proposed `VersionedStore` ABC](#org083e09a)
    4.  [Implementation of `VersionedStore`: `SimpleVersionedStore`](#org0886f03)
    5.  [How `Datasource` would use `VersionedStore`](#org7d33a71)
4.  [Proposed Object Store functionality](#orgc21a93a)
    1.  [Terminology](#org2560ca2)
    2.  [Core functionality: CRUD operations](#orgc368922)
    3.  [Ensuring uniqueness of MDDPs](#orgb3e742d)
    4.  [Non-core functionality](#orgab0dfdd)
        1.  [Storing auxiliary data](#orgf1e299c)
        2.  [Configuration/organization of metastore, files, datasources](#org3d89a88)
        3.  [Managing data with a time dimension](#org6b99e45)
        4.  [Versioning](#org89ca350)
        5.  [Permissions](#orge90251a)
    5.  [User interface](#orgea2a268)
    6.  [Things the object store does **not** do](#orgfb0abea)
5.  [Proposed Object Store architecture](#org5bbbbae)
    1.  [Guide to class diagrams](#org508681c)
    2.  [Two key components: metastore and `Datasource`](#orgcb87576)
        1.  [metastore](#orga9e0a8b)
        2.  [`Datasource`](#org76ff900)
    3.  [`ObjectStore` class](#org549d503)
    4.  [`DataObject` and `DataObjectContainer`](#org9a0f77c)
        1.  [`DataObject`](#org3898f7d)
        2.  [`DataObjectContainer`](#orgf67a3ce)



<a id="org0b20291"></a>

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


<a id="orgced0e20"></a>

# Current components of the object store


<a id="org7424a1e"></a>

## `Metastore`


<a id="org6321078"></a>

## `Datasource`

-   has function for adding data to `LocalZarrStore`
-   has metadata that mostly mirrors the metastore record for that datasource
-   produces UUIDs on creation
-   manages versions


<a id="org612e46e"></a>

## `_BaseStore`

-   coordinates adding metadata to `Metastore` and data to `Datasources`
-   also base class for data type specific classes that coordinate parsing data and adding data to object store
-   tracks file hashes


<a id="orgfcabd54"></a>

## `DataManager`

-   used for editing metadata and data


<a id="org4321e5f"></a>

## `Store` and `LocalZarrStore`

-   manages zarr stores containing data
-   also manages versions
-   has functions for adding and deleteing data


<a id="org176c72e"></a>

# Refining `Store` and `LocalZarrStore`

-   The `Store` ABC has CRUD operation for storing data, as well as methods for handling versions
-   Separating the CRUD operations and the versioning operations into two simpler classes could make the structure clearer.


<a id="orgf77bb7c"></a>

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


<a id="org76608b3"></a>

## Protocol for netCDF-like data

Currently we store data so that it can be added from and retrieved as an `xr.Dataset`.
So the data has variables, coordinates, dimensions, and attributes.
Allowing some basic operations like renaming variables, and modifying attributes, without loading the data into memory and overwriting the existing data would be useful.

A protocol that defines `rename` and reading/writing attributes would encode this behaviour without making it a strict requirement of `Store`.
(Although maybe we want it to be part of the `Store` ABC.)


<a id="org083e09a"></a>

## Proposed `VersionedStore` ABC

This would be similar to the existing `Store` ABC


<a id="org0886f03"></a>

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


<a id="org7d33a71"></a>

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


<a id="orgc21a93a"></a>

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


<a id="org2560ca2"></a>

## Terminology

We will use &ldquo;MDDP&rdquo; to mean &ldquo;metadata/data pair&rdquo;.

For a MDDP stored in the object store, this is essentially synonymous with &ldquo;datasource&rdquo;, but since we have a `Datasource` class that primarily stores data, we&rsquo;ll use MDDP for clarity.


<a id="orgc368922"></a>

## Core functionality: CRUD operations

The core storage functionality of the object store should include:

-   creating a new MDDP: given a MDDP (e.g. produced by standardisation), store that in the object store for later retrieval
-   retrieve MDDPs: return stored MDDPs matching a search query
-   updated stored MDDP: update metadata/data of a MDDP stored in the object store
-   delete stored MDDP: delete metadata and data, any other artefacts

Note: we may not use these names exactly.


<a id="orgb3e742d"></a>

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


<a id="orgab0dfdd"></a>

## Non-core functionality


<a id="orgf1e299c"></a>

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


<a id="org3d89a88"></a>

### Configuration/organization of metastore, files, datasources

-   Is metadata for each data type stored in a separate database? Or are they all &ldquo;tables&rdquo; in a single database? (More generally, what type of database is used?)
-   What type of `Datasource` is used for each data type? (e.g. do we want to resolve conflicts differently for flux and obs. data?)
-   Where is metadata for `Datasources` store?
-   Where is auxiliary data stored?
-   How will the configuration of an object store be specified?


<a id="org6b99e45"></a>

### Managing data with a time dimension

Since we may want to store unstructured (&ldquo;generic&rdquo;) data, we can&rsquo;t assume that all data has a time coordinate.
(Or even that all data is netCDF, zarr, or `xr.Dataset`.)

So managing data with a time dimension shouldn&rsquo;t necessarily be part of the interface for the object store.

On the other hand, in our current set-up, the most accurate information about what times we have data for is stored in `Datasource`.
It would be convenient for `start_time` and `end_time` to be handled by the object store.


<a id="org89ca350"></a>

### Versioning

Similar to managing data with a time dimension, we can&rsquo;t necessarily assume that all of our data has versions.

On the other hand, if our data does have versions, we want the implementation of versioning to be hid from the user.


<a id="orge90251a"></a>

### Permissions

This is probably best implemented closed to the &ldquo;presentation&rdquo; layer. But, the object store could store a document mapping user IDs to permissions as an auxiliary file.


<a id="orgea2a268"></a>

## User interface

In this context, &ldquo;user&rdquo; mostly means &ldquo;domain layer code&rdquo;.

-   create/update: should accept metadata as dict, data as `xr.Dataset`, or an object that satisfies the `HasMetadataAndData` protocol
-   retrieve: could return `DataObject` objects, which act as a dictionary of metadata, with additional methods to get data

How should we specify what MDDP should be updated or deleted?

-   one option is to have functions that accept search terms as well as the metadata/data to update with
-   another option is to have the `DataObjects` returned by retrieve have methods for updating and deleting themselves


<a id="orgfb0abea"></a>

## Things the object store does **not** do

-   format metadata or data (formatting metadata keys, or storage details like chunking, compressions is okay)


<a id="org5bbbbae"></a>

# Proposed Object Store architecture


<a id="org508681c"></a>

## Guide to class diagrams

-   A class diagram is composed of three boxes:
    -   top: class name, possibly with annotations like &ldquo;Abstract&rdquo; or &ldquo;Interface&rdquo;
    -   middle: attributes (instance variables)
    -   bottom: methods
-   Attributes and methods can have arguments, with optional types and return types. The types don&rsquo;t look exactly like Python types, but should be understandable.
-   Attributes and methods can be annotated:
    -   &ldquo;+&rdquo; at the start means it is public; this isn&rsquo;t relevant for Python, so we&rsquo;ll omit it
    -   &ldquo;-&rdquo; at the start means it is private; in Python, we usually put an underscore at the start of the name, so we&rsquo;ll omit this too
    -   abstract methods are in italics
    -   static methods are underlined

    classDiagram
       class MyClass{
       +my_public_attribute
       all_attributes_are_public_in_python
       -my_private_attribute
       _this_is_private_in_python_by_convention
       some_abstract_method()*
       some_static_method()$
       +a_public_method()
       -_a_private_method()
       }


<a id="orgcb87576"></a>

## Two key components: metastore and `Datasource`


<a id="orga9e0a8b"></a>

### metastore

We already have an interface for this, the `Metastore` abstract base class.

    ---
      config:
        class:
          hideEmptyMembersBox: true
    ---
    classDiagram
       namespace Types{
          class SearchTerms
          class Metadata
          class QueryResults
          class Key
       }
       class MetaStore{
          <<Abstract>>
          search(search_terms: SearchTerms) QueryResults*
          insert(metadata: Metadata)*
          delete(metadata: Metadata, delete_one: bool)*
          update(where: SearchTerms, to_update: Metadata, to_delete: Iterable[Key])*
          select(key: Key) list[Any]
       }
       class TinyDBMetaStore{
          _db: tinydb.TinyDB
          __init__(database: tinydb.TinyDB)
       }
       MetaStore<|..TinyDBMetaStore

Notes:

-   `TinyDBMetaStore` does a lot of work processing `SearchTerm` inputs, and part of this work is done in the `_search_helpers.py` module. This should probably be reconsidered; ideally we would have a standard format for search terms (like our current dictionary with special meanings for list and dict) and then the translation for `TinyDB` (or whatever database we use) should be done on the data layer.
-   We aren&rsquo;t showing a lot of private methods from `TinyDBMetaStore`
-   Key point: the `__init__` method is not specified in `MetaStore`, which gives us flexibility in how concrete implementations of `MetaStore` are created. In `_classic_metastore.py`, we have a function `open_metastore` that creates a `TinyDBMetaStore` object.


<a id="org76ff900"></a>

### `Datasource`

We have a class for this, which is fairly complicated.

Here is a proposed ABC:

    classDiagram
       class Datasource{
          <<Abstract>>
          add(data, kwargs)*
          get(kwargs)*
          delete()*
       }
       class Timed{
       <<Protocol>>
          has_data_between(start_date, end_date) bool*
       }
       class Versioned{
       <<Protocol>>
          versions: list[VersionType]*
          current_version: VersionType*
          parent_version: VersionType*
          create_version(v: VersionType, checkout: bool, copy_current: bool)*
          checkout_version(v: VersionType)*
       }
       class DatasourceFactory~Datasource~{
          <<Abstract>>
          create(uuid: UUID) Datasource*
          load(uuid: UUID) Datasource*
       }

Here are some implementations.

First, an in-memory datasource that stores lists of any type of data.

    UUID = str
    Data = Any
    
    
    class InMemoryDatasource(Datasource):
        datasources: dict[UUID, list[Data]] = {}  # class variable to hold data from all instances
    
        def __init__(self, uuid: UUID, data: list[Data] | None = None) -> None:
            self.uuid = uuid
            self.data = data or []  # set self.data to empty list if none is passed
    
        def _save(self) -> None:
            InMemoryDatasource.datasources[self.uuid] = self.data
    
        @classmethod
        def _load(cls, uuid: UUID) -> Self:
            try:
                data = InMemoryDatasource.datasources[self.uuid]
            except KeyError:
                raise LookupError(f"No datasource with UUID {uuid} found.")
            else:
                return cls(uuid, data)
    
        def add(self, data: Data) -> None:
            self.data.append(data)
            self._save()
    
        def get(self) -> list[Data]:
            return [d for d in self.data]  # return a view of the data
    
        def delete(self) -> None:
            self.data = []
            del InMemoryDatasource.datasources[self.uuid]
    
    
    class InMemoryDatasourceFactory(DatasourceFactory[InMemoryDatasource]):
        def create(uuid: UUID) -> InMemoryDatasource:
            if uuid in InMemoryDatasource.datasources:
                raise ValueError(f"Datasource with UUID {uuid} already exists.")
            ds = InMemoryDatasource(uuid=uuid)
            ds._save()
            return ds
    
        def load(uuid: UUID) -> InMemoryDatasource:
            return InMemoryDatasource._load(uuid=uuid)

Next, a `Timed` datasource that stores a `xr.Dataset` in-memory.

    UUID = str
    Data = xr.Dataset
    
    
    class InMemoryTimedDatasource(Datasource, Timed):
        datasources: dict[UUID, Data] = {}  # class variable to hold data from all instances
    
        def __init__(self, uuid: UUID, data: Data | None = None) -> None:
            self.uuid = uuid
            self.data = data or xr.Dataset()  # set self.data to empty list if none is passed
    
        def _save(self) -> None:
            InMemoryTimedDatasource.datasources[self.uuid] = self.data
    
        @classmethod
        def _load(cls, uuid: UUID) -> Self:
            try:
                data = InMemoryTimedDatasource.datasources[self.uuid]
            except KeyError:
                raise LookupError(f"No datasource with UUID {uuid} found.")
            else:
                return cls(uuid, data)
    
        def add(self, data: Data) -> None:
            self.data = xr.concat([self.data, data], dim="time").sortby("time").drop_duplicates("time")
            self._save()
    
        def get(self, start_date, end_date) -> xr.Dataset:
            return self.data.sel(time=slice(start_date, end_date)).copy()
    
        def delete(self) -> None:
            self.data = []
            del InMemoryTimedDatasource.datasources[self.uuid]
    
        def has_data_between(start_date, end_date) -> bool:
            return bool(self.get(start_date, end_date))
    
    
    class InMemoryTimedDatasourceFactory(DatasourceFactory[InMemoryTimedDatasource]):
        def create(uuid: UUID) -> InMemoryTimedDatasource:
            if uuid in InMemoryTimedDatasource.datasources:
                raise ValueError(f"Datasource with UUID {uuid} already exists.")
            ds = InMemoryTimedDatasource(uuid=uuid)
            ds._save()
            return ds
    
        def load(uuid: UUID) -> InMemoryTimedDatasource:
            return InMemoryTimedDatasource._load(uuid=uuid)

To illustrate the use of the `DatasourceFactory`, let&rsquo;s make a datasource that stores `xr.Dataset` data on disk as netCDF files.

    UUID = str
    Data = xr.Dataset
    
    
    class NetCDFDatasource(Datasource, Timed):
        def __init__(self, uuid: UUID, bucket: Path, data: Data | None = None) -> None:
            self.uuid = uuid
            self.bucket = bucket
            self.data = data or xr.Dataset()  # set self.data to empty list if none is passed
    
        @staticmethod
        def _make_data_path(uuid: UUID, bucket: str | Path) -> Path:
            if isinstance(bucket, str):
                bucket = Path(bucket)
            return bucket / f"{uuid}.nc"
    
        @property
        def _data_path(self) -> Path:
            return self._make_data_path(self.bucket, self.uuid)
    
        def _save(self) -> None:
            self.data.to_netcdf(self._data_path)
    
        @classmethod
        def _load(cls, uuid: UUID, bucket: str | Path) -> Self:
            try:
                data_path = self._make_data_path(uuid, bucket)
                data = xr.open_dataset(data_path)
            except FileNotFoundError:
                raise LookupError(f"No datasource with UUID {uuid} found.")
            else:
                bucket = data_path.parent
                return cls(uuid, bucket, data)
    
        def add(self, data: Data) -> None:
            self.data = xr.concat([self.data, data], dim="time").sortby("time").drop_duplicates("time")
            self._save()
    
        def get(self, start_date, end_date) -> xr.Dataset:
            return self.data.sel(time=slice(start_date, end_date)).copy()
    
        def delete(self) -> None:
            self.data.close()
            self.data = xr.Dataset()
            self._data_path.unlink()
    
        def has_data_between(start_date, end_date) -> bool:
            return bool(self.get(start_date, end_date))
    
    
    class NetCDFDatasourceFactory(DatasourceFactory[NetCDFDatasource]):
        def __init__(self, bucket: str | Path) -> None:
            if isinstance(bucket, str):
                self.bucket = Path(bucket)
            else:
                self.bucket = bucket
    
        def create(uuid: UUID) -> NetCDFDatasource:
            if NetCDFDatasource._make_data_path(uuid, self.bucket).exists():
                raise ValueError(f"Datasource with UUID {uuid} already exists in bucket {self.bucket}.")
            ds = NetCDFDatasource(uuid=uuid, bucket=self.bucket)
            ds._save()
            return ds
    
        def load(uuid: UUID) -> NetCDFDatasource:
            return NetCDFDatasource._load(uuid=uuid, bucket=self.bucket)

Using the factories, we can create and load datasources in a uniform way:

    factory1 = InMemoryTimedDatasourceFactory()
    factory2 = NetCDFDatasourceFactory(bucket=Path.home() / "my_data")
    
    ds1 = factory1.create(uuid="abc123")
    ds2 = factory2.create(uuid="xyz789")

Notes:

-   The `_save` and `_load` methods are not part of the ABC because not all methods require them. In particular, `zarr` writes data immediately. A simpler example would be `InMemoryDatasource` where the objects have no `data` attribute, and instead use `InMemoryDatasource.datasources` directly.
-   In all of these examples, the `Data` can be extended, either by concatenating datasets or appending to (or extending) a list.
-   In general, `Datasource` should be generic in the type of `Data`. In some cases, &ldquo;adding&rdquo; data might just mean overwriting the existing data, but that is up to the definition of `Data`.
-   Our main version of `Datasource` uses a `Store` class as its `Data`.
-   Maybe `Datasource` should be reserved for a more specific use. Here it is essentialy an object that loads and stores data based on a UUID. This could be useful for storing all sorts of data, like config files, etc.


<a id="org549d503"></a>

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


<a id="org9a0f77c"></a>

## `DataObject` and `DataObjectContainer`


<a id="org3898f7d"></a>

### `DataObject`

-   holds single metadata record and corresponding datasource
-   acts like a dictionary of metadata, but can include metadata from datasource
-   created and returned from searches by `ObjectStore`
-   can be updated, deleted


<a id="orgf67a3ce"></a>

### `DataObjectContainer`

-   container class for `DataObjects`
-   `SearchResults` and `DataManager` can subclass `DataObjectContainer`

