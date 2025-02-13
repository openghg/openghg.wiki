# Formatting

At the moment formatting of general input strings is mainly done via the `clean_string` function within the `openghg.util` submodule.

For specific keywords, additional checks will be applied to ensure they are formatted in a paricular way.

## Inlet

For the `inlet` keyword this will be stored in the format:

	"{NUM}{UNIT}"

For {NUM} values which are non-integer values, this will be stored to 1 decimal place. The {UNIT} will be metres ("m").
For example "10m", "10.1m".

Due to this the `inlet` input value must be supplied in one of the following formats:

 - "{NUM}m"
 - "{NUM}magl"
 - {NUM} (as float or int) (*check that is correct*)

When searching this formatting will also be applied so these values can be matched.

## Sampling period 

*check details*
