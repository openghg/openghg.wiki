# Dependencies

```mermaid
flowchart TD
    U((User))
    U -.->|Updating metadata|C
    U -.->|Search and retrieve metadata+data|A
    U -.->|Add, extend, update metadata+data|B
    U -.-> EAPI
    subgraph API[Core API]
        A(Search and retrieve)
        B(Standardising)
        C(Data manager)
        C -->|selecting records|A
    end
    B2(Data classes)
    B --> B2

    D(Object store module)
    A & B2 --> D
    C -->|modifying records|D

    E(Metadata formatting)
    A & B2 --> E

    F(Parsers)
    B2 --> F
    
    subgraph Types
        MDD(MetadataAndData)
        BD(BaseData)
        SR(SearchResults)
        MD(Metadata)
    end
    D & F --> MDD
    A --> BD & SR

    H(Utils)
    E & F --> H

    I(Metakey config)
    J(Remote retrieval)
    K(Transform)
    B2 --> I & J & K

    subgraph EAPI[Extended API]
        Analyse
        ObsPack
        Plotting
    end
    EAPI --> API & H
```
