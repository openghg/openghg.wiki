# Satellite workflows in OpenGHG

**GOSAT CH₄ · OCO-2 CO₂ integrated · OCO-2 CO₂ time-resolved**

Part 1: from the column file to modelled observations in `ModelScenario` (5 min)
Part 2: satellite inversions with RHIME in `openghg_inversions` (5 min)

<sub>Based on `openghg` `devel` @ `31b186a7` (2026-10-09) · `openghg_inversions` `devel` @ `8a1dbf08`</sub>

<!-- ~20s. Purpose: one pipeline, three variants. Where they diverge and why. -->

---

## One pipeline, three variants

| Stage | GOSAT CH₄ | OCO-2 integrated | OCO-2 time-resolved |
|---|---|---|---|
| Obs attributes | `platform`, `sensor`, `creator_*` | `contact = "Name:email"` | same as integrated |
| Footprint variable | `fp` | `fp` | `fp_time_resolved` + `fp_residual` |
| Flux used | ffill to sounding time | **monthly mean** | hourly at `t − H_back` + monthly for residual |
| Output | `mf_mod` | `mf_mod` | `mf_mod_high_res` |

Everything else is **shared**: column → mf conversion, `max_level` check, alignment, baseline.

<!-- ~35s. Only three decision points differ. -->

---

## 1 · Ingest

**Observations:** `standardise_column` → `parse_openghg` (`standardise/column/_openghg.py`)
- GOSAT: drops ragged `exposure_id` / `id`; attributes are translated (`platform` → satellite/network, `sensor` → instrument)
- OCO-2: splits `contact` into `data_owner` / `data_owner_email`
- Stored as `ObsColumn`: `x{gas}`, `averaging_kernel(time, lev)`, `profile_apriori(time, lev)`

**Footprints:** `standardise_footprint(satellite=, obs_region=, inlet="column", time_resolved=)`
- Satellite → `continuous=False` (soundings are irregular)
- `time_resolved=True` → `fp_time_resolved(…, H_back)` + `fp_residual`
- `max_level` read from the file attributes (`"unknown"` if missing)

<!-- ~45s. -->

---

## 2 · Key science step: column → mole fraction

`get_obs_column(max_level=…)` in `retrieve/_access.py`

```
mf = x{gas}
     − Σ levels below max_level : w · (1 − A) · prior
     − Σ levels at/above max_level : w · prior
```

- Removes everything the footprint **can't** model: the prior's influence in the levels it does see, and the whole column above its top
- The result is a **corrected column observable** (`mf`) indexed by sounding time; it is not a surface point measurement

⚠️ **Obs and footprint `max_level` must match** (`_check_column_max_level`). Otherwise some levels are counted twice or not at all.

<!-- ~45s. Most important slide. w = pressure weights, A = averaging kernel. -->

---

## 3 · ModelScenario: setup and alignment

```python
ModelScenario(satellite="oco2", platform="satellite", species="co2",
              obs_region="china", domain="eastasia", source="natural",
              max_level=17, time_resolved=False)
```

- `add_obs_column` → `add_footprint` (`fp_inlet="column"`, species added for CO₂, filtered on `time_resolved`)
- Satellite alignment in `combine_obs_footprint`:
  - **no resampling**: every sounding is unique
  - reindex with **`nearest`, 1 ms tolerance**: each sounding has its own footprint
  - times without a valid `fp` are dropped

<!-- ~35s. ffill would silently pair a sounding with its neighbour's footprint. -->

---

## 4 · Calculation dispatch

```mermaid
flowchart LR
    S[aligned scenario] --> D{fp_time_resolved<br/>in data_vars?}
    D -- no --> L{species == co2?}
    L -- "no · GOSAT CH₄" --> I1[flux ffill to sounding] --> F1[fp_x_flux_integrated]
    L -- "yes · OCO-2 int." --> I2[monthly-mean flux] --> F1
    D -- "yes · OCO-2 TR" --> F2["fp_x_flux_time_resolved<br/>Σ_H fp·flux(t−H) + residual·monthly"]
    F1 --> O[mf_mod]
    F2 --> O2[mf_mod_high_res]
```

- Dispatch is on **data variables**, not species: CO₂ can use either footprint type
- Baseline is the same for all three: `particle_locations_nesw × bc vmr_nesw`

<!-- ~40s. -->

---

## 5 · Why monthly-mean flux for CO₂?

- An **integrated** footprint sums sensitivity over its transport window, so the timing within that window is lost
- CO₂ biosphere flux has a **strong diurnal cycle that changes sign** (uptake by day, respiration at night)
- OCO-2 samples in the early afternoon. Applying release-time uptake to the whole integrated footprint can exaggerate the modelled drawdown
- **Calendar-month mean flux is the integrated-CO₂ default**; it does not recover the lost transport–flux timing relationship or imply that the footprint spans that month
- For monthly CH₄ flux inputs, ffill selects the applicable monthly value; this does not assume all CH₄ emissions vary slowly
- The **time-resolved** footprint keeps hourly timing, so it also captures the transport–flux covariance (the *rectifier effect*)

