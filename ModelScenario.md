For creating modelled measurement comparisons and as a basis for the atmospheric inversion setup (see: [openghg_inversions repository](https://github.com/openghg/openghg_inversions/)), a ModelScenario object can be created to connect together related data.

This generally includes measurement data ($y$), footprint data, emissions data and boundary conditions data.

$y_{mod}=Hx$

where $y_{mod}$ is the modelled measurements, $x$ are the inputs which contribute to this measurement such as emissions and boundary conditions and $H$ is the sensitivity matrix which relates $x$ and $y_{mod}$.

- Measurement data is what we wish to compare $y_mod$ to and so we want time points which map to this.
- Footprint data generally contains details for $H$ for related to both the emissions (domain) and boundary condition domains (curtains).
- Emissions and Boundary conditions are components of $x$ which contribute to $y_{mod}$.

# Aligning datasets

The different datasets included in a ModelScenario object often need to be aligned to create the output parameters we want. To create $y_mod$, for instance, we need to start by making sure the `footprint` component is representative of the `obs` we want to compare this to. This can involve aligning the datasets and/or resampling the data to an appropriate frequency.

How this is done on dependent on different factors:
 - `platform` of the data, as this makes a difference to the created footprints
 - `resample_to` input

When considering `platform`:
 - "satellite" - this will not align or resample the data as it is expected that satellite footprints are produced on a per point basis
 - "flask" - this will align the data (using "ffill") but not resample the data. Flask data is irregular and so we should not impose a regular resample frequency on this.
 - any other value (or not specified) - this will continue with the resampling and alignment steps.

The `resample_to` options are:
 - "obs" - align and resample "footprint" to match "obs" data
 - "footprint" - align and resample "obs" to match "footprint" data
 - "coarsest" - examine the periods for each dataset and choose the one with the lower frequency (coarser resolution)
 - specified frequency (e.g. "1h") - resample both sets of data to the specified frequency

To determine the period represented by each observation time point, the attributes are examined to look for those which indicate the averaged period or known sampling period:
 - "averaged_period"
 - "sampling_period"
 - "sampling_period_estimate"

If these attributes are (a) not found, (b) have values indicating they are not set, this will attempt to infer the sampling period from the data frequency.

Current workflow: 
![image](https://github.com/user-attachments/assets/614dc9c0-1b08-4066-ac5a-eff2ee055cf1)

*Update this to include code or diagram rather than image*

# Future plans

Within an inversion system we will often run with data from multiple measurement inputs. For this we need to consider how we could create a super object which can contain and link multiple ModelScenario objects. Within `openghg_inversions` at the moment this is done using a dictionary syntax (akin to the original [acrg](https://github.com/ACRG-Bristol/acrg) repository set up) so a first step could be to mimic this setup before building on it.