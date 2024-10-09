# Measurement Uncertainties

## Discussion topics
### Handling NaNs in Variables
Currently, the default is to drop the entire measurement if any associated variable contains a NaN value. Do we want the option to specify which variables to use when dropping nans?

### Flexibility in Variable Names for Measurement Uncertainties
At the moment, the only allowed uncertainty variables are `mf_repeatability` and `mf_variability`. Should we introduce more flexibility in naming conventions for uncertainty variables?

### Handling NaNs in `mf_repeatability`
Should we allow measurements that lack associated `mf_repeatability` values? 

Should we enforce a check during standardization? Ideally, yes, but this isn’t always suitable. We should probably consult data providers.

One option could be to assign a default uncertainty, such as 2% or twice the mean uncertainty.
There should be a strong warning or error in the parser function if we try to standardize data without associated uncertainties. A default uncertainty argument could be added to the parser function for cases where it's missing.

### Dealing with initial `mf_variability` When an Averaging Period is Applied
If `mf_variability`` already exists in the dataset but an averaging period is used, the current approach is to drop the initial value and recalculate based on the averaging period (using standard deviation, to check).

## Related Github issues
- Inversions issue 212: [`mf_error` from repeatability and variability](https://github.com/openghg/openghg_inversions/issues/212)
- Openghg issue 1120: [Obs. uncertainties umbrella issue](https://github.com/openghg/openghg/issues/1120)
