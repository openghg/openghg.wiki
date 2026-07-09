# Greenhouse Gas Emissions Dashboard Data Processing Pipeline

## Overview

This document describes the proposed automated data processing pipeline for the **Greenhouse Gas Emissions Dashboard**, replacing the current manual workflow.

At present, the processing pipeline relies on **federated model execution**. Individual research groups execute atmospheric inversion models on their respective HPC infrastructures and publish the resulting NetCDF (`.nc`) datasets to the **JASMIN/ICOS data facility**. These datasets are then manually processed using Python scripts to generate dashboard-compatible data products.

The proposed workflow automates the entire post-processing pipeline—from the publication of model outputs to the deployment of processed data on the dashboard.

---

## Current Workflow

The existing process consists of the following steps:

1. Research groups execute inversion models on their local HPC systems.
2. Model outputs are exported as NetCDF (`.nc`) files.
3. The files are published to the JASMIN/ICOS data facility.
4. Python scripts are executed manually to:
   - Extract relevant variables
   - Convert datasets into dashboard-compatible formats
   - Generate visualisation assets
5. Processed (json data) is committed to the dashboard repository and published.

This manual process introduces delays and requires repeated human intervention for each model update.

---

## Proposed Automated Workflow

The proposed architecture uses **GitHub Actions** to automate the complete post-processing pipeline.

Whenever a new or updated NetCDF file is detected, a GitHub Actions workflow is triggered to process the data automatically. The pipeline executes multiple independent runners in parallel before triggering the dashboard build and deployment.

## Dashboard Data Products

The dashboard consists of three primary data products:

1. **Emissions Time Series**
2. **Spatial Flux Maps**
3. **Sector-wise Emission Breakdown**

Each product is generated independently to improve scalability and reduce processing time.

---

## Workflow Components

### Runner 1 — NetCDF to Emissions JSON

This workflow processes the NetCDF outputs from all supported inversion models.

**Responsibilities**

- Read model output NetCDF files
- Extract time-series emission variables
- Convert data into a lightweight **Emissions JSON** format
- Store the generated JSON in the dashboard repository

**Output**

```text
emissions.json
```

---

### Runner 2 — NetCDF to Sector JSON

This workflow executes in parallel with Runner 1.

**Responsibilities**

- Extract sector- or category-specific emissions
- Transform model outputs into a standardized structure
- Generate **Sector JSON** files for dashboard visualizations

**Output**

```text
sector.json
```

---

### Runner 3 — Flux Map Generation

This workflow generates the spatial visualization assets.

The existing **Fluxie** processing pipeline is reused to create interactive HTML-based emissions maps.

**Responsibilities**

- Generate spatial flux maps
- Produce interactive HTML outputs
- Store generated map assets in the dashboard repository

**Output**

```text
map.html
```

---

## Dashboard Deployment

Once all three runners complete successfully, a final workflow is triggered.

This workflow invokes the existing build pipeline already configured in the **GEMMA Dashboard** repository. The build process consumes the generated JSON files and map assets, rebuilding the dashboard with the latest emissions data.

---

## Benefits

The proposed pipeline provides several advantages over the current manual workflow:

- Fully automated post-processing
- Parallel execution of independent tasks
- Faster dashboard updates
- Reduced manual intervention
- Improved reproducibility
- Scalable architecture for additional inversion models
- Consistent data formats across all dashboard components

---




# Current Structure (Steps for automisation)


