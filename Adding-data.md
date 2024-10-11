
# Table of Contents

1.  [Introduction](#orgc764481)
    1.  [Problem description](#orgdb10268)
    2.  [Versioning](#org113c4f8)
        1.  [Implementation/status](#org996e2aa)
        2.  [Principles](#org10bfda6)
        3.  [Additional functionality](#org2ef9983)
    3.  [Hashing data files](#org1a4de1b)
2.  [Related github issues](#orge1cb858)
    1.  [How should `Datasource` handle new data being added?](#orgc05c9b8)
    2.  [Implement &ldquo;insert&rdquo; or &ldquo;combine&rdquo; case for adding new data](#orgf0e8965)
3.  [User scenarios](#org3133d9f)
    1.  [Scenario 1: No previous datasource, new data added](#org785e60e)
    2.  [Scenario 2: Previous datasource, new data added, no overlapping times](#orgc381682)
    3.  [Scenario 3: Previous datasource, new data added, times overlap](#org4ae2777)
        1.  [Case 1: error on overlap](#org9ea2cf6)
        2.  [Case 2: only add non-overlapping new data (if any)](#orgd173fda)
        3.  [Case 3: overwrite existing data](#orgc32215f)
    4.  [Scenario 4: New data added, file hash previously seen](#orgbd8ff3d)
    5.  [Scenario 5: Multiple additions are made to an existing datasource](#orgcaa3f01)
    6.  [Scenario 6: you want to completely replace existing data with new data](#org01bb46c)
4.  [Reasons data might not be added](#orgee3820a)
5.  [Modifying datasources for reasons other than adding overlapping data](#org6b0d18e)
    1.  [Renaming](#org8181729)
    2.  [Modifying attributes](#org0fba9e0)
    3.  [Sorting the data](#orge0b2d44)
6.  [Flow charts](#org22122cc)
    1.  [Current configuration](#org51285f5)
        1.  [File hashing](#orgf77e26d)
        2.  [Determining if a new version is needed](#org36d2b81)
        3.  [What does datasource do with `if_exists` and `new_version`?](#orgd1f632f)
    2.  [Proposal](#org8c52395)
7.  [Proposals](#org99bdbba)
    1.  [Summary of current options](#org00dcba2)
    2.  [Issues](#org9ed0f71)
8.  [Suggested improvements](#org889c40b)
    1.  [Flags for controlling how data is added](#orgee499e1)
    2.  [Functionality to add](#orge1758df)
        1.  [Option to combine new data with existing](#orgf883e51)
        2.  [Option to copy old version to new](#org1cf85d6)
    3.  [Working with versions](#org3bac6ea)
        1.  [combining versions](#org3ddc03e)
        2.  [deleting verisons](#org7ba536e)
        3.  [accessing versions](#orgc043b73)
        4.  [save to specific version](#org9999d4e)
        5.  [compare versions](#org262f482)
        6.  [adding comments to versions](#orge882c47)
    4.  [Editing datasources](#org165a1ec)
        1.  [editing variable names](#org4b48488)
        2.  [editing attributes](#orgba80c13)
    5.  [Logging](#org95602cc)
    6.  [Questions](#orgf10763c)
        1.  [how should missing data be handled when there are conflicts?](#orgfa5977c)
        2.  [should we create a new version if &ldquo;on conflict&rdquo; is &ldquo;existing&rdquo;?](#orgeece7a7)
    7.  [How-to](#orge458d05)
        1.  [Edit existing data by adding missing values (but not changing existing values)](#org49c49e2)
        2.  [Edit values in existing data](#org00d9dff)
        3.  [Replace all of the data in a datasource](#org160c761)
        4.  [Add all data &ldquo;from scratch&rdquo;](#org59598b3)
        5.  [View an old version](#org01493ab)



<a id="orgc764481"></a>

# Introduction

A *datasource* is a collection of data associated with a unique set of metadata (and tags).
To add data to the object store, we must determine which datasource the data belongs to (or if it should be a new datasource).

Currently, all datasources are time series, so extending/modifying data always happens along the time axis/dimension.


<a id="orgdb10268"></a>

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


<a id="org113c4f8"></a>

## Versioning

*Versions* track the history of a single data source.


<a id="org996e2aa"></a>

### Implementation/status

-   versions are managed by the `Datasource` class:
    -   each version is a separate Zarr store containing data for the datasource
    -   `Datasource` keeps a dictionary
-   currently, old versions are not accessible; this could be fixed by updating `_BaseData` and `SearchResults.retrieve()`
-   an alternative approach to versioning would be to manage versions in the metastore with a `version` key
-   [Versioned arrays in zarr](https://github.com/zarr-developers/zarr-specs/issues/76) might be another option.
    -   [Arraylake](https://docs.earthmover.io) is one such option
    -   Google&rsquo;s &ldquo;tensorstore&rdquo; has this ability too: [optionally-cooperative distributed B+ tree](https://google.github.io/tensorstore/kvstore/ocdbt/index.html#storage-format) Key-Value store driver creates a new version on every write (and makes this manageable somehow)


<a id="org10bfda6"></a>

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


<a id="org2ef9983"></a>

### Additional functionality

-   We need to make it possible to retrieve past versions (only the most recent version is retrieve currently)
-   &ldquo;Rolling back&rdquo; to a previous version to undo a change could be useful
    -   Our versioning is linear (v1, v2, v3, etc&#x2026;)
    -   What happens when we roll back? One option is to increment the current version number, and then copy a previous


<a id="org1a4de1b"></a>

## Hashing data files

-   We use file hashes to detect when data has previously been added.
-   By default, if a the hash of new data file has been seen before, that data is not added
-   If `force=True`, &ldquo;previously seen&rdquo; data can be added, but this automatically creates a new version of the datasource.
    -   This makes sense, *assuming* the file hashes are only stored when data is successfully added, and that they are removed when data is deleted.
    -   The hashing functionality is not totally reliable, so sometimes &ldquo;previously seen&rdquo; data is not actually in the object store.


<a id="orge1cb858"></a>

# Related github issues


<a id="orgc05c9b8"></a>

## How should `Datasource` handle new data being added?

Link: [Issue 591](https://github.com/openghg/openghg/issues/591)


<a id="orgf0e8965"></a>

## Implement &ldquo;insert&rdquo; or &ldquo;combine&rdquo; case for adding new data

Link: [Issue 881](https://github.com/openghg/openghg/issues/881)


<a id="org3133d9f"></a>

# User scenarios

Note:

-   Unless stated otherwise, in these scenarios we assume that the user has provided enough metadata to identify a unique datasource.
-   The &ldquo;steps&rdquo; outlined here are not necessarily what happens in the code; they are a mix of checks made and post-conditions


<a id="org785e60e"></a>

## Scenario 1: No previous datasource, new data added

-   add new datasource
-   create version 1


<a id="orgc381682"></a>

## Scenario 2: Previous datasource, new data added, no overlapping times

-   check overlap
-   add new data to existing data
-   keep current version


<a id="org4ae2777"></a>

## Scenario 3: Previous datasource, new data added, times overlap


<a id="org9ea2cf6"></a>

### Case 1: error on overlap

Raising an error if overlap is detected is a safe default.


<a id="orgd173fda"></a>

### Case 2: only add non-overlapping new data (if any)

This case may arise when some data is missing from the object store, but is available on a file.
The goal here is to fill only the missing data.

Steps:

-   find overlapping times
-   add new data from non-overlapping times
-   keep current version (since this operation is non-destructive)


<a id="orgc32215f"></a>

### Case 3: overwrite existing data

1.  Option 1: create a new version

    -   add new data, overwriting existing data on overlapping times
    -   increment version number

2.  Option 2: modify current version

    -   add new data, overwriting existing data on overlapping times
    -   keep current version


<a id="orgbd8ff3d"></a>

## Scenario 4: New data added, file hash previously seen

-   by default, this data is not added
-   if the `force` flag is set to `True`, we currently add the data to a new version


<a id="orgcaa3f01"></a>

## Scenario 5: Multiple additions are made to an existing datasource

This could happen if:

-   data is added by looping over files and standardising each file separately
    -   for footprint data, a list of files can be standardised in a single step; this should be extended to all data types (if it hasn&rsquo;t been already)
-   new data is added as it arises

Ideally, this would result in the same state as adding all of the data at the same time, but Zarr stores data in the order it is received, so data added out of order will be stored that way. (Does this apply within a single chunk?)


<a id="org01bb46c"></a>

## Scenario 6: you want to completely replace existing data with new data

-   use `if_exists="new"`


<a id="orgee3820a"></a>

# Reasons data might not be added

-   missing data (or varying time periods) could raise an error unless `continuous=False` in `standardise_`


<a id="org6b0d18e"></a>

# Modifying datasources for reasons other than adding overlapping data


<a id="org8181729"></a>

## Renaming

-   e.g. renaming data variables, coordinate, dimensions
-   this should be possible without copying the store
    -   A Zarr `DirectoryStore` stores the data for each variable in a directory, so renaming this directory renames the variable.
    -   Since we use &ldquo;consolidated metadata&rdquo;, the variable names are also stored in `.zmetadata`.
    -   In general, Zarr stores (including `DirectoryStore`) have a `rename` function; to update `.zmetadata` we might have to &ldquo;re-consolidate&rdquo; the metadata.
-   we might want to copy the store and create a new version if traceability is important here


<a id="org0fba9e0"></a>

## Modifying attributes


<a id="orge0b2d44"></a>

## Sorting the data

Zarr stores the time coordinates as it receives them, so data added out of order will be stored that way.

-   [ ] proposal: add function to &ldquo;refragment&rdquo; a datasource by sorting and saving the sorted data as a new version
-   [ ] check: `open_mfdataset` should sort the coordinates before adding data, so multiple files added in a batch should always be in the correct order
-   [ ] check: is the data in a single chunk sorted?


<a id="org22122cc"></a>

# Flow charts


<a id="org51285f5"></a>

## Current configuration


<a id="orgf77e26d"></a>

### File hashing

![img](adding_data1.png)


<a id="org36d2b81"></a>

### Determining if a new version is needed

Note: current, the value of `new_version` is affected by the value of `force`, since `force`
sets `if_exists` to `"new"`.

![img](new_version5.png)


<a id="orgd1f632f"></a>

### What does datasource do with `if_exists` and `new_version`?

![img](datasource_flag_options.png)

Notes:

-   `update` **deletes** the existing data and writes the data provided (either new or combined)
-   &ldquo;combine data somehow&rdquo; doesn&rsquo;t allow for resolving conflicts


<a id="org8c52395"></a>

## Proposal

If we add a new flag `write_new_data_only`, the logic will look like this:

![img](proposal.png)

What happens in the remaining cases depends on whether there are conflicts between the new and existing data.
This expands the current options by allowing the use to specify how data is combined.

![img](proposal2.png)


<a id="org99bdbba"></a>

# Proposals


<a id="org00dcba2"></a>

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


<a id="org9ed0f71"></a>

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


<a id="org889c40b"></a>

# Suggested improvements


<a id="orgee499e1"></a>

## Flags for controlling how data is added

1.  add a new flag  `write_new_data_only` to replace `if_exists="new"`, since this behavior doesn&rsquo;t depend on conflicts, but &ldquo;combine&rdquo; and &ldquo;auto&rdquo; do. Alternate name: `overwrite`.
2.  make `force` have no side effects; update docstrings to make it clear what this does (maybe call it `force_add_seen_data` or something more descriptive); the warnings about skipping files we&rsquo;ve seen before should say that this can be bypassed by using the force flag
3.  replace `if_exists` by `on_conflict` (or `on_overlap`), with options: &ldquo;error&rdquo; (default), &ldquo;new&rdquo;, &ldquo;existing&rdquo;
4.  rename (or alias) `save_current` to `new_version`, since that reflects what actually happens (we could say in the docs that, if a new version is created, the data currently in the object store will be saved in the previous version)


<a id="orge1758df"></a>

## Functionality to add


<a id="orgf883e51"></a>

### Option to combine new data with existing


<a id="org1cf85d6"></a>

### Option to copy old version to new

If a new version is requested, and the data is not being overwritten


<a id="org3bac6ea"></a>

## Working with versions


<a id="org3ddc03e"></a>

### combining versions


<a id="org7ba536e"></a>

### deleting verisons


<a id="orgc043b73"></a>

### accessing versions


<a id="org9999d4e"></a>

### save to specific version


<a id="org262f482"></a>

### compare versions


<a id="orge882c47"></a>

### adding comments to versions


<a id="org165a1ec"></a>

## Editing datasources


<a id="org4b48488"></a>

### editing variable names


<a id="orgba80c13"></a>

### editing attributes


<a id="org95602cc"></a>

## Logging

-   log overlap times
-   log times written to
-   log new version created
-   log flags used


<a id="orgf10763c"></a>

## Questions


<a id="orgfa5977c"></a>

### how should missing data be handled when there are conflicts?

Options

-   follow `on_conflict`: use new or existing values on conflicts
-   use non-NaN value if there is one, otherwise follow `on_conflict`


<a id="orgeece7a7"></a>

### should we create a new version if &ldquo;on conflict&rdquo; is &ldquo;existing&rdquo;?

Suppose `new_version="auto"` and `on_conflict="existing"`.

-   **Not** creating a new version would be consistent with the principle: don&rsquo;t create new versions for non-destructive changes
-   creating a new version would be consistent with the principle: create new versions when there are conflicts.

Avoiding new versions when we don&rsquo;t need them seems reasonable.


<a id="orge458d05"></a>

## How-to

In all cases, if there is a warning about previously seen data, but you wish to add the data anyway, use `force=True`.


<a id="org49c49e2"></a>

### Edit existing data by adding missing values (but not changing existing values)

-   `on_conflict="existing"`
-   `new_version=False` best choice, since no old data is lost

Note: `new_version=False` is not *default* in flowcharts, but it could be.
Using `on_conflict="existing"` essentially restricts the new data to non-overlapping times, and then proceeds as in the
non-overlapping case.
See: [this question](#orgeece7a7).


<a id="org00d9dff"></a>

### Edit values in existing data

-   `on_conflict="new"`
-   `new_version=True` best choice, since old data could be lost


<a id="org160c761"></a>

### Replace all of the data in a datasource

For instance, if you have data that gets replaced regularly; see [Issue #591 discussion](https://github.com/openghg/openghg/issues/591#issuecomment-1551955017).

-   `write_new_data_only=True` (this might be called `overwrite`)
-   `new_version=False` will delete any data on the current version and write the new data in its place


<a id="org59598b3"></a>

### Add all data &ldquo;from scratch&rdquo;

This is the same as [Replace all of the data in a datasource](#org160c761), but if you want to save the current state of the data source, use `new_version=True`.


<a id="org01493ab"></a>

### View an old version

-   You can&rsquo;t :(
-   We need to add this feature

