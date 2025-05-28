# Standardise
The standardised framework consists of different APIs for users to interact. Each API is configured to handle specific data types. Below is the list of data types handled in OpenGHG.
>NOTE: Click on the following API's to learn more
* Surface - [`standardise_surface`](https://github.com/openghg/openghg/wiki/Standardisation-API's#1-standardisation-of-surface-data)
* Column - [`standardise_column`](https://github.com/openghg/openghg/wiki/Standardisation-API's#2-standardisation-of-column-data)
* Boundary Conditions - [`standardise_bc`](https://github.com/openghg/openghg/wiki/Standardisation-API's#3-standardisation-of-boundary-conditions-data)
* Footprints - [`standardise_footprints`](https://github.com/openghg/openghg/wiki/Standardisation-API's#3-standardisation-of-footprints-data)
* Flux - [`standardise_flux`](https://github.com/openghg/openghg/wiki/Standardisation-API's#3-standardisation-of-flux-data)
* Eulerian - [`standardise_eulerian`](https://github.com/openghg/openghg/wiki/Standardisation-API's#3-standardisation-of-eulerian-data)
* Flux Timeseries - [`standardise_flux_timeseries`](https://github.com/openghg/openghg/wiki/Standardisation-API's#7-standardisation-of-flux-timeseries-data)


We have a generalised standardised function, based on the `data_type,` it decides which class of above-listed data types to be invoked.
To know more about these storage classes, please refer to ["link to store module"]

# Transform

The transform function is used to read the emissions/flux database directly and perform relevant transformations on the Edgar data to store it in the object store.
We have these edgar known versions "v432", "v50", "v60", "v70", "v80".

# Additional processes

## Determining time period

Submodules: `openghg.store._infer_time.py`

At the moment, there are distinct metadata values to describe the associated time periods for each point for observation data and other data types. These are `sampling_period` (for observation data) and `time_period` (other time-based data types).

The `sampling_period` value should be described within input observation data, supplied by the user or is sometimes estimated. This is the literal time the air was sampled in order to determine the measurement concentration.

The `time_period` value describes the time period that the other data types represent e.g. footprints can be two-hourly or hourly, flux could be monthly or yearly etc. We would often (though not always) expect that this data is on a regular frequency (`continuous`) meaning this can be inferred from the time points within the data.

*Add descriptor for this workflow*

### Known issues/questions

 - For `time_period` we should allow this to be stored in the metadata as "varies" when this is appropriate and should aim to not add a default numerical value for this as this may be confusing later on if it's not clear where this originated.

