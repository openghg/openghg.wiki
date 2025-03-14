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
### `schema`

#### Description:
Defines the schema for footprint datasets, ensuring consistency and correctness in data storage.

#### Arguments:
  **particle_locations**: Includes particle location variables (True by default).

  **high_spatial_resolution**: Indicates if the footprint has high spatial resolution.

  **time_resolved**: Indicates if the footprint includes "high time resolution" data.

  **short_lifetime**: Indicates if the footprint tracks short-lived species.

#### Details:

*  Standard Footprint Data:
  
   **fp**: Standard footprint variable (time, lat, lon).
  
   **Data Type**: np.floating

* High Spatial Resolution Footprint:

   **fp_low**: Low-resolution footprint (time, lat, lon).

   **fp_high**: High-resolution footprint (time, lat_high, lon_high).

   **Data Type**: np.floating

* High Time Resolution Footprint:

  **fp_HiTRes**: Footprint variable including an additional hourly back dimension (time, lat, lon, H_back).

  **H_back**: Hourly back dimension index.

  **Data Type**: np.floating, np.number

* Particle Location Data:

  **particle_locations_n**, **particle_locations_e**, **particle_locations_s**, **particle_locations_w**: Four-directional particle location data (time, lat, lon, height).

  **height**: Height dimension.

  **Data Type**: np.floating

* Short-Lived Species Tracking:

  **mean_age_particles_n, mean_age_particles_e, mean_age_particles_s, mean_age_particles_w**: Particle age tracking (time, lat, lon, height).
  
  **Data Type**: np.floating

* Coordinate Data Types:
  
  **lat, lon, lat_high, lon_high**: np.floating
  
  **time**: np.datetime64

#### Returns: object defining the expected structure of footprint datase

### `validate_data`

#### Description:
Validates an xarray.Dataset against the defined footprint schema.

#### Arguments:
  **data**: The dataset to validate.
  **particle_locations**, **high_spatial_resolution**, **time_resolved**, **short_lifetime**: Processing options.

#### Details:
* Calls Footprints.schema() to retrieve the expected schema.
* Uses data_schema.validate_data(data) to enforce constraints.
* Ensures the dataset contains required variables and follows expected dimensions.
* Raises an error if variables are missing or formatted incorrectly.

#### Returns: None, raises ValueError if schema fails

Dependent on the type of footprint

## Boundary conditions

## Eulerian Model

*Not implemented yet*

