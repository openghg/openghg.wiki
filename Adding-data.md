
# Table of Contents

1.  [Introduction](#org729cba6)
    1.  [Problem description](#orgb6113ae)
    2.  [Versioning](#org010b9e8)
        1.  [Implementation/status](#org4c9ce89)
        2.  [Principles](#org35f1683)
        3.  [Additional functionality](#org031bbeb)
    3.  [Hashing data files](#org7d0dc58)
2.  [Related github issues](#orgf5b00f6)
    1.  [How should `Datasource` handle new data being added?](#org42e312c)
    2.  [Implement &ldquo;insert&rdquo; or &ldquo;combine&rdquo; case for adding new data](#org536229f)
3.  [User scenarios](#orga281952)
    1.  [No previous datasource, new data added](#orgeb37d49)
    2.  [Previous datasource, new data added, no overlapping times](#org7784e3f)
    3.  [Previous datasource, new data added, times overlap](#orgcd8ead1)
        1.  [Case 1: error on overlap](#org15a36ab)
        2.  [Case 2: only add non-overlapping new data (if any)](#org8e6fc26)
        3.  [Case 3: overwrite existing data](#orgc2b78c0)
    4.  [New data added, file hash previously seen](#org5974432)
    5.  [Multiple additions are made to an existing datasource](#org44ec0b0)
4.  [Reasons data might not be added](#org7cd3401)
5.  [Modifying datasources for reasons other than adding overlapping data](#org7d3e324)
    1.  [Renaming](#orgd72d231)
    2.  [Modifying attributes](#org229e6a4)
    3.  [Sorting the data](#orge957b9f)
6.  [Flow charts](#org41d2450)
    1.  [Current configuration](#org766b87b)
        1.  [File hashing](#orgdc05580)
        2.  [Determining if a new version is needed](#orge33d376)
        3.  [What does datasource do with `if_exists` and `new_version`?](#org71657c3)
    2.  [Proposal](#orgf4c703b)
7.  [Proposals](#org128db08)
    1.  [Summary of current options](#org905452a)
    2.  [Issues](#orgb5bfc61)
    3.  [Proposal](#org86e7c1a)



<a id="org729cba6"></a>

# Introduction

A *datasource* is a collection of data associated with a unique set of metadata (and tags).
To add data to the object store, we must determine which datasource the data belongs to (or if it should be a new datasource).

Currently, all datasources are time series, so extending/modifying data always happens along the time axis/dimension.


<a id="orgb6113ae"></a>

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


<a id="org010b9e8"></a>

## Versioning

*Versions* track the history of a single data source.


<a id="org4c9ce89"></a>

### Implementation/status

-   versions are managed by the `Datasource` class:
    -   each version is a separate Zarr store containing data for the datasource
    -   `Datasource` keeps a dictionary
-   currently, old versions are not accessible; this could be fixed by updating `_BaseData` and `SearchResults.retrieve()`
-   an alternative approach to versioning would be to manage versions in the metastore with a `version` key
-   [Versioned arrays in zarr](https://github.com/zarr-developers/zarr-specs/issues/76) might be another option.
    -   [Arraylake](https://docs.earthmover.io) is one such option
    -   Google&rsquo;s &ldquo;tensorstore&rdquo; has this ability too: [optionally-cooperative distributed B+ tree](https://google.github.io/tensorstore/kvstore/ocdbt/index.html#storage-format) Key-Value store driver creates a new version on every write (and makes this manageable somehow)


<a id="org35f1683"></a>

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


<a id="org031bbeb"></a>

### Additional functionality

-   We need to make it possible to retrieve past versions (only the most recent version is retrieve currently)
-   &ldquo;Rolling back&rdquo; to a previous version to undo a change could be useful
    -   Our versioning is linear (v1, v2, v3, etc&#x2026;)
    -   What happens when we roll back? One option is to increment the current version number, and then copy a previous


<a id="org7d0dc58"></a>

## Hashing data files

-   We use file hashes to detect when data has previously been added.
-   By default, if a the hash of new data file has been seen before, that data is not added
-   If `force=True`, &ldquo;previously seen&rdquo; data can be added, but this automatically creates a new version of the datasource.
    -   This makes sense, *assuming* the file hashes are only stored when data is successfully added, and that they are removed when data is deleted.
    -   The hashing functionality is not totally reliable, so sometimes &ldquo;previously seen&rdquo; data is not actually in the object store.


<a id="orgf5b00f6"></a>

# Related github issues


<a id="org42e312c"></a>

## How should `Datasource` handle new data being added?

Link: [Issue 591](https://github.com/openghg/openghg/issues/591)


<a id="org536229f"></a>

## Implement &ldquo;insert&rdquo; or &ldquo;combine&rdquo; case for adding new data

Link: [Issue 881](https://github.com/openghg/openghg/issues/881)


<a id="orga281952"></a>

# User scenarios

Note:

-   Unless stated otherwise, in these scenarios we assume that the user has provided enough metadata to identify a unique datasource.
-   The &ldquo;steps&rdquo; outlined here are not necessarily what happens in the code; they are a mix of checks made and post-conditions


<a id="orgeb37d49"></a>

## No previous datasource, new data added

-   add new datasource
-   create version 1


<a id="org7784e3f"></a>

## Previous datasource, new data added, no overlapping times

-   check overlap
-   add new data to existing data
-   keep current version


<a id="orgcd8ead1"></a>

## Previous datasource, new data added, times overlap


<a id="org15a36ab"></a>

### Case 1: error on overlap

Raising an error if overlap is detected is a safe default.


<a id="org8e6fc26"></a>

### Case 2: only add non-overlapping new data (if any)

This case may arise when some data is missing from the object store, but is available on a file.
The goal here is to fill only the missing data.

Steps:

-   find overlapping times
-   add new data from non-overlapping times
-   keep current version (since this operation is non-destructive)


<a id="orgc2b78c0"></a>

### Case 3: overwrite existing data

1.  Option 1: create a new version

    -   add new data, overwriting existing data on overlapping times
    -   increment version number

2.  Option 2: modify current version

    -   add new data, overwriting existing data on overlapping times
    -   keep current version


<a id="org5974432"></a>

## New data added, file hash previously seen

-   by default, this data is not added
-   if the `force` flag is set to `True`, we currently add the data to a new version


<a id="org44ec0b0"></a>

## Multiple additions are made to an existing datasource

This could happen if:

-   data is added by looping over files and standardising each file separately
    -   for footprint data, a list of files can be standardised in a single step; this should be extended to all data types (if it hasn&rsquo;t been already)
-   new data is added as it arises

Ideally, this would result in the same state as adding all of the data at the same time, but Zarr stores data in the order it is received, so data added out of order will be stored that way. (Does this apply within a single chunk?)


<a id="org7cd3401"></a>

# Reasons data might not be added

-   missing data (or varying time periods) could raise an error unless `continuous=False` in `standardise_`


<a id="org7d3e324"></a>

# Modifying datasources for reasons other than adding overlapping data


<a id="orgd72d231"></a>

## Renaming

-   e.g. renaming data variables, coordinate, dimensions
-   this should be possible without copying the store
    -   A Zarr `DirectoryStore` stores the data for each variable in a directory, so renaming this directory renames the variable.
    -   Since we use &ldquo;consolidated metadata&rdquo;, the variable names are also stored in `.zmetadata`.
    -   In general, Zarr stores (including `DirectoryStore`) have a `rename` function; to update `.zmetadata` we might have to &ldquo;re-consolidate&rdquo; the metadata.
-   we might want to copy the store and create a new version if traceability is important here


<a id="org229e6a4"></a>

## Modifying attributes


<a id="orge957b9f"></a>

## Sorting the data

Zarr stores the time coordinates as it receives them, so data added out of order will be stored that way.

-   [ ] proposal: add function to &ldquo;refragment&rdquo; a datasource by sorting and saving the sorted data as a new version
-   [ ] check: `open_mfdataset` should sort the coordinates before adding data, so multiple files added in a batch should always be in the correct order
-   [ ] check: is the data in a single chunk sorted?


<a id="org41d2450"></a>

# Flow charts


<a id="org766b87b"></a>

## Current configuration


<a id="orgdc05580"></a>

### File hashing

![img](adding_data1.png)


<a id="orge33d376"></a>

### Determining if a new version is needed

Note: current, the value of `new_version` is affected by the value of `force`, since `force`
sets `if_exists` to `"new"`.

![img](new_version5.png)


<a id="org71657c3"></a>

### What does datasource do with `if_exists` and `new_version`?

![img](datasource_flag_options.png)

Notes:

-   `update` **deletes** the existing data and writes the data provided (either new or combined)
-   &ldquo;combine data somehow&rdquo; doesn&rsquo;t allow for resolving conflicts


<a id="orgf4c703b"></a>

## Proposal

![img](proposal.png)

What happens in the remaining cases depends on whether there are conflicts between the new and existing data.

![img](proposal2.png)


<a id="org128db08"></a>

# Proposals


<a id="org905452a"></a>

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


<a id="orgb5bfc61"></a>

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


<a id="org86e7c1a"></a>

## Proposal

