Here, we explore three distinct approaches to updating the standardisation process:

# 1. Parser Framework:
To ensure uniformity across all data types, a parser framework is introduced for standardising data. This framework enables users to write their custom parsers, making the standardisation process more flexible and adaptable. The earlier requirement of passing metadata directly to parsers has been deprecated. Instead, users can specify custom keys when adding data to the object store, shifting this functionality to the store level for improved modularity. Additionally, the task of resolving mismatches between attributes and metadata has been separated from the assign attributes function. Synchronization of metadata and attribute mismatches is handled at the store level, ensuring a more streamlined and efficient process.

# 2. Supply dataset to standardisation:
This is an alternative option to supplying file path. Users with their processed dataset from the file will be passed directly to the standardisation function. Below are the required changes/already implemented changes to the framework update.
## MetadataAndData objects: 
The output of parser functions has been changed to a list of MetadataAndData objects. Previously, the output was a nested dictionary.
## Centralising of metadata merging, syncing of metadata and attributes, validating the data and storing the data
Within the data type class `read_file` functions this follows the steps of:
1. Pass the data to a parse function to produce a standardised output (parsed_data_output)
2. Merge the metadata from multiple sources to finalise this
3. [ObsSurface only - synchronise the metadata and attributes]
4. Validate the data against the data type class
5. Store the data

We would like to split out steps 2-5 into a separate method to disentangle the "reading from file / parsing" and the "store and validate" steps.

This could initially be applied at the store level (e.g. ObsSurface, ..) but also works towards being able to centralise this on the BaseStore class.
