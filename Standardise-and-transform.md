# Standardise
The standardised framework consists of different APIs for users to interact. Each API is configured to handle specific data types. Below is the list of data types handled in OpenGHG.
* Surface - 
* Column - 
* Boundary Conditions - 
* Footprints - 
* Flux - 
* Eulerian - 
* Flux Timeseries - 

We have a generalised standardised function which, based on the `data_type,` decides which class of above-listed data types to be invoked.
To know more about these storage classes, please refer to ["link to store module"]

## 1. Standardisation of Surface data:
> API_NAME = `standardise_surface`

It handles surface data from these networks: "AGAGE", "BEACO2N", "CRDS", "GCWERKS", "ICOS_CORSO", "ICOS", "NIWA", "NOAA", "NPL", and "OPENGHG".

The input keys accepted to the standardise surface API can be categorised as "Data defining arguments" and "Data treatment arguments". Data defining arguments allow user to pass the general metadata associated with the data file, whereas the later allows to specify different configuration that will be used handle how the data is stored, what metadata needs to be stored etc.

### Data defining arguments
Argument name | Description
-- | --
filepath | Filepath(s) list of filepaths
source_format | Data format, for example CRDS, GCWERKS
site | Site code/name
network | Network name
inlet | Inlet height. Format 'NUMUNIT' e.g.   "10m".
data_level | The level of quality control which has been applied to the data. This should follow the convention of: "0": raw sensor output, "1": automated quality assurance (QA) performed, "2": final data set, - "3": elaborated data products using the data
data_sub_level | Typically used for "L1" data depending on different QA performed before data is finalised.             
dataset_source | Dataset source name, for example, "ICOS", "InGOS", "European   ObsPack", "CEDA 2023.06".
height | Alias for inlet.
instrument | Instrument name
dataset_source | Dataset source name, for example   "ICOS", "InGOS", "European ObsPack", "CEDA   2023.06".
sampling_period | Sampling period as pandas time code, e.g. 1m   for 1 minute, 1h for 1 hour
calibration_scale | Calibration scale for data
platform | Type of measurement platform e.g.   "surface-insitu", "surface-flask"
measurement_type | Type of measurement. For some source_formats, this value is added to the attributes. Platform should be used in preference. If the platform is specified and measurement_type is not, this will be set to match the platform.

### Data treatment argument
Argument   name | Description
-- | --
verify_site_code | Verify the site code
site_filepath | Alternative site info   file (see openghg/openghg_defs repository for format). Otherwise will use the data stored within openghg_defs/data/site_info JSON file by default.
store | Name of object store to write to, required if user has access to more than one writable store
update_mismatch | This determines how mismatches between the internal data "attributes" and the supplied/derived "metadata" are handled.     This includes the options:- "never" - don't update mismatches and raise an AttrMismatchError - "from_source" / "attributes" - update mismatches based on input attributes - "from_definition" / "metadata" - update mismatches based on input metadata.
if_exists | What to do if existing data is present.- "auto" - checks new and current data for timeseries overlap - adds data if no overlap     - raises DataOverlapError if there is an overlap - "new" - just include new data and ignore previous - "combine" - replace and insert new data into current timeseries.
save_current | Whether to save data in the current form and create a new version. - "auto" -   this will depend on if_exists input ("auto" -> False), (other -> True) - "y" /   "yes" - Save current data exactly as it exists as a separate (previous) version - "n" / "no" - Allow current data to updated / deleted.
overwrite | Deprecated. This will use options for if_exists="new".
force | Force adding of data even if this is identical to data stored.
compression | Enable compression in the store
compressor | A custom compressor to use. If None, this will default to `Blosc(cname="zstd", clevel=5, shuffle=Blosc.SHUFFLE)`.                 See https://zarr.readthedocs.io/en/stable/api/codecs.html for more information on compressors.
filters | Filters to apply to the data on storage; this defaults to no filtering.   See https://zarr.readthedocs.io/en/stable/tutorial.html#filters for more information on picking filters.
chunks | Chunking schema to use when storing data. It expects a dictionary of dimension name and chunk size, for example, {"time": 100}. If None then a chunking schema will be set automatically by OpenGHG. See documentation for guidance on chunking:   https://docs.openghg.org/tutorials/local/Adding_data/Adding_ancillary_data.html#chunking. To disable chunking, pass an empty dictionary.
optional_metadata | Allows to pass in additional tags to distinguish added data. e.g {"project": "openghg_internal"}
sort_files | Sorts multiple files date-wise.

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

