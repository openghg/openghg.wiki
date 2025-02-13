# Retrieving data

Finding and retrieving data stored within an object store is focused around using the metadata keywords associated with each data source. These keywords are used to identify matching data.

There are two primary ways to directly retrieve data which has been added to an object store: `search*` functions and `get*` functions. At the moment, within the object store data sources are sub-categorised by "data_type" and the `search*` and `get*` functions are sub-categorised to match to these data types (potentially becoming more fine-grained as needed).

## Search and retrieve

This searches the keywords associated with each datasource stored within the Metastore (TinyDB database).

- `search` function
- `search_surface`, `search_footprints`, ..

This returns a `SearchResults` object. Calling the `retrieve` (*or `retrieve_all`*) method on this object returns an `ObsData` object (see below for related known issue).

## Get functions

As convenience functions, `get_` functions are also supplied. This plugs into the [`openghg_inversions`](https://github.com/openghg/openghg_inversions) setup through `ModelScenario` (see also *"ModelScenario" section*).

These differ from the search and retrieve approach by:
 - Expects one `*Data` object (e.g. `ObsData`) to be returned and raises an Error otherwise.
   - In most circumstances, this relates to one data source in the object store.
   - For cases where it is known how to combine multiple data sources a composite `*Data` object will be returned (still one value as the `data` attribute). The current example of this is the `inlet` keyword for the `get_obs_surface` function which allows a range of `inlet` values to be specified which will then be combined into one Dataset.
 - Generally expects a minimal set of keywords inputs, dependent on data_type.
 - May apply additional operations to the data dependent on data_type. In this way the data will not exactly match to what is stored in the object store.
   - `get_obs_surface` - by default will rename the variable names from species to "mf", resampling can be applied.
   - `get_obs_column` - by default this will apply a correction at the top of the column (not modelled within the footprint) and rename from "x*" to "mf"

## Formatting inputs

For searching, cleaning methods are often applied to the keyword inputs to ignore uppercase and additional spaces within strings.

See [Formatting section](https://github.com/openghg/openghg/wiki/Formatting) for more details of this.

### Considerations

Formatting is currently completed using the `clean_string` function (within `openghg.util` submodule) but this is somewhat done on an ad-hoc basis. There would be multiple entry points for data keywords where formatting would need to be applied.

## Known issues

- [#557 - Searching and retrieving returns an ObsData object regardless of the data type](https://github.com/openghg/openghg/issues/557)