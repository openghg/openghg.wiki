# Architecture-Metadata.md

```mermaid
graph TD
  classDef metadata_arrow stroke:blue;
  classDef combined_arrow stroke:red;
  classDef final_arrow stroke:green;
  classDef boundary_conditions_color fill:#ffcccc,stroke:#ff6666,stroke-width:2px;

  subgraph Standardisation
    stand_fns_standardise_bc["standardise_bc"]
    stand_fns_standardise_flux["standardise_flux"]
    stand_fns_standardise_footprint["standardise_footprint"]
    stand_fns_standardise_column["standardise_column"]
    stand_fns_standardise_surface["standardise_surface"]
    stand_fns_standardise_eulerian["standardise_eulerian"]
    stand_fns_standardise_from_binary_data["standardise_from_binary_data"]
  end

  stand_fns_standardise_bc --> standardise
  stand_fns_standardise_flux --> standardise
  stand_fns_standardise_footprint --> standardise
  stand_fns_standardise_column --> standardise
  stand_fns_standardise_surface --> standardise
  stand_fns_standardise_eulerian --> standardise
  stand_fns_standardise_from_binary_data --> standardise

  subgraph Storage_Classes
    subgraph BoundaryConditions
      boundary_conditions_read_file["read_file"]
    end
    subgraph EulerianModel
    eulerian_model_read_file["read_file"]
    end
    subgraph ObsColumn
       obs_column_read_file["read_file"] 
    end
    subgraph ObsSurface
    obs_surface_read_file["read_file"]
    end
    subgraph Footprints
    footprints_read_file["read_file"]
    end
    subgraph Flux
    flux_read_file["read_file"]
    end
  end

standardise --> Storage_Classes["Storage classes"]

subgraph Base
    assign_data["assign_data"]
    subgraph Dataset
        dataset_attrs["attrs"]
    end
    to_lowercase
    datasource_lookup
    subgraph Metastore
        search
        insert
        update
        _get_query
        tinydb.Query.fragment["tinydb.Query().fragment"]
        _db.search
        _format_metadata
    end
end
Storage_Classes --> Base
boundary_conditions_read_file --> assign_data
eulerian_model_read_file --> assign_data
footprints_read_file --> assign_data
flux_read_file --> assign_data
obs_column_read_file --> assign_data
obs_surface_read_file --> assign_data

assign_data --> |Add almost all metadata to attrs| dataset_attrs
to_lowercase <--> assign_data
assign_data --> |Metadata|datasource_lookup
datasource_lookup --> |List of records| assign_data
assign_data --> |if new datasource|insert
assign_data --> |if existing datasource|update
datasource_lookup --> |Metadata| search
search --> |List of records| datasource_lookup

search --> |Metadata| _get_query
_get_query --> |Query object| search
search --> |Lowercased Metadata| tinydb.Query.fragment
tinydb.Query.fragment --> |Query Object| search
search --> |Query Object| _db.search
_db.search --> |List of records|search
_get_query --> |Metadata|_format_metadata
_format_metadata -->|lowercased metadata| _get_query

subgraph Datasources
    add_data
    add_timed_data
    add_metadata
    datasources_to_lowercase["to_lowercase"]
    _metadata.update
    add_metadata_key
    _metadata
end

add_data --> add_timed_data --> add_metadata
add_metadata --> |Metadata|datasources_to_lowercase
datasources_to_lowercase --> |Lowercased metadata|add_metadata
add_metadata --> |Lowercased metadata dict|_metadata.update
add_metadata --> |Add data_type| add_metadata_key
add_metadata --> |Add latest_version|add_metadata_key
add_metadata --> |Add timestamp|add_metadata_key
add_metadata --> |Add start date|add_metadata_key
add_metadata --> |Add end_date|add_metadata_key

_metadata.update --> _metadata
add_metadata_key --> |Lowercased metadata dict|_metadata.update
add_metadata_key --> |Add data_type| _metadata
add_metadata_key --> |Add latest_version|_metadata
add_metadata_key --> |Add timestamp|_metadata
add_metadata_key --> |Add start date|_metadata
add_metadata_key --> |Add end_date|_metadata

assign_data --> _metadata
assign_data --> add_data

subgraph Key
combined_data["Combined data"]
Metadata_only["Metadata only"]
Final_metadata["Final metadata"]
end