<!-- ~45s. Default comes from `use_low_freq_flux = species == "co2"`; overridable. -->

---

## Takeaways and known gaps

- Three workflows, **three decision points**: obs attributes · footprint variable · fp × flux function
- **`max_level` ties obs and footprints together**. Check it first when results look off

**Gaps on `devel`:**
- `ModelScenario` checks the raw `platform` argument (`_scenario.py:211`): passing only `satellite=` doesn't go through the column path. **Always pass `platform="satellite"`**
- `contact` splitting only runs for `satellite="oco2"`: GOSAT files that use `contact` aren't handled

<!-- ~30s. Part 1 total ≈ 5:00. -->

---

## Part 1 summary: OpenGHG satellite flowchart

<sub>Blue: GOSAT · Orange: OCO-2 · Grey: shared · Pink: decision/check · `openghg` devel @ `31b186a7`</sub>

```mermaid
flowchart TD
    classDef gosat fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    classDef oco2 fill:#fff3e0,stroke:#e65100,color:#bf360c
    classDef shared fill:#f5f5f5,stroke:#616161,color:#212121
    classDef check fill:#fce4ec,stroke:#ad1457,color:#880e4f

    subgraph OBS["Observations: standardise_column → parse_openghg"]
        G0["GOSAT CH₄ file<br/>attrs: platform, sensor, creator_name/email"]:::gosat
        O0["OCO-2 CO₂ file<br/>attrs: contact = 'Name:email'"]:::oco2
        G1["drop exposure_id, id<br/>(ragged arrays)"]:::gosat
        G2["translate attrs<br/>platform → satellite, network<br/>sensor → instrument<br/>creator_* → data_owner*"]:::gosat
        O1["split contact →<br/>data_owner, data_owner_email<br/>(only when satellite='oco2')"]:::oco2
        ST1["ObsColumn store<br/>site XOR satellite · domain → obs_region<br/>xgas(time), averaging_kernel(time, lev), profile_apriori(time, lev)"]:::shared
        G0 --> G1 --> G2 --> ST1
        O0 --> O1 --> ST1
    end

    subgraph FP["Footprints: standardise_footprint(satellite, obs_region, inlet='column')"]
        F0["Footprints.format_inputs<br/>continuous = False for satellite<br/>max_level from file attrs, else 'unknown'"]:::shared
        F1["GOSAT · time_resolved=False<br/>fp(time, lat, lon)"]:::gosat
        F2["OCO-2 · time_resolved=False<br/>fp(time, lat, lon)"]:::oco2
        F3["OCO-2 · time_resolved=True<br/>fp_time_resolved(time, lat, lon, H_back)<br/>+ fp_residual(time, lat, lon)"]:::oco2
        F0 --> F1
        F0 --> F2
        F0 --> F3
    end

    R1["get_obs_column(max_level)<br/>mf = xgas<br/>− Σ below max_level: w·(1−A)·prior<br/>− Σ from max_level up: w·prior<br/>→ mf, mf_prior_factor, mf_prior_upper_level_factor"]:::shared
    ST1 --> R1

    subgraph MS["ModelScenario(platform='satellite', max_level, time_resolved)"]
        M1["add_obs_column → ObsColumnData"]:::shared
        M2["add_footprint<br/>fp_inlet='column' · species added for CO₂<br/>filter on time_resolved"]:::shared
        M3{"_check_column_max_level<br/>obs == footprint?"}:::check
        M4["ValueError"]:::check
        M5["add_flux · add_bc"]:::shared
        M6["align: no resample<br/>reindex 'nearest', 1 ms tolerance<br/>drop times with NaN fp"]:::shared
        M1 --> M2 --> M3
        M3 -- "no / unknown" --> M4
        M3 -- "yes" --> M5 --> M6
    end
    R1 --> M1
    F1 --> M2
    F2 --> M2
    F3 --> M2

    subgraph CALC["calc_modelled_obs: dispatch on footprint data vars"]
        D1{"fp_time_resolved<br/>in data_vars?"}:::check
        D2{"use_low_freq_flux<br/>default: species == 'co2'"}:::check
        C1["GOSAT CH₄<br/>flux ffill to sounding time"]:::gosat
        C2["OCO-2 integrated<br/>monthly-mean flux"]:::oco2
        C3["fp_x_flux_integrated<br/>fp × flux, Σ lat,lon → mf_mod"]:::shared
        C4["OCO-2 time-resolved<br/>Σ_H fp_time_resolved × flux(t − H_back)<br/>+ fp_residual × monthly flux<br/>→ mf_mod_high_res"]:::oco2
        D1 -- "no" --> D2
        D2 -- "False" --> C1 --> C3
        D2 -- "True" --> C2 --> C3
        D1 -- "yes" --> C4
    end
    M6 --> D1

    B1["calc_modelled_baseline (all three)<br/>Σ particle_locations_nesw × bc vmr_nesw → bc_mod"]:::shared
    M6 --> B1

    OUT["footprints_data_merge<br/>mf + mf_mod / mf_mod_high_res + bc_mod<br/>(+ fp_x_flux, bc sensitivities on request)"]:::shared
    C3 --> OUT
    C4 --> OUT
    B1 --> OUT
```

