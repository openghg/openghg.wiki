# Standardise

# Transform

# Additional processes

## Determining time period

Submodules: `openghg.store._infer_time.py`

At the moment, there are distinct metadata values to describe the associated time periods for each point for observation data and other data types. These are `sampling_period` (for observation data) and `time_period` (other time-based data types).

The `sampling_period` value should be described within input observation data, supplied by the user or is sometimes estimated. This is the literal time the air was sampled in order to determine the measurement concentration.

The `time_period` value describes the time period that the other data types represent e.g. footprints can be two-hourly or hourly, flux could be monthly or yearly etc. We would often (though not always) expect that this data is on a regular frequency (`continuous`) meaning this can be inferred from the time points within the data.

*Add descriptor for this workflow*

### Known issues/questions

 - For `time_period` we should allow this to be stored in the metadata as "varies" when this is appropriate and should aim to not add a default numerical value for this as this may be confusing later on if it's not clear where this originated.

