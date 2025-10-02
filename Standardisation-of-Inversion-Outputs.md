# Handling Inversion Outputs in OpenGHG

We have inversion outputs from **RHIME**, **InTEM**, and **ELRIS** available as single output files per species on the **ICOS portal** for the **PARIS project**.  
The goal is to enable **processing of these files in OpenGHG** and store the results in the object store for downstream use.

---

## Current State

- OpenGHG currently supports the **`FluxTimeseries`** datatype class.  
- This class processes **CRF data files** and handles timeseries of fluxes.  

---

## Proposed Extensions

There are two main approaches to extend functionality for RHIME, InTEM, and ELRIS inversion outputs:

### 1. Add Model-Specific Parsers
- Create dedicated parsers for each inversion model (RHIME, InTEM, ELRIS).  
- Alternatively, implement a **single parser** capable of adapting to different model structures by detecting the inversion type.

### 2. Create a New Standardisation API
Introduce a new API called **`standardise_posterior`** that splits into:

- **`Flux` datatype** → for gridded maps of posterior fluxes.  
- **`FluxTimeseries` datatype** → for country totals and aggregated timeseries.

---

## Key Considerations

1. **Variable Names**  
   - Each inversion model uses different variable names for country flux posteriors.  
   - A mapping or translation layer will be required to standardise these.

2. **Granularity of Processing**  
   - Ability to process the **entire dataset** (all countries together).  
   - Option to pass **country coordinates/IDs** to the API for splitting into separate datasources per country.
   - Might also need a country code ISO file to validate the input value passed by the user.

3. **Metadata Handling**  
   - Store metadata from the input files (dimensions, coordinates, units, etc.).  
   - Support additional **tags and metadata** (similar to `surface` datatype).  
   - Ensure metadata is consistent across models to aid comparison.

---

## Open Questions / To-Do

- Do we need to capture **uncertainty bounds** ?
- Should we store **provenance information** (model version, inversion setup, processing date) for reproducibility?  
- How should we handle **updates to datasets** (revised inversions, new years added)?  

---

## Contributor Task Checklist (Needs to be updated based on the approach)

- [ ] Define standardised variable all posterior flux values will need to be converted to flux variable name inside OpenGHG.
- [ ] Decide on parser strategy (model-specific vs unified parser).  
- [ ] Implement initial parser(s) for RHIME outputs.  
- [ ] Implement parser(s) for InTEM outputs.  
- [ ] Implement parser(s) for ELRIS outputs.  
- [ ] Develop `standardise_posterior` API.  
- [ ] Implement `Flux` datatype for gridded maps.  
- [ ] Extend `FluxTimeseries` datatype for country totals.  
- [ ] Add support for uncertainty bounds (if available).  
- [ ] Ensure provenance information is captured and stored.  
- [ ] Implement handling for dataset updates and versioning.  
- [ ] Validate metadata completeness and tagging (similar to `surface` datatype).  
- [ ] Add tests for processing multiple countries and country-specific subsets.  

---

## Future Work

- [ ] Add support for **visualisation tools** (maps, timeseries plots) directly from inversion outputs.  
- [ ] Add user-facing documentation and tutorials for inversion output workflows.  