```mermaid
graph LR
 subgraph JASMIN ["JASMIN storage"]
  direction LR
 subgraph runners1 ["GitHub Actions runners"]
  direction TB
  J["Fluxie<br/>HTML output"]
 end
  subgraph inversion_outputs ["Inversion model outputs"]
   direction TB
   A[RHIME]
   B[InTEM]
   C[ELRIS]
   D[Inventory]
  end

 end

 subgraph runners ["GitHub Actions runners"]
  direction TB
  R1{{".nc to Emissions JSON"}}
 end
 subgraph runners2 ["GitHub Actions runners"]
  direction TB
  R2{{".nc to Sector JSON"}}
 end


 A --> R1
 B --> R1
 C --> R1
 D --> R1
 R1 --> E[Timeseries]

 A --> R2
 B --> R2
 C --> R2
 D --> R2
 R2 --> I[Sector Emissions]


 J --> K[InTEM Flux map]
 J --> L[RHIME Flux map]

 classDef slate fill:#E7EBF0,stroke:#5B6B7C,color:#2E3A46,stroke-width:1.5px;
 classDef blue fill:#DCEAF5,stroke:#3E7CA6,color:#1B3A4B,stroke-width:1.5px;
 classDef teal fill:#DCF2EE,stroke:#2E8B7A,color:#123D34,stroke-width:1.5px;
 classDef purple fill:#E9E4F5,stroke:#6E5AA6,color:#33264D,stroke-width:1.5px;

 class A,B,C,D,F,G,H blue;
 class R1,R2,J purple;
 class E,I,K,L teal;

 style JASMIN fill:#F4F6F8,stroke:#8A98A8,stroke-width:1px
 style runners fill:#F2EEF8,stroke:#8A98A8,stroke-width:1px
style runners fill:#F2EEF8,stroke:#8A98A8,stroke-width:1px
style runners2 fill:#F2EEF8,stroke:#8A98A8,stroke-width:1px
```

## Automated Model Execution and Dashboard Publishing

The automated execution pipeline streamlines the generation and publication of greenhouse gas inversion results, ensuring that new model outputs are made available on the dashboard with minimal manual intervention.

A scheduled **cron** or **systemd timer** initiates the workflow by submitting inversion and post-processing jobs to the **JASMIN Slurm** scheduler. The scheduler allocates the required computational resources and executes the selected inversion models.

During execution, each model retrieves the necessary input datasets—including observations, atmospheric footprints, prior emissions, and boundary conditions—from the **OpenGHG** data stores. After completing the inversion, the models generate both raw outputs and derived products required for visualization and analysis.

The outputs are then passed to the **OpenGHG Dashboard Publisher**, which performs a series of automated checks, including schema validation, quality control (QC), and provenance recording to ensure consistency and reproducibility across all published datasets.

Once validated, the publisher uploads the processed outputs to the dashboard's **Amazon S3** storage. Each run is stored in a dedicated directory (for example, `runs/<run_id>/`), alongside a `manifest.json` describing the available products. Finally, the `latest.json` file is updated, allowing downstream applications to identify the most recent successful model run.

The **AWS Amplify** hosted dashboard periodically polls the `latest.json` file (typically every **30–120 seconds**). If a newer run is detected, the dashboard retrieves only the updated products instead of downloading the entire dataset, reducing bandwidth usage and improving loading performance.

### Workflow Summary

1. A scheduled **cron/systemd** task triggers the workflow.
2. Jobs are submitted to the **JASMIN Slurm** scheduler.
3. Models retrieve observations and input datasets from **OpenGHG**.
4. Inversion models execute and generate raw and processed outputs.
5. The **Dashboard Publisher** validates the outputs, performs QC, and records provenance metadata.
6. Processed products, manifests, and metadata are uploaded to the **S3 dashboard bucket**.
7. The **AWS Amplify** dashboard detects updates through `latest.json` and loads only the newly published products.

# Evolved Architecture (Live Dashboard)

```mermaid
sequenceDiagram
    autonumber
    participant Cron as cron/systemd timer
    participant Slurm as JASMIN Slurm
    participant OpenGHG as OpenGHG stores
    participant Model as Model A/B/C
    
    participant Publisher as OpenGHG dashboard publisher
    participant S3 as S3 dashboard bucket
    participant UI as Amplify dashboard

    Cron->>Slurm: submit scheduled inversion/post-processing jobs
    Slurm->>Model: run model pipeline
    OpenGHG->>Model: read obs, footprints, priors, BCs
    Model->>Publisher: write raw and derived outputs
    Publisher->>Publisher: validate schema, QC, provenance
    Publisher->>S3: upload run products under runs/<run_id>/
    Publisher->>S3: upload manifest.json
    Publisher->>S3: update latest.json last
    loop every 30-120 seconds
        UI->>S3: GET latest.json
        UI->>S3: fetch changed products only
    end
```