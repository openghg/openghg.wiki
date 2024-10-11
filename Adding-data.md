
# Table of Contents

1.  [Introduction](#orgde843e1)
    1.  [Problem description](#org02a867d)
    2.  [Versioning](#org1f43bfe)
        1.  [Implementation/status](#orgef7ad5e)
        2.  [Principles](#org8d469ee)
        3.  [Additional functionality](#orgc5216a5)
    3.  [Hashing data files](#orgcd8bb75)
2.  [Related github issues](#org19d1fb0)
    1.  [How should `Datasource` handle new data being added?](#org6d96858)
    2.  [Implement &ldquo;insert&rdquo; or &ldquo;combine&rdquo; case for adding new data](#orgaf9ac9a)
3.  [User scenarios](#org858f9d7)
    1.  [Scenario 1: No previous datasource, new data added](#org8443c71)
    2.  [Scenario 2: Previous datasource, new data added, no overlapping times](#org9617dcc)
    3.  [Scenario 3: Previous datasource, new data added, times overlap](#org67b3931)
        1.  [Case 1: error on overlap](#orgf9c393b)
        2.  [Case 2: only add non-overlapping new data (if any)](#orgae227f4)
        3.  [Case 3: overwrite existing data](#org5fb17f4)
    4.  [Scenario 4: New data added, file hash previously seen](#orgb1d41b8)
    5.  [Scenario 5: Multiple additions are made to an existing datasource](#org4f40e00)
    6.  [Scenario 6: you want to completely replace existing data with new data](#org4ecfbf8)
4.  [Reasons data might not be added](#org938c946)
5.  [Modifying datasources for reasons other than adding overlapping data](#orgf38587a)
    1.  [Renaming](#org778c1ed)
    2.  [Modifying attributes](#org1e5cece)
    3.  [Sorting the data](#org0d89669)
6.  [Flow charts](#org162c7fa)
    1.  [Current configuration](#orgd889aae)
        1.  [File hashing](#org4017e2f)
        2.  [Determining if a new version is needed](#org89a62c6)
        3.  [What does datasource do with `if_exists` and `new_version`?](#org278e5de)
    2.  [Proposal](#org9cc75aa)
7.  [Proposals](#orgca42a4c)
    1.  [Summary of current options](#orgc572a46)
    2.  [Issues](#orgb326740)
8.  [Suggested improvements](#org8f55c52)
    1.  [Flags for controlling how data is added](#org15be46f)
    2.  [Functionality to add](#org7413ff3)
        1.  [Option to combine new data with existing](#org3ee4b43)
        2.  [Option to copy old version to new](#org037f902)
    3.  [Working with versions](#org6473ecb)
        1.  [combining versions](#org2139121)
        2.  [deleting verisons](#org485e005)
        3.  [accessing versions](#org76d0c90)
        4.  [save to specific version](#org8e4a326)
        5.  [compare versions](#orgd217136)
        6.  [adding comments to versions](#org17cd91e)
        7.  [copy one version to a different version number](#org4f21e71)
    4.  [Editing datasources](#org60f41c7)
        1.  [editing variable names](#orge5a4b2e)
        2.  [editing attributes](#org25052d4)
    5.  [Logging](#org9ba474d)
    6.  [Questions](#orge9b0f8a)
        1.  [how should missing data be handled when there are conflicts?](#orgf504d12)
        2.  [should we create a new version if &ldquo;on conflict&rdquo; is &ldquo;existing&rdquo;?](#org773d1b0)
    7.  [How-to](#orgec24644)
        1.  [Edit existing data by adding missing values (but not changing existing values)](#orge038fd8)
        2.  [Edit values in existing data](#org5964399)
        3.  [Replace all of the data in a datasource](#org0d47586)
        4.  [Add all data &ldquo;from scratch&rdquo;](#orgf0459f9)
        5.  [View an old version](#org7db994f)
        6.  [Restore an old version](#org51c9194)



<a id="orgde843e1"></a>

# Introduction

A *datasource* is a collection of data associated with a unique set of metadata (and tags).
To add data to the object store, we must determine which datasource the data belongs to (or if it should be a new datasource).

Currently, all datasources are time series, so extending/modifying data always happens along the time axis/dimension.


<a id="org02a867d"></a>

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


<a id="org1f43bfe"></a>

## Versioning

*Versions* track the history of a single data source.


<a id="orgef7ad5e"></a>

### Implementation/status

-   versions are managed by the `Datasource` class:
    -   each version is a separate Zarr store containing data for the datasource
    -   `Datasource` keeps a dictionary
-   currently, old versions are not accessible; this could be fixed by updating `_BaseData` and `SearchResults.retrieve()`
-   an alternative approach to versioning would be to manage versions in the metastore with a `version` key
-   [Versioned arrays in zarr](https://github.com/zarr-developers/zarr-specs/issues/76) might be another option.
    -   [Arraylake](https://docs.earthmover.io) is one such option
    -   Google&rsquo;s &ldquo;tensorstore&rdquo; has this ability too: [optionally-cooperative distributed B+ tree](https://google.github.io/tensorstore/kvstore/ocdbt/index.html#storage-format) Key-Value store driver creates a new version on every write (and makes this manageable somehow)


<a id="org8d469ee"></a>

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


<a id="orgc5216a5"></a>

### Additional functionality

-   We need to make it possible to retrieve past versions (only the most recent version is retrieve currently)
-   &ldquo;Rolling back&rdquo; to a previous version to undo a change could be useful
    -   Our versioning is linear (v1, v2, v3, etc&#x2026;)
    -   What happens when we roll back? One option is to increment the current version number, and then copy a previous


<a id="orgcd8bb75"></a>

## Hashing data files

-   We use file hashes to detect when data has previously been added.
-   By default, if a the hash of new data file has been seen before, that data is not added
-   If `force=True`, &ldquo;previously seen&rdquo; data can be added, but this automatically creates a new version of the datasource.
    -   This makes sense, *assuming* the file hashes are only stored when data is successfully added, and that they are removed when data is deleted.
    -   The hashing functionality is not totally reliable, so sometimes &ldquo;previously seen&rdquo; data is not actually in the object store.


<a id="org19d1fb0"></a>

# Related github issues


<a id="org6d96858"></a>

## How should `Datasource` handle new data being added?

Link: [Issue 591](https://github.com/openghg/openghg/issues/591)


<a id="orgaf9ac9a"></a>

## Implement &ldquo;insert&rdquo; or &ldquo;combine&rdquo; case for adding new data

Link: [Issue 881](https://github.com/openghg/openghg/issues/881)


<a id="org858f9d7"></a>

# User scenarios

Note:

-   Unless stated otherwise, in these scenarios we assume that the user has provided enough metadata to identify a unique datasource.
-   The &ldquo;steps&rdquo; outlined here are not necessarily what happens in the code; they are a mix of checks made and post-conditions


<a id="org8443c71"></a>

## Scenario 1: No previous datasource, new data added

-   add new datasource
-   create version 1


<a id="org9617dcc"></a>

## Scenario 2: Previous datasource, new data added, no overlapping times

-   check overlap
-   add new data to existing data
-   keep current version


<a id="org67b3931"></a>

## Scenario 3: Previous datasource, new data added, times overlap


<a id="orgf9c393b"></a>

### Case 1: error on overlap

Raising an error if overlap is detected is a safe default.


<a id="orgae227f4"></a>

### Case 2: only add non-overlapping new data (if any)

This case may arise when some data is missing from the object store, but is available on a file.
The goal here is to fill only the missing data.

Steps:

-   find overlapping times
-   add new data from non-overlapping times
-   keep current version (since this operation is non-destructive)


<a id="org5fb17f4"></a>

### Case 3: overwrite existing data

1.  Option 1: create a new version

    -   add new data, overwriting existing data on overlapping times
    -   increment version number

2.  Option 2: modify current version

    -   add new data, overwriting existing data on overlapping times
    -   keep current version


<a id="orgb1d41b8"></a>

## Scenario 4: New data added, file hash previously seen

-   by default, this data is not added
-   if the `force` flag is set to `True`, we currently add the data to a new version


<a id="org4f40e00"></a>

## Scenario 5: Multiple additions are made to an existing datasource

This could happen if:

-   data is added by looping over files and standardising each file separately
    -   for footprint data, a list of files can be standardised in a single step; this should be extended to all data types (if it hasn&rsquo;t been already)
-   new data is added as it arises

Ideally, this would result in the same state as adding all of the data at the same time, but Zarr stores data in the order it is received, so data added out of order will be stored that way. (Does this apply within a single chunk?)


<a id="org4ecfbf8"></a>

## Scenario 6: you want to completely replace existing data with new data

-   use `if_exists="new"`


<a id="org938c946"></a>

# Reasons data might not be added

-   missing data (or varying time periods) could raise an error unless `continuous=False` in `standardise_`


<a id="orgf38587a"></a>

# Modifying datasources for reasons other than adding overlapping data


<a id="org778c1ed"></a>

## Renaming

-   e.g. renaming data variables, coordinate, dimensions
-   this should be possible without copying the store
    -   A Zarr `DirectoryStore` stores the data for each variable in a directory, so renaming this directory renames the variable.
    -   Since we use &ldquo;consolidated metadata&rdquo;, the variable names are also stored in `.zmetadata`.
    -   In general, Zarr stores (including `DirectoryStore`) have a `rename` function; to update `.zmetadata` we might have to &ldquo;re-consolidate&rdquo; the metadata.
-   we might want to copy the store and create a new version if traceability is important here


<a id="org1e5cece"></a>

## Modifying attributes


<a id="org0d89669"></a>

## Sorting the data

Zarr stores the time coordinates as it receives them, so data added out of order will be stored that way.

-   [ ] proposal: add function to &ldquo;refragment&rdquo; a datasource by sorting and saving the sorted data as a new version
-   [ ] check: `open_mfdataset` should sort the coordinates before adding data, so multiple files added in a batch should always be in the correct order
-   [ ] check: is the data in a single chunk sorted?


<a id="org162c7fa"></a>

# Flow charts


<a id="orgd889aae"></a>

## Current configuration


<a id="org4017e2f"></a>

### File hashing

![img](adding_data1.png)


<a id="org89a62c6"></a>

### Determining if a new version is needed

Note: current, the value of `new_version` is affected by the value of `force`, since `force`
sets `if_exists` to `"new"`.

![img](new_version5.png)


<a id="org278e5de"></a>

### What does datasource do with `if_exists` and `new_version`?

![img](datasource_flag_options.png)

Notes:

-   `update` **deletes** the existing data and writes the data provided (either new or combined)
-   &ldquo;combine data somehow&rdquo; doesn&rsquo;t allow for resolving conflicts


<a id="org9cc75aa"></a>

## Proposal

If we add a new flag `write_new_data_only`, the logic will look like this:

![img](proposal.png)

What happens in the remaining cases depends on whether there are conflicts between the new and existing data.
This expands the current options by allowing the use to specify how data is combined.

![img](proposal2.png)


<a id="orgca42a4c"></a>

# Proposals


<a id="orgc572a46"></a>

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


<a id="orgb326740"></a>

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


<a id="org8f55c52"></a>

# Suggested improvements


<a id="org15be46f"></a>

## Flags for controlling how data is added

1.  add a new flag  `write_new_data_only` to replace `if_exists="new"`, since this behavior doesn&rsquo;t depend on conflicts, but &ldquo;combine&rdquo; and &ldquo;auto&rdquo; do. Alternate name: `overwrite`.
2.  make `force` have no side effects; update docstrings to make it clear what this does (maybe call it `force_add_seen_data` or something more descriptive); the warnings about skipping files we&rsquo;ve seen before should say that this can be bypassed by using the force flag
3.  replace `if_exists` by `on_conflict` (or `on_overlap`), with options: &ldquo;error&rdquo; (default), &ldquo;new&rdquo;, &ldquo;existing&rdquo;
4.  rename (or alias) `save_current` to `new_version`, since that reflects what actually happens (we could say in the docs that, if a new version is created, the data currently in the object store will be saved in the previous version)


<a id="org7413ff3"></a>

## Functionality to add


<a id="org3ee4b43"></a>

### Option to combine new data with existing

-   Use actual times in new data and existing data to determine overlaps (rather than using &ldquo;date ranges&rdquo;)


<a id="org037f902"></a>

### Option to copy old version to new

-   If a new version is requested, and the data is not being overwritten, then we need to combine the new data with the existing data.
-   One way to do this would be to load the existing data into memory, combine with the new data, then write this data set to a new version. This could potentially use a lot of memory (unless the merging is done in a &ldquo;lazy&rdquo; way)
-   Another option is to first copy the existing data to a new version, then combine the new data with that version. (This is more Zarr friendly, I think.)


<a id="org6473ecb"></a>

## Working with versions


<a id="org2139121"></a>

### combining versions


<a id="org485e005"></a>

### deleting verisons


<a id="org76d0c90"></a>

### accessing versions

To do this, we need to be able to pass a version to `_BaseData`


<a id="org8e4a326"></a>

### save to specific version


<a id="orgd217136"></a>

### compare versions


<a id="org17cd91e"></a>

### adding comments to versions


<a id="org4f21e71"></a>

### copy one version to a different version number


<a id="org60f41c7"></a>

## Editing datasources


<a id="orge5a4b2e"></a>

### editing variable names


<a id="org25052d4"></a>

### editing attributes


<a id="org9ba474d"></a>

## Logging

-   log overlap times
-   log times written to
-   log new version created
-   log flags used


<a id="orge9b0f8a"></a>

## Questions


<a id="orgf504d12"></a>

### how should missing data be handled when there are conflicts?

Options

-   follow `on_conflict`: use new or existing values on conflicts
-   use non-NaN value if there is one, otherwise follow `on_conflict`


<a id="org773d1b0"></a>

### should we create a new version if &ldquo;on conflict&rdquo; is &ldquo;existing&rdquo;?

Suppose `new_version="auto"` and `on_conflict="existing"`.

-   **Not** creating a new version would be consistent with the principle: don&rsquo;t create new versions for non-destructive changes
-   creating a new version would be consistent with the principle: create new versions when there are conflicts.

Avoiding new versions when we don&rsquo;t need them seems reasonable.


<a id="orgec24644"></a>

## How-to

In all cases, if there is a warning about previously seen data, but you wish to add the data anyway, use `force=True`.


<a id="orge038fd8"></a>

### Edit existing data by adding missing values (but not changing existing values)

-   `on_conflict="existing"`
-   `new_version=False` best choice, since no old data is lost

Note: `new_version=False` is not *default* in flowcharts, but it could be.
Using `on_conflict="existing"` essentially restricts the new data to non-overlapping times, and then proceeds as in the
non-overlapping case.
See: [this question](#org773d1b0).


<a id="org5964399"></a>

### Edit values in existing data

-   `on_conflict="new"`
-   `new_version=True` best choice, since old data could be lost


<a id="org0d47586"></a>

### Replace all of the data in a datasource

For instance, if you have data that gets replaced regularly; see [Issue #591 discussion](https://github.com/openghg/openghg/issues/591#issuecomment-1551955017).

-   `write_new_data_only=True` (this might be called `overwrite`)
-   `new_version=False` will delete any data on the current version and write the new data in its place


<a id="orgf0459f9"></a>

### Add all data &ldquo;from scratch&rdquo;

This is the same as [Replace all of the data in a datasource](#org0d47586), but if you want to save the current state of the data source, use `new_version=True`.


<a id="org7db994f"></a>

### View an old version

-   You can&rsquo;t :(
-   We need to add this feature


<a id="org51c9194"></a>

### Restore an old version

-   You can&rsquo;t :(
-   This could be faciliated by making a new version and copying an old version to the new one.