<!-- Optional recap or backup slide (~20s). Walk one colour lane end to end; skip if short on time. -->

---

# Part 2: Satellite inversions in `openghg_inversions`

**Same three variants, now feeding RHIME**

Config → acquisition → `ModelScenario` → sensitivity → MCMC → outputs

<!-- ~15s. Part 2 starts. Everything in Part 1 runs inside the acquisition step. -->

---

## 1 · Configuring a satellite run

| Option | GOSAT CH₄ | OCO-2 integrated | OCO-2 time-resolved |
|---|---|---|---|
| `sites` | `["GOSAT-BRAZIL"]` | `["OCO2-EASTASIA"]` | `["OCO2-EASTASIA"]` |
| `platform` / `inlet` / `fp_height` | `satellite` / `column` / `column` | same | same |
| `fp_species` | `"inert"` | `"co2"` | `"co2"` |
| `time_resolved` | `None` | `[False]` | `[True]` |
| `max_level` | `[3]` | `[3]` | `[3]` |

- Site names follow the convention **`SATELLITE-OBSREGION[-selection]`** and are split on `-` to build the queries
- `max_level` is **required** for column data (`AttributeError` otherwise)
- Time-resolved: ensure **prior-flux coverage before the first sounding** for every required `H_back` lag; the flux-coverage window and observation/inversion window are distinct
- Do not move the inversion `start_date` solely to obtain earlier flux: that can also change the selected observation period

<!-- ~40s. Template: config/templates/rhime_satellite_template.ini. -->

---

## 2 · Acquisition: `inversion_data/acquisition.py`

For each satellite site:
1. `get_obs_data` → **`get_obs_column(max_level=…)`**: the Part 1 column → `mf` conversion
2. `get_footprint_data` → `get_footprint(satellite, obs_region, inlet="column", time_resolved)`, trying each store in turn
3. **`_snap_footprint_times_to_obs`** (1 s tolerance): OCO-2 obs keep ns precision but footprint times don't. Without snapping, exact alignment gives mostly-NaN rows. Ambiguous or duplicate matches are skipped
4. `merged_scenario_data` → `ModelScenario(obs_column=…, platform="satellite", max_level=…)` `.footprints_data_merge(calc_fp_x_flux=True, calc_bc_sensitivity=True, split_by_sectors=…)`
5. The footprint's `max_level` is kept as `footprint_max_level`

<!-- ~45s. Integrated-vs-time-resolved and monthly-flux choices all happen in step 4, inside OpenGHG. -->

---

## 3 · End-to-end flow

```mermaid
flowchart LR
    C["config<br/>SAT-REGION, max_level,<br/>time_resolved"] --> O["get_obs_column<br/>column → mf"]
    C --> F["get_footprint<br/>integrated or TR"]
    O --> S["snap fp times<br/>to obs (1 s)"]
    F --> S
    S --> M["ModelScenario<br/>fp × flux, bc sensitivity"]
    M --> H["H(region, nmeasure[, source])<br/>H_bc"]
    H --> R["RHIME MCMC"]
    R --> P["InversionOutput: retained result<br/>PARIS concentrations: restore prior factors"]
```

- After `ModelScenario`, satellite rows go through the **same RHIME model as surface sites**
- Multisector (for example OCO-2 `anth` / `resp` / `gpp_atm`) gives each sector its own scaling: `H(region, nmeasure, source)`

<!-- ~35s. -->

---

## 4 · Reporting column results: `postprocessing/make_paris_outputs.py`

- The inversion runs in `mf` space (the prior contributions removed)
- **PARIS concentration reporting** adds `prior_factor + upper_level_factor` back to observed and predicted total columns and prediction quantiles, making them comparable with retrieved **XCH₄ / XCO₂**
- `inv_out` retains the scientific result and column prior factors; do **not** assume every internal `InversionOutput` array is already restored to full-column space
- Column data cannot use `legacy` output. Use `paris` for reported products or `inv_out` for the retained scientific result

<!-- ~35s. The inversion fits mf; outputs are put back in total-column space. -->

