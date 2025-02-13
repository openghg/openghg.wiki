When adding data to the object store, we currently need to be able to convert this to the understood local format for the data type.

# Data conversion

This is often handled through the standardise and transform framework which use the underlying parse function framework to produce a "parsed" output. Within the data type classes this is checked against the defined internal standard using the `.validate_data` method mentioned below.

For the remote retrieval functions, this is not checked against an internal standard at the moment.

# Schema

The internal data format is loosely defined via a `.schema()` static method available on all data type classes and can be checked using the `.validate_data()` static method. In all cases at the moment the data is expected to be an xarray Dataset.

## ObsSurface

## ObsColumn

## Flux

## Footprint

Dependent on the type of footprint

## Boundary conditions

## Eulerian Model

*Not implemented yet*

