OpenGHG is a framework to standardise, store, analyse and visualise gas species and ancillary data. This has been built around collecting together details needed to be able to run a top-down inversion model to produce emissions estimates.

At a high level, its flow is:

```text
External data → standardise → typed store/object store → search/retrieve → analysis/transform/export
```

Its main areas are:

- `standardise/`: parsers and converters for many source formats — surface and column observations, fluxes, footprints, meteorology, boundary conditions, and model output — into OpenGHGs common data/metadata conventions.
- `transform/`: parsers for databases - includes regridding and source-specific transformations for fluxes and boundary conditions into OpenGHGs common data/metadata conventions. Similar to standardise but allows creation of many different datasources based on inputs.
- `store/` and `objectstore/`: data-type-specific stores (`ObsSurface`, `Flux`, `Footprints`, `BoundaryConditions`, etc.), backed by an object store plus metadata index. This supports versioning, metadata queries, updates, and integrity checks.
- `retrieve/`: searches the local configured stores and currently fetches supported remote sources such as ICOS, CEDA, and ECMWF.
- `analyse/`: aligns datasets in time/space and performs model-oriented operations, notably combining atmospheric transport footprints with emissions fluxes to produce modelled observations.
- `datapack/`: packages exported data, currently for observation data (obspack)
- `dataobjects/`: user-facing layer of lightweight containers that group an xarray.Dataset with its OpenGHG metadata for retrieval from an object store
- `storage/`: lower-level storage machinery.
- `util/`: configuration, validation, units, species/site/inlet normalisation, logging, download, and CLI helpers.

# Storing data

Submodules: `standardise`, `transform`, `store`, `objectstore`, `storage`, `retrieve`

## Object store

The object store is currently the main mechanism for storing data. On a local system this is typically a folder where the formatted data is saved, alongside additional details.

Users can add to and read from multiple object stores. Multiple users can also access individual object stores.

### Creating a new object store or accessing an existing one

Submodules: `util._cli`, `util._user`

To create a new object store or access an existing one, this is currently set up using the `openghg` command line interface with the `--quickstart` flag.

This creates an `.openghg/openghg.conf` file which contains the configuration details for local object stores. This includes the path to each store, the short name for the object store (the `store` name) and the internally set permissions ("r" or "rw"). Note the permissions do not necessarily correspond to the user's own permissions associated with the folder but are used to indicate whether you expect to be able to write to a given object store.

The first time the `openghg --quickstart` command is run will set up a new user object store. By default, this creates a new folder in the user's home area called "openghg_store" with a `store` name of "user". Running this again, allows additional object stores to be created or to access existing object stores.

