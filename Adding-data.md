
# Table of Contents

1.  [Introduction](#org4bb21ad)
    1.  [Problem description](#org0048b08)
    2.  [Versioning](#org731e309)
        1.  [Implementation/status](#orgd4887c6)
        2.  [Principles](#org3dc055e)
        3.  [Additional functionality](#org21848d0)
    3.  [Hashing data files](#orge156eec)
2.  [Related github issues](#org2c4be90)
    1.  [How should `Datasource` handle new data being added?](#org8b559ee)
    2.  [Implement &ldquo;insert&rdquo; or &ldquo;combine&rdquo; case for adding new data](#org090ce80)
3.  [User scenarios](#org77189c3)
    1.  [No previous datasource, new data added](#org56a0abd)
    2.  [Previous datasource, new data added, no overlapping times](#org129edb6)
    3.  [Previous datasource, new data added, times overlap](#orgdd21200)
        1.  [Case 1: error on overlap](#orgb50b43a)
        2.  [Case 2: only add non-overlapping new data (if any)](#org5fbd6a0)
        3.  [Case 3: overwrite existing data](#orga360220)
    4.  [New data added, file hash previously seen](#org53857c1)
    5.  [Multiple additions are made to an existing datasource](#org54492b4)
4.  [Reasons data might not be added](#org23c830d)
5.  [Modifying datasources for reasons other than adding overlapping data](#org9f5ba4a)
    1.  [Renaming](#orge5da0f1)
    2.  [Modifying attributes](#org10f8c0d)
    3.  [Sorting the data](#orge245112)
6.  [Flow charts](#orgeb1147c)
    1.  [Current configuration](#orgd10b703)
        1.  [File hashing](#org1a655c9)
        2.  [Determining if a new version is needed](#org02180e0)
        3.  [What does datasource do with `if_exists` and `new_version`?](#orgd97bed2)
    2.  [Proposal](#orga4ed900)
7.  [Summary of current options](#org2aa9f3f)
8.  [Issues/proposals](#org3e6fcf8)



<a id="org4bb21ad"></a>

# Introduction

A *datasource* is a collection of data associated with a unique set of metadata (and tags).
To add data to the object store, we must determine which datasource the data belongs to (or if it should be a new datasource).

Currently, all datasources are time series, so extending/modifying data always happens along the time axis/dimension.


<a id="org0048b08"></a>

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


<a id="org731e309"></a>

## Versioning

*Versions* track the history of a single data source.


<a id="orgd4887c6"></a>

### Implementation/status

-   versions are managed by the `Datasource` class:
    -   each version is a separate Zarr store containing data for the datasource
    -   `Datasource` keeps a dictionary
-   currently, old versions are not accessible; this could be fixed by updating `_BaseData` and `SearchResults.retrieve()`
-   an alternative approach to versioning would be to manage versions in the metastore with a `version` key
-   [Versioned arrays in zarr](https://github.com/zarr-developers/zarr-specs/issues/76) might be another option.
    -   [Arraylake](https://docs.earthmover.io) is one such option
    -   Google&rsquo;s &ldquo;tensorstore&rdquo; has this ability too: [optionally-cooperative distributed B+ tree](https://google.github.io/tensorstore/kvstore/ocdbt/index.html#storage-format) Key-Value store driver creates a new version on every write (and makes this manageable somehow)


<a id="org3dc055e"></a>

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


<a id="org21848d0"></a>

### Additional functionality

-   We need to make it possible to retrieve past versions (only the most recent version is retrieve currently)
-   &ldquo;Rolling back&rdquo; to a previous version to undo a change could be useful
    -   Our versioning is linear (v1, v2, v3, etc&#x2026;)
    -   What happens when we roll back? One option is to increment the current version number, and then copy a previous


<a id="orge156eec"></a>

## Hashing data files

-   We use file hashes to detect when data has previously been added.
-   By default, if a the hash of new data file has been seen before, that data is not added
-   If `force=True`, &ldquo;previously seen&rdquo; data can be added, but this automatically creates a new version of the datasource.
    -   This makes sense, *assuming* the file hashes are only stored when data is successfully added, and that they are removed when data is deleted.
    -   The hashing functionality is not totally reliable, so sometimes &ldquo;previously seen&rdquo; data is not actually in the object store.


<a id="org2c4be90"></a>

# Related github issues


<a id="org8b559ee"></a>

## How should `Datasource` handle new data being added?

Link: [Issue 591](https://github.com/openghg/openghg/issues/591)


<a id="org090ce80"></a>

## Implement &ldquo;insert&rdquo; or &ldquo;combine&rdquo; case for adding new data

Link: [Issue 881](https://github.com/openghg/openghg/issues/881)


<a id="org77189c3"></a>

# User scenarios

Note:

-   Unless stated otherwise, in these scenarios we assume that the user has provided enough metadata to identify a unique datasource.
-   The &ldquo;steps&rdquo; outlined here are not necessarily what happens in the code; they are a mix of checks made and post-conditions


<a id="org56a0abd"></a>

## No previous datasource, new data added

-   add new datasource
-   create version 1


<a id="org129edb6"></a>

## Previous datasource, new data added, no overlapping times

-   check overlap
-   add new data to existing data
-   keep current version


<a id="orgdd21200"></a>

## Previous datasource, new data added, times overlap


<a id="orgb50b43a"></a>

### Case 1: error on overlap

Raising an error if overlap is detected is a safe default.


<a id="org5fbd6a0"></a>

### Case 2: only add non-overlapping new data (if any)

This case may arise when some data is missing from the object store, but is available on a file.
The goal here is to fill only the missing data.

Steps:

-   find overlapping times
-   add new data from non-overlapping times
-   keep current version (since this operation is non-destructive)


<a id="orga360220"></a>

### Case 3: overwrite existing data

1.  Option 1: create a new version

    -   add new data, overwriting existing data on overlapping times
    -   increment version number

2.  Option 2: modify current version

    -   add new data, overwriting existing data on overlapping times
    -   keep current version


<a id="org53857c1"></a>

## New data added, file hash previously seen

-   by default, this data is not added
-   if the `force` flag is set to `True`, we currently add the data to a new version


<a id="org54492b4"></a>

## Multiple additions are made to an existing datasource

This could happen if:

-   data is added by looping over files and standardising each file separately
    -   for footprint data, a list of files can be standardised in a single step; this should be extended to all data types (if it hasn&rsquo;t been already)
-   new data is added as it arises

Ideally, this would result in the same state as adding all of the data at the same time, but Zarr stores data in the order it is received, so data added out of order will be stored that way. (Does this apply within a single chunk?)


<a id="org23c830d"></a>

# Reasons data might not be added

-   missing data (or varying time periods) could raise an error unless `continuous=False` in `standardise_`


<a id="org9f5ba4a"></a>

# Modifying datasources for reasons other than adding overlapping data


<a id="orge5da0f1"></a>

## Renaming

-   e.g. renaming data variables, coordinate, dimensions
-   this should be possible without copying the store
    -   A Zarr `DirectoryStore` stores the data for each variable in a directory, so renaming this directory renames the variable.
    -   Since we use &ldquo;consolidated metadata&rdquo;, the variable names are also stored in `.zmetadata`.
    -   In general, Zarr stores (including `DirectoryStore`) have a `rename` function; to update `.zmetadata` we might have to &ldquo;re-consolidate&rdquo; the metadata.
-   we might want to copy the store and create a new version if traceability is important here


<a id="org10f8c0d"></a>

## Modifying attributes


<a id="orge245112"></a>

## Sorting the data

Zarr stores the time coordinates as it receives them, so data added out of order will be stored that way.

-   [ ] proposal: add function to &ldquo;refragment&rdquo; a datasource by sorting and saving the sorted data as a new version
-   [ ] check: `open_mfdataset` should sort the coordinates before adding data, so multiple files added in a batch should always be in the correct order
-   [ ] check: is the data in a single chunk sorted?


<a id="orgeb1147c"></a>

# Flow charts


<a id="orgd10b703"></a>

## Current configuration


<a id="org1a655c9"></a>

### File hashing

![img](adding_data1.png)


<a id="org02180e0"></a>

### Determining if a new version is needed

Note: current, the value of `new_version` is affected by the value of `force`, since `force`
sets `if_exists` to `"new"`.

![img](new_version5.png)


<a id="orgd97bed2"></a>

### What does datasource do with `if_exists` and `new_version`?

![img](datasource_flag_options.png)

Notes:

-   `update` **deletes** the existing data and writes the data provided (either new or combined)
-   &ldquo;combine data somehow&rdquo; doesn&rsquo;t allow for resolving conflicts


<a id="orga4ed900"></a>

## Proposal


<a id="org2aa9f3f"></a>

# Summary of current options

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


<a id="org3e6fcf8"></a>

# Issues/proposals

-   `if_exists` is vague:
    -   the docstrings say &ldquo;what to do if existing data is present&rdquo;
    -   really, it is &ldquo;what to do if the new data overlaps/conflicts with the existing data&rdquo;
    -   if there is existing data present, but there is no conflict, the data is just added and this flag is ignored
    -   proposal: call this `on_conflict` or `on_overlap`
        -   &ldquo;auto&rdquo; &#x2013;> &ldquo;error&rdquo;
        -   &ldquo;combine&rdquo; &#x2013;> &ldquo;use<sub>new</sub>&rdquo;, &ldquo;keep<sub>existing</sub>&rdquo;
        -   no option to completely overwrite existing data here: add separate flag &ldquo;overwrite&rdquo; (see below)
-   `if_exists="new"` can be quite destructive, and probably should not be dependent on whether there is a conflict
    -   I think &ldquo;overwrite&rdquo; (or &ldquo;new<sub>data</sub><sub>only</sub>&rdquo;) is a more accurate description of what it does
    -   proposal: add separate `overwrite` (or `new_data_only`) flag
        -   if `overwrite` is True and `new_version` is False, the existing data is deleted and the current version will only contain the new data
        -   if `overwrite` is True and `new_version` is True, then the version is incremented and the the new version will only contain the new data
-   `force`
    -   message from `check_hashes` should say to use `force` to add files tagged as &ldquo;previously standardised&rdquo;
    -   docstrings in `read_file` should say &ldquo;ignore checks for previously standardised files&rdquo; (since we do not actually check if the data to be added is identical to the data stored)
-   I like `new_version` better than `save_current`, since it more directly describes what is happening

