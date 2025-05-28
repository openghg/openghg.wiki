# Inert species

e.g. methane

## Insitu / Site data

 - Obs data
   - Surface - `ObsSurface`
   - Regular* frequency
   - Static position
 - Footprints
   - 3D (time, lat, lon)
   - domain describes the area this covers
   - specific to a given site and height (inlet)
   - Regular frequency (often hourly)
 - Flux
   - 3D (time, lat, lon)
   - domain describes the area this covers
   - specific to the species
   - could be one or multiple flux sectors
 - Boundary conditions
   - 4 curtains for edge of domain
   - specific to the species

`*` aims to be regular though may have gaps if instrument is down or data has been removed due to flagging.

## Flask data

 - Obs data
   - Surface
   - Irregular frequency
   - Static position
 - Footprints, Flux, Boundary conditions
   - Same as for Insitu / Site data

## Column data

 - Obs data
   - Column
   - Regular* frequency
   - Static lat, lon position
 - Footprints
   - technically column but this still gives a surface sensitivity and is not presented differently from site footprints
   - Regular frequency (run in a similar way to insitu data)
 - Flux, Boundary conditions
   - Same as for Insitu / Site data

## Satellite data

 - Obs data
   - Column
   - Irregular frequency
   - Variable lat, lon position
 - Footprints
   - technically column but this still gives a surface sensitivity and is not presented differently from site footprints
   - Irregular frequency - expect footprints to have been run for each data point
 - Flux, Boundary conditions
   - Same as for Insitu / Site data

# Short time-varying species

e.g. carbon dioxide

## Insitu / Site data

 - Obs data
   - Same pattern as inert data but for co2
 - Footprints
   - 3D (time, lat, lon)
   - domain describes the area this covers
   - specific to a given site and height (inlet). Will also be labelled as `time_resolved`
   - Regular frequency (often hourly)
   - Contains time resolved information (H_back)
 - Flux
   - 3D (time, lat, lon)
   - domain describes the area this covers
   - specific to the species
   - multiple flux sectors
   - may need high (e.g. 2H) and low (e.g. monthly) frequency data
 - Boundary conditions
   - 4 curtains for edge of domain
   - specific to the species

`*` aims to be regular though may have gaps if instrument is down or data has been removed due to flagging.

# Short-lived species

e.g. radon

## Insitu / Site data

 - Obs data
   - Same pattern as inert dats
 - Footprints
   - 3D (time, lat, lon)
   - domain describes the area this covers
   - specific to a given site and height (inlet) **and species**
   - Regular frequency (often hourly)
 - Flux, Boundary conditions
   - Same as for Inert, Insitu / Site data

# Tracer species

e.g. ethane and methane

***This could be represented as multiple `ModelScenario` objects which are associated rather than combining into one.***

# Multiple footprints

***This could be represented as multiple `ModelScenario` objects which are associated rather than combining into one.***

## Combined high and low-spatial resolution footprints

## Footprints from NAME and footprints for ML-model

# Considerations

As discussed in the [Architecture page for ModelScenario](https://github.com/openghg/openghg/wiki/ModelScenario#aligning-datasets) when aligning datasets we have to consider the observation data origin to decide what strategy to use.

- ObsColumn data could be a subset of Footprint data
  - This occurred within the Brazil footprints - data points represented by the "GOSAT-BRAZIL" site tag were used when creating the associated footprints but when running the inversion we used "GOSAT-BRAZIL-LAND" data points which were the "GOSAT-BRAZIL" points taken in "LAND" mode and so were a subset.
  - Could implement this by including alignment for footprint data but with a small tolerance (<1s).
- May want to combine `measurement_type` and `platform` keywords for `standardise_surface`