Current tutorial details:
 - [Managing object stores](https://github.com/openghg/openghg/blob/devel/doc/source/tutorials/local/Managing_object_store/Managing_object_stores.rst)
 - [Changing object store [path]](https://github.com/openghg/openghg/blob/devel/doc/source/tutorials/local/Managing_object_store/Changing_object_store.rst)

For more details see: [Object store section](https://github.com/openghg/openghg/wiki/Object-store).

## Data types

Storing data is currently built around the concept of data types, where each data type represents an expected data format. Each data type is expected to be associated within a minimum set of key words which can be used to describe this.

This includes:

 - "surface" - Species concentration data. This includes all data measured from a fixed location such as an in-situ site (including tall tower) or using flasks. This will be 1D on the time axis. Typically per site, height and species.
 - "column" - Species concentration data across a vertical column. This includes data from satellites and ground-based. This has a more complex categorisation depending on whether this is stationary or mobile. Typically per species, platform but also different details for satellite (e.g. selection) and site (e.g. site name).
 - "flux" - Flux or emissions map for a given species within a given area. This is quantified for a given time period and across a 2D (lat, lon) or 3D (lat, lon, height) map. Typically per species, domain (area) and flux sector.
 - "flux_timeseries" - Flux or emissions total values across a region for each time point. This will be 1D on the time axis. Typically per species, region/domain and flux sector.
 - "footprints" - Source receptor sensitivity maps. This is used quantify the sensitivity at a given location (where a measurement site is located) from the surrounding area. This is quantified for a given time period and across a 2D (lat, lon) or 3D (lat, lon, height) map. Typically per site, height, domain (area), model and sometimes species.
 - "boundary_conditions" - Concentration values for the vertical curtains at the edges of a domain. This is often derived from global model output or estimated based on global concentrations. Typically per species, domain and model.
 - "eulerian_model" - Flux or emissions global map for a given species.

Additional data types (not implemented):
 - "mobile" - Species concentration data for non-stationary instrumentation. This would include data from aircraft, cars, ships, drones and would only differ from "surface" in that the location changes.

Each data type is built around a specific class (typically the same as the data_type name in CamelCase) which is a subclass of BaseStore.

For more details see: [Data types and store framework section](https://github.com/openghg/openghg/wiki/Data-types-and-store-framework)

### Metadata

Metadata is the labeling and informational system by which the data in the object store is categorised. 

For more details on the different forms this takes see: [Metadata section](https://github.com/openghg/openghg/wiki/Metadata).

Current documentation details:
 - [Metadata and attributes [surface only]](https://github.com/openghg/openghg/blob/devel/doc/source/tutorials/local/Adding_data/Metadata_and_attributes.rst)

### Standardisation framework

One way to add data to the object store is to use the standardise framework using the appropriate data type specific standardise function.

For each data type, to support data from different sources, tools are provided to convert the data from that native format into the internally stored openghg format. This is called the source_format and these are used to access the appropriate parse function.

In principle, each parse function within a data type can accept different inputs, though there may be some inputs which every parse function must accept like a filepath to the data.

At the moment each parse function must provide the following output:
 - xarray Dataset containing formatted data and attributes
 - (at least) partial metadata to be stored in reference to the data in the metastore

For more details see: [Standardisation and transform section](https://github.com/openghg/openghg/wiki/Standardise-and-transform)

Current tutorial details:
 - [Adding observation data](https://github.com/openghg/openghg/blob/devel/doc/source/tutorials/local/Adding_data/Adding_observation_data.rst)
 - [Adding ancillary spatial data](https://github.com/openghg/openghg/blob/devel/doc/source/tutorials/local/Adding_data/Adding_ancillary_data.rst)

### Transformation framework

For some data sources, it will be possible to produce multiple different outputs which could be useful to store within the object store. This could include creating flux maps for different regions from a global flux map such as EDGAR.

This works in a similar way to standardise where an appropriate parse function is used based on the data and key word inputs. At the moment, this doesn't link to an explicit source_format but other keywords are used to find the appropriate function.

For more details see: [Standardisation and transform section](https://github.com/openghg/openghg/wiki/Standardise-and-transform)

Current tutorial details:
 - [Creating data from databases](https://github.com/openghg/openghg/blob/devel/doc/source/tutorials/local/Adding_data/Creating_data_from_databases.rst)

### Remote retrieval framework

Data can be retrieved from remote sources including ICOS and CEDA. This is currently largely treated as a separate workflow with some links into the later steps of standardising and storing the data.

For more details see: [Remote retrieval section](https://github.com/openghg/openghg/wiki/Remote-retrieval)

Current documentation details: [Retrieving remote data](https://github.com/openghg/openghg/blob/devel/doc/source/tutorials/local/Exploring_data/Retrieving_remote_data.rst)

### Populate

Populate from the GlobalView ObsPack.

For more details see: **Add more details in a populate wiki section**

Current tutorial details:
- [Explore NOAA ObsPack](https://github.com/openghg/openghg/blob/devel/doc/source/tutorials/local/Exploring_data/Explore_NOAA_ObsPack.rst)

# Retrieving data

Submodules: `retrieve`, `dataobjects`, `plotting`

The object store can be searched using keywords and data retrieved.

Using the search and retrieve method provides the data in the same format as this has been stored.

Using the get functions applies some updates to the data to allow this to run better within an inversion. These methods are also more strict about the data retrieved raising an error is there is ambiguity.

For more details see: [Retrieving data section](https://github.com/openghg/openghg/wiki/Retrieving-data)

Current tutorial details:
- [Searching and plotting](https://github.com/openghg/openghg/blob/devel/doc/source/tutorials/local/Exploring_data/Searching_and_plotting.rst)

# Analysing data

Submodules: `analyse`

One of the purposes of OpenGHG is to bring together the different data inputs typically used for inversions. This includes finding the appropriate associated data to be create the appropriate matrices for this.

The ModelScenario object has been built to allow linking and alignment of the appropriate data.

For more details see:
- [Model scenario section](https://github.com/openghg/openghg/wiki/ModelScenario)
- [Model scenario use cases](https://github.com/openghg/openghg/wiki/UseCases-ModelScenario) 

Current tutorial details:
 - [Comparing with emissions](https://github.com/openghg/openghg/blob/devel/doc/source/tutorials/local/Analysing_data/Comparing_with_emissions.rst)
 - [Working with CO2](https://github.com/openghg/openghg/blob/devel/doc/source/tutorials/local/Analysing_data/Working_with_co2.rst)

# Updating data

Submodules: `dataobjects`

There is some ability to update details surrounding the data within the object store but this is typically the metadata and not the data itself.

For more details see: **Add more details in an updating data wiki section**

Current documentation details: [Managing data](https://github.com/openghg/openghg/blob/devel/doc/source/tutorials/local/Managing_object_store/Managing_data.rst)

*Authors: Members of the OpenGHG team, with Codex (ChatGPT). For summary at the top of the page the assistance level was agent-assisted, the rest was self-written.*