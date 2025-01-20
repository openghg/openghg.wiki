Here, we explore three distinct approaches to updating the standardisation process:

# 1. Parser Framework:
To ensure uniformity across all data types, a parser framework is introduced for standardising data. This framework enables users to write their custom parsers, making the standardisation process more flexible and adaptable. The earlier requirement of passing metadata directly to parsers has been deprecated. Instead, users can specify custom keys when adding data to the object store, shifting this functionality to the store level for improved modularity. Additionally, the task of resolving mismatches between attributes and metadata has been separated from the assign attributes function. Synchronization of metadata and attribute mismatches is handled at the store level, ensuring a more streamlined and efficient process.

# 2. Supply dataset to standardisation:
This is an alternative option to supplying file path. Users with their processed dataset from the file will be passed directly to the standardisation function. Below are the required changes/already implemented changes to the framework update.
## MetadataAndData objects `parsed_output_adapter`: 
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

# 3. Creating `standardise_data` beside other standardisation method
Dataset outside of OpenGHG can be added through standardise_data method.
The `Dataset + inputs` will be passed to parsed_output_adapter OR Dataset passed through read_file method 
The parser framework for these will pass the Dataset through (`parse_openghg`/`parse_default) 
This means every datatype should have (`parse_openghg`/`parse_default).
Parser discussed above should have filepath & dataset as an argument 

# 4. Enhancing Uniformity Across Input Tracks

Initial Plan:

![OpenGHG Architecture](https://github.com/user-attachments/assets/77ba5c2d-addd-4e35-8d30-2728abea3cc1)


Currently, data input can occur via the standardise_module, transform_module, and retrieve_module. Each module presently implements its own file-standardising logic. Moving forward, the proposed architecture introduces a unified parser framework. This approach will:

* Ensure uniform data formatting by supplying the output of the above three modules to the parser framework.

* Add consistent metadata and attributes to all inputs.

* Consolidate outputs from the parser with additional user-provided metadata before passing them to the attribute assignment function.

* Within the attribute assignment function, all metadata and attribute syncing will be finalized. Once formatted, the data will undergo validation before being stored in the object store.

# 5. Modularising `read_file()` and `BaseStore`:

Each data type class includes a read_file or read_data method. These methods utilize functions such as:

* check_if_need_new_version(if_exists, save_current): Verifies if a new version of the data is required.

* define_standardise_parsers(): Establishes parsers for standardization.

* check_and_set_null_variable(): Identifies and handles null variables.

* split_function_inputs(): Divides input data for processing.

* validate_data(): Ensures the data meets validation criteria.

* align_metadata_attributes(): Synchronizes metadata and attributes.

* assign_data(): Assigns data to its respective structures.

Several of these functions are generic across all data type classes. Consolidating these into the BaseStore class will:

* Enhance modularity.

* Simplify the read_file and BaseStore class structure.

Next Steps:

A revised, detailed version of the architecture is shown below. This will evolve based on future discussions and additional inputs.



