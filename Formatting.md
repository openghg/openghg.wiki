Submodules: `openghg.util`

## General

Functions: `openghg.util.clean_string` (within `openghg/util/_strings.py`)

At the moment formatting of general input strings is mainly done via the `clean_string` function. This makes strings lowercase and removes characters like spaces. This should be applied to metadata where appropriate (but should not necessarily be applied to the attributes which are stored within the netcdf files).

For specific keywords, additional checks will be applied to ensure they are formatted in a particular way.

## Species

Functions: `openghg.util.synonyms` (within `openghg.util._species.py`)

*check and add details*

## Inlet

Functions: `openghg.util.format_inlet` (within `openghg/util/_inlet.py`)

For the `inlet` keyword this will be stored in the format:

	"{NUM}{UNIT}"

For {NUM} values which are non-integer values, this will be stored to 1 decimal place. The {UNIT} will be metres ("m").
For example "10m", "10.1m".

Due to this the `inlet` input value must be supplied in one of the following formats:

 - "{NUM}m"
 - "{NUM}magl"
 - {NUM} (as float or int) (*check that is correct*)

When searching this formatting will also be applied so these values can be matched.

By default there are [two special identifier keywords](https://github.com/openghg/openghg/blob/devel/openghg/util/_inlet.py#L109) which will not be checked against this format:
 - "multiple" - represents more than one inlet height
 - "column" - represents column data rather than a specific inlet

This is to allow these special identifiers to be included when appropriate.


## Site

*check and add details* - is this actually formatted beyond general formatting or is this just checked against openghg_defs / `site_info.json`?

## Sampling period

Functions: `openghg.util.evaluate_sampling_period` (within `openghg/util/_time.py`)

*check and add details*

## Data level

Functions: `openghg.util.format_data_level` (within `openghg.util/_data_level.py`)

*check and add details*

## Known gaps / issues

 - The concept of `sampling_period` is used for obs data and `time_period` is used otherwise. The same formatting idea is not necessarily applied to both though it may be appropriate to do so.
 - `platform` should also be incorporated as a formatted piece of data - we will want to determine what are appropriate inputs for this and make those clear (e.g. "satellite", "surface-flask" or "flask", "site-column", "surface-insitu" or "site" or "insitu"). We could restrict this or just advise. Currently, we have some platforms listed under `site_info.json` particular to specific sites. However, we need to have a formatting function which picks the relevant platform for the data_types.