---

## Part 2 takeaways

- **OpenGHG** handles retrieval transformation and forward contributions (`get_obs_column` + `ModelScenario`)
- **OpenGHG Inversions / RHIME** handles basis construction, likelihoods, priors, inference and reconstruction
- **`max_level` matters at every step**: obs retrieval, the OpenGHG consistency check, and output reconstruction
- `time_resolved` in the config chooses the footprint, and therefore the fp × flux path from Part 1

**Watch out for:**
- `averaging_period` is **not passed to `get_obs_column` for satellites** (only site-column data gets it), so soundings stay unaveraged
- Calibration-scale consistency checks **skip satellite sites**
- The snap tolerance is 1 s in inversions, while OpenGHG aligns at 1 ms

<!-- ~35s. Part 2 total ≈ 5:00. -->

---

## Part 2 summary: openghg_inversions satellite flowchart

<sub>Blue: GOSAT · Orange: OCO-2 · Grey: shared · Pink: decision/check · Green: calls into OpenGHG (Part 1) · `openghg_inversions` devel @ `8a1dbf08`</sub>

```mermaid
flowchart TD
    classDef gosat fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    classDef oco2 fill:#fff3e0,stroke:#e65100,color:#bf360c
    classDef shared fill:#f5f5f5,stroke:#616161,color:#212121
    classDef check fill:#fce4ec,stroke:#ad1457,color:#880e4f
    classDef ogh fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20

    subgraph CFG["Config: rhime_satellite_template.ini / run_rhime_multisector"]
        K1["GOSAT CH₄<br/>sites=['GOSAT-BRAZIL'] · domain=SOUTHAMERICA<br/>fp_species='inert' · time_resolved=None"]:::gosat
        K2["OCO-2 CO₂<br/>sites=['OCO2-EASTASIA'] · domain=EASTASIA<br/>fp_species='co2' · time_resolved=False / True<br/>TR: prior flux covers required lags before first sounding<br/>observation/inversion dates remain a separate choice<br/>multisector: anth / resp / gpp_atm"]:::oco2
        K3["shared: platform='satellite' · inlet='column'<br/>fp_height='column' · max_level required"]:::shared
        K1 --> K3
        K2 --> K3
    end

    subgraph ACQ["Acquisition: MergedData.from_options (per site)"]
        A0["split site name<br/>'SATELLITE-OBSREGION[-selection]'"]:::shared
        A1["get_obs_data → get_obs_column(max_level)<br/>averaging_period NOT applied to satellite"]:::ogh
        A2["get_footprint_data → get_footprint<br/>(satellite, obs_region, inlet='column', time_resolved)<br/>tries each store in turn"]:::ogh
        A3["_snap_footprint_times_to_obs<br/>nearest within 1 s · skip ambiguous/duplicate"]:::shared
        A4["merged_scenario_data<br/>ModelScenario(obs_column=…, platform, max_level)<br/>.footprints_data_merge(calc_fp_x_flux=True,<br/>calc_bc_sensitivity=True, split_by_sectors)"]:::ogh
        A5["keep footprint_max_level attr<br/>(from footprint data.attrs)"]:::shared
        A0 --> A1
        A0 --> A2
        A1 --> A3
        A2 --> A3
        A3 --> A4 --> A5
    end
    K3 --> A0

    subgraph PREP["RHIME preparation"]
        P1["filter_observations"]:::shared
        P2["basis functions (quadtree / weighted)<br/>fp_x_flux × basis → H(region, nmeasure[, source])"]:::shared
        P3["make_inv_inputs<br/>H, H_bc, mf, mf_repeatability,<br/>mf_prior_factor, mf_prior_upper_level_factor"]:::shared
        P1 --> P2 --> P3
    end
    A5 --> P1

    R1["RHIME MCMC (same model as surface sites)<br/>mismatch_model='pollution_event' · min_error='residual' by site<br/>sigma_freq='5D' · bc_freq='monthly' · multisector: x_anth, x_resp, x_gpp_atm"]:::shared
    P3 --> R1

    subgraph OUTS["Outputs: postprocessing/make_paris_outputs.py"]
        O1{"output_format"}:::check
        O2["legacy → not allowed for column data"]:::check
        O3["paris concentration products<br/>restore both prior factors to total columns<br/>and prediction quantiles<br/>→ comparable with retrieved XCH₄ / XCO₂"]:::shared
        O4["inv_out: retained InversionOutput<br/>scientific arrays and column prior factors<br/>not automatically full-column reporting"]:::shared
        O1 -- "legacy" --> O2
        O1 -- "paris" --> O3
        O1 -- "inv_out" --> O4
    end
    R1 --> O1
```

<!-- Optional recap or backup slide (~20s). Green nodes are where Part 1 runs inside the inversion. -->
