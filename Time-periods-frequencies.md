# Data time periods and time series frequncies

## Issue [#1151](https://github.com/openghg/openghg/issues/1151): data with `period = "varies"` cannot be standardised
Fixes:
1. allow `period` to be specified during standardisation
2. throw a useful error if `period = "varies"` is found in the metadata, and `period` has not been specified during standardisation
3. move away from using "representative date range strings" to track what times we have data for, and for determining conflicts
