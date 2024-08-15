* What users/actors does OpenGHG have?
"Users" meaning people, research groups, other systems that interact *directly* with OpenGHG.
"Users" can have different roles; call a particular role of a user an "actor".

- Researchers (currently mostly at UoB)
  - Modelling: e.g. using data to run inversions
  - Storing data
- Maintainers
  - Add/update data
- Data providers:
  - external data sources: NAME, ICOS, EDGAR, CAMS, etc. (too passive to be considered "actor"?)
  - DECC network: storing/curating data, releasing obs pack
- OpenGHG Inversions depends on OpenGHG
- Dashboard depends on OpenGHG
- Other research groups
- Operational system (will have time component, e.g. monthly updates)
- Projects/Research groups

** Researcher
- Primarily using OpenGHG object stores to retrieve stored data for use in science/analysis
- May need to add custom data for experiments

** Data provider
- Primarily using OpenGHG to store collections of data (for distribution or for researchers to use)
- Needs to track changes to data and include additional metadata (e.g. data quality level)
- Needs to package data for publication/distribution

** Maintainer
- Bulk storage of "standard" data
- Updating existing data (metadata, or possible editing data)
- Troubleshooting

** Research groups/projects
- Multiple people using the same object stores
- Need to be able to specify common names for object stores (this is a bit niche...)
- Need to tag specific data as relevant to a project

** Dashboard

** Inversions
- Relies on OpenGHG utilities, data fetching (and some preprocessing), and data combination (via ~ModelScenario~)

** External groups
- Need "obs packs" produced by OpenGHG

** "Time"?
- Recurring jobs
- Reproducibility

* Use cases

** Researcher

*** search for data

*** retrieve data

*** add data

**** "custom" data
- Do they write parser?
- Is there "generic" form that can be used?
- Tags needed to distinguish "custom" data might be non-standard

**** data from known source

**** ...with additional information/tags/etc
*** tag data
- tag data as belonging to a certain project, experiment, etc

*** plotting/forward modelling
- This is mostly done via OpenGHG Inversions at the moment
- Manually using ~ModelScenario~ could be useful for exploring data. Possibly requires a lot of arguments to use?

*** "freeze" data for reproducibility
Data used at a particular time should be available in the future in the same state, and should be retrievable using metadata specified at the present moment.

** Data provider

*** add data
- add new data, or extend existing data (without modifying existing data)

*** update existing data
- either by specifying new values at certain times, or by retrieving, modifying, and storing
- updated data needs new version
- metadata needs comments related to update
- data (sub) level may need to change

*** export obs pack
- selected set of datasources (and versions) needs to be exported and stored together
-

** Add data

*** From files

**** Preconditions
- User has target object store in their object store config file
- Files to add present on same server as object store
- All keys they wish to use to categorise their data are in metakey config file(?)
- There is a parser available for the data source

**** Postconditions
- Data and Metadata are added to the Object Store.
- User is notified if new datasource is created, or if an existing datasource has been updated
- Handle to retrieve data from or modify datasource is returned(?)
  
**** Main flow ("happy path")
- User calls "standardise" function
  - Provides filepath(s)
  - Provides data source
  - Provides data type
  - Provides categorising metadata
  - Provides information metadata (tags, comments, informational key-value pairs)

*** From remote source

*** Via transformation
