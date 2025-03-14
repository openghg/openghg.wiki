When adding data to the object store, we currently need to be able to convert this to the understood local format for the data type.

# Data conversion

This is often handled through the standardise and transform framework which use the underlying parse function framework to produce a "parsed" output. Within the data type classes this is checked against the defined internal standard using the `.validate_data` method mentioned below.

For the remote retrieval functions, this is not checked against an internal standard at the moment.

# Schema

The internal data format is loosely defined via a `.schema()` static method available on all data type classes and can be checked using the `.validate_data()` static method. In all cases at the moment the data is expected to be an xarray Dataset.

## ObsSurface
### `schema`

#### Description:
Defines a schema for surface observation datasets, including expected dimensions and data types.

#### Arguments:
  **species**: The observed atmospheric species.

#### Details:

*   Uses define_species_label(species)[0] to standardize the species name.
*   Defines data_vars to map species to the "time" dimension.
*   Specifies data types (dtypes):
*   Species data: np.floating
*   Time data: np.datetime64

#### Returns: DataSchema object to enforce these constraints.

### `validate_data`

#### Description:
Validates an xarray.Dataset against the defined schema.

#### Arguments:
  **data**: Dataset to validate.
  **species**: The observed atmospheric species.

#### Details:
* Calls ObsSurface.schema(species) to retrieve the expected schema.
* Uses data_schema.validate_data(data) to ensure the dataset conforms.
* Ensures the dataset includes mandatory variables and expected dimensions.
* Checks `data_vars`, `dims` and `dtypes`
* If validation fails, a ValueError is raised with details about the discrepancy.

#### Returns: None, raises ValueError if schema fails

## ObsColumn

## Flux

## Footprint

Dependent on the type of footprint

## Boundary conditions

## Eulerian Model

*Not implemented yet*

