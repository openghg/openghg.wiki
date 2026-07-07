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