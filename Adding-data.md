
# Table of Contents

1.  [Introduction](#org1515e61)
    1.  [Problem description](#orgb31f7cc)
    2.  [Versioning](#orgb756a9a)
        1.  [Implementation/status](#orga02eb58)
        2.  [Principles](#org463eb4c)
        3.  [Additional functionality](#org2fd22b6)
    3.  [Hashing data files](#orga6cb831)
2.  [Related github issues](#orgaad1f56)
    1.  [How should `Datasource` handle new data being added?](#orgd1a292c)
    2.  [Implement &ldquo;insert&rdquo; or &ldquo;combine&rdquo; case for adding new data](#orgfb4da68)
3.  [User scenarios](#org5d5ad6c)
    1.  [Scenario 1: No previous datasource, new data added](#org250453e)
    2.  [Scenario 2: Previous datasource, new data added, no overlapping times](#org2a64afd)
    3.  [Scenario 3: Previous datasource, new data added, times overlap](#org62a1106)
        1.  [Case 1: error on overlap](#org3d17916)
        2.  [Case 2: only add non-overlapping new data (if any)](#org4b4f695)
        3.  [Case 3: overwrite existing data](#org075d48b)
    4.  [Scenario 4: New data added, file hash previously seen](#org12a877e)
    5.  [Scenario 5: Multiple additions are made to an existing datasource](#orgbfb2f1b)
    6.  [Scenario 6: you want to completely replace existing data with new data](#org4708fcf)
4.  [Reasons data might not be added](#org7478840)
5.  [Modifying datasources for reasons other than adding overlapping data](#org42a0be1)
    1.  [Renaming](#orge4b063d)
    2.  [Modifying attributes](#orgf73e659)
    3.  [Sorting the data](#orgba628fa)
6.  [Flow charts](#org30663ac)
    1.  [Current configuration](#org94c9fc2)
        1.  [File hashing](#org7c41ff8)
        2.  [Determining if a new version is needed](#org3e19790)
        3.  [What does datasource do with `if_exists` and `new_version`?](#org3787092)
    2.  [Proposal](#orge7b58cc)
7.  [Proposals](#org5185f5c)
    1.  [Summary of current options](#org1a0d4ad)
    2.  [Issues](#org4daa69f)
8.  [Suggested improvements](#org510f7cb)
    1.  [Flags for controlling how data is added](#org745670c)
    2.  [Functionality to add](#orge1a986a)
        1.  [Option to combine new data with existing](#orgf369d9a)
        2.  [Option to copy old version to new](#org8ec8bb6)
    3.  [Working with versions](#orgc82ce0a)
        1.  [combining versions](#org0ea91f5)
        2.  [deleting verisons](#org81eb9cf)
        3.  [accessing versions](#orge48d3a6)
        4.  [save to specific version](#orgec6c7e2)
        5.  [compare versions](#org335cef6)
        6.  [adding comments to versions](#org4dc8abc)
    4.  [Editing datasources](#orgaea3e23)
        1.  [editing variable names](#org17616e5)
        2.  [editing attributes](#orgffcc43c)
    5.  [Logging](#org9c7c403)
    6.  [Questions](#orgc041af8)
        1.  [how should missing data be handled when there are conflicts?](#orga22046d)
        2.  [should we create a new version if &ldquo;on conflict&rdquo; is &ldquo;existing&rdquo;?](#orga6e504d)
    7.  [How-to](#org4cc45a8)
        1.  [Edit existing data by adding missing values (but not changing existing values)](#org6907096)
        2.  [Edit values in existing data](#org1940c53)
        3.  [Replace all of the data in a datasource](#orgbd916d4)
        4.  [Add all data &ldquo;from scratch&rdquo;](#org0a5089d)
        5.  [View an old version](#org19f31c1)



<a id="org1515e61"></a>

# Introduction

A *datasource* is a collection of data associated with a unique set of metadata (and tags).
To add data to the object store, we must determine which datasource the data belongs to (or if it should be a new datasource).

Currently, all datasources are time series, so extending/modifying data always happens along the time axis/dimension.


<a id="orgb31f7cc"></a>

## Problem description

Once we have decided which datasource new data should be added to, we need to deal with *how* that data is added.

1.  If the new data simply extends the existing data along the time axis, then we can just appended the data
2.  If the new data&rsquo;s time coordinate overlaps with the time coordinate of the existing data, we can:
    1.  add any data at time coordinates not in the existing data as in case 1
    2.  keep the existing data at overlapping times (i.e. do nothing further than step 2a), or
    3.  overwrite the existing data at overlapping times

Overwriting the existing data at overlapping times is the most complicated case.
For traceability and avoiding data destruction, we would typically create a new version in this case.

Even if the correct datasource is known, there can be problems that prevent new data from being added.
These problems generally cannot be detected from the metadata alone.
For instance:

-   Detecting previously added data
    -   Every file added is hashed and that hash is stored.
    -   If the new data comes from a file whose hash has been seen before, it will be ignored.
-   Inferring the *period* (or *frequency*) of the data
    -   technically, these two concepts are different, but that is a different subject


<a id="orgb756a9a"></a>

## Versioning

*Versions* track the history of a single data source.


<a id="orga02eb58"></a>

### Implementation/status

-   versions are managed by the `Datasource` class:
    -   each version is a separate Zarr store containing data for the datasource
    -   `Datasource` keeps a dictionary
-   currently, old versions are not accessible; this could be fixed by updating `_BaseData` and `SearchResults.retrieve()`
-   an alternative approach to versioning would be to manage versions in the metastore with a `version` key
-   [Versioned arrays in zarr](https://github.com/zarr-developers/zarr-specs/issues/76) might be another option.
    -   [Arraylake](https://docs.earthmover.io) is one such option
    -   Google&rsquo;s &ldquo;tensorstore&rdquo; has this ability too: [optionally-cooperative distributed B+ tree](https://google.github.io/tensorstore/kvstore/ocdbt/index.html#storage-format) Key-Value store driver creates a new version on every write (and makes this manageable somehow)


<a id="org463eb4c"></a>

### Principles

-   If the new data does not conflict with the existing data, then (the data should be appended and) a new version should not be created.
-   If the new data conflicts with the existing data and *the existing data will be overwritten* then a new version should be created for traceability
    -   In this case, the new version should have all of the data from the previous version, plus the new data
    -   This approach leads to data duplication, but we mainly need it for obs data, which is relatively small
-   Avoid creating new versions unless they are necessary
    -   In the worst case of creating a new version with every file added, the space occupied by the date is roughly **squared**
    -   A fancier versioning system could make this less painful
-   We assume that if the data has been seen before, then it will overlap, and thus default to creating a new version when hashes are ignored
-   Typically, we want to retain the existing data, with modifications, in the new version. However, we may want to allow creating a new version &ldquo;from scratch&rdquo;. (Currently, this is usually what happens when a large number of problems need to be fixed, except the old data is deleted first.)


<a id="org2fd22b6"></a>

### Additional functionality

-   We need to make it possible to retrieve past versions (only the most recent version is retrieve currently)
-   &ldquo;Rolling back&rdquo; to a previous version to undo a change could be useful
    -   Our versioning is linear (v1, v2, v3, etc&#x2026;)
    -   What happens when we roll back? One option is to increment the current version number, and then copy a previous


<a id="orga6cb831"></a>

## Hashing data files

-   We use file hashes to detect when data has previously been added.
-   By default, if a the hash of new data file has been seen before, that data is not added
-   If `force=True`, &ldquo;previously seen&rdquo; data can be added, but this automatically creates a new version of the datasource.
    -   This makes sense, *assuming* the file hashes are only stored when data is successfully added, and that they are removed when data is deleted.
    -   The hashing functionality is not totally reliable, so sometimes &ldquo;previously seen&rdquo; data is not actually in the object store.


<a id="orgaad1f56"></a>

# Related github issues


<a id="orgd1a292c"></a>

## How should `Datasource` handle new data being added?

Link: [Issue 591](https://github.com/openghg/openghg/issues/591)


<a id="orgfb4da68"></a>

## Implement &ldquo;insert&rdquo; or &ldquo;combine&rdquo; case for adding new data

Link: [Issue 881](https://github.com/openghg/openghg/issues/881)


<a id="org5d5ad6c"></a>

# User scenarios

Note:

-   Unless stated otherwise, in these scenarios we assume that the user has provided enough metadata to identify a unique datasource.
-   The &ldquo;steps&rdquo; outlined here are not necessarily what happens in the code; they are a mix of checks made and post-conditions


<a id="org250453e"></a>

## Scenario 1: No previous datasource, new data added

-   add new datasource
-   create version 1


<a id="org2a64afd"></a>

## Scenario 2: Previous datasource, new data added, no overlapping times

-   check overlap
-   add new data to existing data
-   keep current version


<a id="org62a1106"></a>

## Scenario 3: Previous datasource, new data added, times overlap


<a id="org3d17916"></a>

### Case 1: error on overlap

Raising an error if overlap is detected is a safe default.


<a id="org4b4f695"></a>

### Case 2: only add non-overlapping new data (if any)

This case may arise when some data is missing from the object store, but is available on a file.
The goal here is to fill only the missing data.

Steps:

-   find overlapping times
-   add new data from non-overlapping times
-   keep current version (since this operation is non-destructive)


<a id="org075d48b"></a>

### Case 3: overwrite existing data

1.  Option 1: create a new version

    -   add new data, overwriting existing data on overlapping times
    -   increment version number

2.  Option 2: modify current version

    -   add new data, overwriting existing data on overlapping times
    -   keep current version


<a id="org12a877e"></a>

## Scenario 4: New data added, file hash previously seen

-   by default, this data is not added
-   if the `force` flag is set to `True`, we currently add the data to a new version


<a id="orgbfb2f1b"></a>

## Scenario 5: Multiple additions are made to an existing datasource

This could happen if:

-   data is added by looping over files and standardising each file separately
    -   for footprint data, a list of files can be standardised in a single step; this should be extended to all data types (if it hasn&rsquo;t been already)
-   new data is added as it arises

Ideally, this would result in the same state as adding all of the data at the same time, but Zarr stores data in the order it is received, so data added out of order will be stored that way. (Does this apply within a single chunk?)


<a id="org4708fcf"></a>

## Scenario 6: you want to completely replace existing data with new data

-   use `if_exists="new"`


<a id="org7478840"></a>

# Reasons data might not be added

-   missing data (or varying time periods) could raise an error unless `continuous=False` in `standardise_`


<a id="org42a0be1"></a>

# Modifying datasources for reasons other than adding overlapping data


<a id="orge4b063d"></a>

## Renaming

-   e.g. renaming data variables, coordinate, dimensions
-   this should be possible without copying the store
    -   A Zarr `DirectoryStore` stores the data for each variable in a directory, so renaming this directory renames the variable.
    -   Since we use &ldquo;consolidated metadata&rdquo;, the variable names are also stored in `.zmetadata`.
    -   In general, Zarr stores (including `DirectoryStore`) have a `rename` function; to update `.zmetadata` we might have to &ldquo;re-consolidate&rdquo; the metadata.
-   we might want to copy the store and create a new version if traceability is important here


<a id="orgf73e659"></a>

## Modifying attributes


<a id="orgba628fa"></a>

## Sorting the data

Zarr stores the time coordinates as it receives them, so data added out of order will be stored that way.

-   [ ] proposal: add function to &ldquo;refragment&rdquo; a datasource by sorting and saving the sorted data as a new version
-   [ ] check: `open_mfdataset` should sort the coordinates before adding data, so multiple files added in a batch should always be in the correct order
-   [ ] check: is the data in a single chunk sorted?


<a id="org30663ac"></a>

# Flow charts


<a id="org94c9fc2"></a>

## Current configuration


<a id="org7c41ff8"></a>

### File hashing

![img](adding_data1.png)


<a id="org3e19790"></a>

### Determining if a new version is needed

Note: current, the value of `new_version` is affected by the value of `force`, since `force`
sets `if_exists` to `"new"`.

![img](new_version5.png)


<a id="org3787092"></a>

### What does datasource do with `if_exists` and `new_version`?

![img](datasource_flag_options.png)

Notes:

-   `update` **deletes** the existing data and writes the data provided (either new or combined)
-   &ldquo;combine data somehow&rdquo; doesn&rsquo;t allow for resolving conflicts


<a id="orge7b58cc"></a>

## Proposal

If we add a new flag `write_new_data_only`, the logic will look like this:

![img](proposal.png)

What happens in the remaining cases depends on whether there are conflicts between the new and existing data.
This expands the current options by allowing the use to specify how data is combined.

![img](proposal2.png)


<a id="org5185f5c"></a>

# Proposals


<a id="org1a0d4ad"></a>

## Summary of current options

-   if date ranges do not overlap, data is added to current version
    -   we do not use `if_exists` or `new_version` in this case
-   if date ranges overlap:
    -   `if_exists == "new"`: zarr store will only contain the new data passed in
        -   `new_version == True`: create new version, which will only contain new data
        -   `new_version == False`: **overwrite** current version with new data
    -   `if_exists == "combine"`: new and existing data is combined somehow (in theory&#x2026;)
        -   `new_version == True`: create new version, containing the combined data
            -   the state of the data before adding the new data is saved on the previous version
            -   this can be reversed
        -   `new_version == False`: **overwrite** current version with the combined data
            -   this is effectively &ldquo;editing&rdquo; the existing data, although there is no option to control what happens at overlapping times
            -   this cannot be reversed
    -   `if_exists == "auto"`: `DataOverlapError`
        -   so if `if_exists == "auto"`, then we raise an error on conflict/overlap
-   the user can set `new_version` directly:
    -   if `save_current` is &ldquo;yes&rdquo;, `new_version` will be True
    -   if `save_current` is &ldquo;no&rdquo;, `new_version` will be False
-   if `save_current` is &ldquo;auto&rdquo; and
    -   `if_exists` is &ldquo;auto&rdquo;, then `new_version` is False
    -   `if_exists` is not &ldquo;auto&rdquo;, then `new_version` is True
        -   if `force` is True, then `if_exists` is set to &ldquo;new&rdquo;, so `new_version` will be True


<a id="org4daa69f"></a>

## Issues

-   `if_exists` is vague:
    -   the docstrings say &ldquo;what to do if existing data is present&rdquo;
    -   really, it is &ldquo;what to do if the new data overlaps/conflicts with the existing data&rdquo;
    -   if there is existing data present, but there is no conflict, the data is just added and this flag is ignored
    -   proposal: call this `on_conflict` or `on_overlap`
        -   `"auto"` &#x2013;> `"error"`
        -   `"combine"` &#x2013;> `"use_new"`, `"keep_existing"`
        -   no option to completely overwrite existing data here: add separate flag `"overwrite"` (see below)
-   `if_exists="new"` can be quite destructive, and probably should not be dependent on whether there is a conflict
    -   I think `"overwrite"` (or `"new_data_only"`) is a more accurate description of what it does
    -   proposal: add separate `overwrite` (or `new_data_only`) flag
        -   if `overwrite` is True and `new_version` is False, the existing data is deleted and the current version will only contain the new data
        -   if `overwrite` is True and `new_version` is True, then the version is incremented and the the new version will only contain the new data
-   `force`
    -   message from `check_hashes` should say to use `force` to add files tagged as &ldquo;previously standardised&rdquo;
    -   docstrings in `read_file` should say &ldquo;ignore checks for previously standardised files&rdquo; (since we do not actually check if the data to be added is identical to the data stored)
-   I like `new_version` better than `save_current`, since it more directly describes what is happening


<a id="org510f7cb"></a>

# Suggested improvements


<a id="org745670c"></a>

## Flags for controlling how data is added

1.  add a new flag  `write_new_data_only` to replace `if_exists="new"`, since this behavior doesn&rsquo;t depend on conflicts, but &ldquo;combine&rdquo; and &ldquo;auto&rdquo; do. Alternate name: `overwrite`.
2.  make `force` have no side effects; update docstrings to make it clear what this does (maybe call it `force_add_seen_data` or something more descriptive); the warnings about skipping files we&rsquo;ve seen before should say that this can be bypassed by using the force flag
3.  replace `if_exists` by `on_conflict` (or `on_overlap`), with options: &ldquo;error&rdquo; (default), &ldquo;new&rdquo;, &ldquo;existing&rdquo;
4.  rename (or alias) `save_current` to `new_version`, since that reflects what actually happens (we could say in the docs that, if a new version is created, the data currently in the object store will be saved in the previous version)


<a id="orge1a986a"></a>

## Functionality to add


<a id="orgf369d9a"></a>

### Option to combine new data with existing


<a id="org8ec8bb6"></a>

### Option to copy old version to new

If a new version is requested, and the data is not being overwritten


<a id="orgc82ce0a"></a>

## Working with versions


<a id="org0ea91f5"></a>

### combining versions


<a id="org81eb9cf"></a>

### deleting verisons


<a id="orge48d3a6"></a>

### accessing versions


<a id="orgec6c7e2"></a>

### save to specific version


<a id="org335cef6"></a>

### compare versions


<a id="org4dc8abc"></a>

### adding comments to versions


<a id="orgaea3e23"></a>

## Editing datasources


<a id="org17616e5"></a>

### editing variable names


<a id="orgffcc43c"></a>

### editing attributes


<a id="org9c7c403"></a>

## Logging

-   log overlap times
-   log times written to
-   log new version created
-   log flags used


<a id="orgc041af8"></a>

## Questions


<a id="orga22046d"></a>

### how should missing data be handled when there are conflicts?

Options

-   follow `on_conflict`: use new or existing values on conflicts
-   use non-NaN value if there is one, otherwise follow `on_conflict`


<a id="orga6e504d"></a>

### should we create a new version if &ldquo;on conflict&rdquo; is &ldquo;existing&rdquo;?

Suppose `new_version="auto"` and `on_conflict="existing"`.

-   **Not** creating a new version would be consistent with the principle: don&rsquo;t create new versions for non-destructive changes
-   creating a new version would be consistent with the principle: create new versions when there are conflicts.
    
    Avoiding new versions when we don&rsquo;t need them seems reasonable.


<a id="org4cc45a8"></a>

## How-to

In all cases, if there is a warning about previously seen data, but you wish to add the data anyway, use `force=True`.


<a id="org6907096"></a>

### Edit existing data by adding missing values (but not changing existing values)

-   `on_conflict="existing"`
-   `new_version=False` best choice, since no old data is lost

Note: `new_version=False` is not *default* in flowcharts, but it could be.
Using `on_conflict="existing"` essentially restricts the new data to non-overlapping times, and then proceeds as in the
non-overlapping case.
See: [this question](#orga6e504d).


<a id="org1940c53"></a>

### Edit values in existing data

-   `on_conflict="new"`
-   `new_version=True` best choice, since old data could be lost


<a id="orgbd916d4"></a>

### Replace all of the data in a datasource

For instance, if you have data that gets replaced regularly; see [Issue #591 discussion](https://github.com/openghg/openghg/issues/591#issuecomment-1551955017).

-   `write_new_data_only=True` (this might be called `overwrite`)
-   `new_version=False` will delete any data on the current version and write the new data in its place


<a id="org0a5089d"></a>

### Add all data &ldquo;from scratch&rdquo;

This is the same as [Replace all of the data in a datasource](#orgbd916d4), then use `new_version=True`


<a id="org19f31c1"></a>

### View an old version

-   You can&rsquo;t :(
-   We need to add this feature

