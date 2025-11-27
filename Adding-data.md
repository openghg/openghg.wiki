author: Brendan Murphy
title: Options for adding new data to a datasource

# Introduction

A *datasource* is a collection of data associated with a unique set of
metadata (and tags). To add data to the object store, we must determine
which datasource the data belongs to (or if it should be a new
datasource).

Currently, all datasources are time series, so extending/modifying data
always happens along the time axis/dimension.

## Problem description

Once we have decided which datasource new data should be added to, we
need to deal with *how* that data is added.

1.  If the new data simply extends the existing data along the time
    axis, then we can just appended the data
2.  If the new data's time coordinate overlaps with the time coordinate
    of the existing data, we can:
    1.  add any data at time coordinates not in the existing data as in
        case 1
    2.  keep the existing data at overlapping times (i.e. do nothing
        further than step 2a), or
    3.  overwrite the existing data at overlapping times

Overwriting the existing data at overlapping times is the most
complicated case. For traceability and avoiding data destruction, we
would typically create a new version in this case.

Even if the correct datasource is known, there can be problems that
prevent new data from being added. These problems generally cannot be
detected from the metadata alone. For instance:

-   Detecting previously added data
    -   Every file added is hashed and that hash is stored.
    -   If the new data comes from a file whose hash has been seen
        before, it will be ignored.
-   Inferring the *period* (or *frequency*) of the data
    -   technically, these two concepts are different, but that is a
        different subject

## Versioning

*Versions* track the history of a single data source.

### Implementation/status

-   versions are managed by the `Datasource` class:
    -   each version is a separate Zarr store containing data for the
        datasource
    -   `Datasource` keeps a dictionary
-   currently, old versions are not accessible; this could be fixed by
    updating `_BaseData` and `SearchResults.retrieve()`
-   an alternative approach to versioning would be to manage versions in
    the metastore with a `version` key
-   [Versioned arrays in
    zarr](https://github.com/zarr-developers/zarr-specs/issues/76) might
    be another option.
    -   [Arraylake](https://docs.earthmover.io) is one such option
    -   Google's "tensorstore" has this ability too:
        [optionally-cooperative distributed B+
        tree](https://google.github.io/tensorstore/kvstore/ocdbt/index.html#storage-format)
        Key-Value store driver creates a new version on every write (and
        makes this manageable somehow)

### Principles

-   If the new data does not conflict with the existing data, then (the
    data should be appended and) a new version should not be created.
-   If the new data conflicts with the existing data and *the existing
    data will be overwritten* then a new version should be created for
    traceability
    -   In this case, the new version should have all of the data from
        the previous version, plus the new data
    -   This approach leads to data duplication, but we mainly need it
        for obs data, which is relatively small
-   Avoid creating new versions unless they are necessary
    -   In the worst case of creating a new version with every file
        added, the space occupied by the date is roughly **squared**
    -   A fancier versioning system could make this less painful
-   We assume that if the data has been seen before, then it will
    overlap, and thus default to creating a new version when hashes are
    ignored
-   Typically, we want to retain the existing data, with modifications,
    in the new version. However, we may want to allow creating a new
    version "from scratch". (Currently, this is usually what happens
    when a large number of problems need to be fixed, except the old
    data is deleted first.)

### Additional functionality

-   We need to make it possible to retrieve past versions (only the most
    recent version is retrieve currently)
-   "Rolling back" to a previous version to undo a change could be
    useful
    -   Our versioning is linear (v1, v2, v3, etc…)
    -   What happens when we roll back? One option is to increment the
        current version number, and then copy a previous

## Hashing data files

-   We use file hashes to detect when data has previously been added.
-   By default, if a the hash of new data file has been seen before,
    that data is not added
-   If `force=True`, "previously seen" data can be added, but this
    automatically creates a new version of the datasource.
    -   This makes sense, *assuming* the file hashes are only stored
        when data is successfully added, and that they are removed when
        data is deleted.
    -   The hashing functionality is not totally reliable, so sometimes
        "previously seen" data is not actually in the object store.

# Related github issues

## How should `Datasource` handle new data being added?

Link: [Issue 591](https://github.com/openghg/openghg/issues/591)

## Implement "insert" or "combine" case for adding new data

Link: [Issue 881](https://github.com/openghg/openghg/issues/881)

# User scenarios

Note:

-   Unless stated otherwise, in these scenarios we assume that the user
    has provided enough metadata to identify a unique datasource.
-   The "steps" outlined here are not necessarily what happens in the
    code; they are a mix of checks made and post-conditions

## Scenario 1: No previous datasource, new data added

-   add new datasource
-   create version 1

## Scenario 2: Previous datasource, new data added, no overlapping times

-   check overlap
-   add new data to existing data
-   keep current version

## Scenario 3: Previous datasource, new data added, times overlap

### Case 1: error on overlap

Raising an error if overlap is detected is a safe default.

### Case 2: only add non-overlapping new data (if any)

This case may arise when some data is missing from the object store, but
is available on a file. The goal here is to fill only the missing data.

Steps:

-   find overlapping times
-   add new data from non-overlapping times
-   keep current version (since this operation is non-destructive)

### Case 3: overwrite existing data

1.  Option 1: create a new version

    -   add new data, overwriting existing data on overlapping times
    -   increment version number

2.  Option 2: modify current version

    -   add new data, overwriting existing data on overlapping times
    -   keep current version

## Scenario 4: New data added, file hash previously seen

-   by default, this data is not added
-   if the `force` flag is set to `True`, we currently add the data to a
    new version

## Scenario 5: Multiple additions are made to an existing datasource

This could happen if:

-   data is added by looping over files and standardising each file
    separately
    -   for footprint data, a list of files can be standardised in a
        single step; this should be extended to all data types (if it
        hasn't been already)
-   new data is added as it arises

Ideally, this would result in the same state as adding all of the data
at the same time, but Zarr stores data in the order it is received, so
data added out of order will be stored that way. (Does this apply within
a single chunk?)

## Scenario 6: you want to completely replace existing data with new data

-   use `if_exists="new"`

# Reasons data might not be added

-   missing data (or varying time periods) could raise an error unless
    `continuous=False` in `standardise_`

# Modifying datasources for reasons other than adding overlapping data

## Renaming

-   e.g. renaming data variables, coordinate, dimensions
-   this should be possible without copying the store
    -   A Zarr `DirectoryStore` stores the data for each variable in a
        directory, so renaming this directory renames the variable.
    -   Since we use "consolidated metadata", the variable names are
        also stored in `.zmetadata`.
    -   In general, Zarr stores (including `DirectoryStore`) have a
        `rename` function; to update `.zmetadata` we might have to
        "re-consolidate" the metadata.
-   we might want to copy the store and create a new version if
    traceability is important here

## Modifying attributes

## Sorting the data

Zarr stores the time coordinates as it receives them, so data added out
of order will be stored that way.

-   ☐ proposal: add function to "refragment" a datasource by sorting and
    saving the sorted data as a new version
-   ☐ check: `open_mfdataset` should sort the coordinates before adding
    data, so multiple files added in a batch should always be in the
    correct order
-   ☐ check: is the data in a single chunk sorted?

# Flow charts

## Current configuration

### File hashing

``` mermaid
flowchart TD
   input[/data file/]
   input --> hash

   prevSeen{hash previously seen?}
   hash --> prevSeen

   parse[parse]
   parsedData([parsed data])
   parse-->parsedData

   forceTrue{force == True?}
   prevSeen-->|no|parse
   prevSeen-->|yes|forceTrue

   forceTrueNo([don't process])
   forceTrue-->|no|forceTrueNo
   forceTrue-->|yes|parse
```

### Determining if a new version is needed

Note: current, the value of `new_version` is affected by the value of
`force`, since `force` sets `if_exists` to `"new"`.

``` mermaid
flowchart TD
   title[Finding value of new_version]
   title~~~start

   style title fill:#FFF,stroke:#FFF


   start[/User specifies: if_exists, save_current, force/]

   saveCurrent{save_current}
   start-->saveCurrent

   saveCurrentAuto{force}
   setNewVersionTrue[set: new_version = True]
   setNewVersionFalse[set: new_version = False]

   saveCurrent-->|auto|saveCurrentAuto
   saveCurrent-->|yes|setNewVersionTrue
   saveCurrent-->|no|setNewVersionFalse

   saveCurrentAutoForceTrue[set: if_exists = new]
   saveCurrentAuto-->|True|saveCurrentAutoForceTrue
   saveCurrentAutoForceTrue-->setNewVersionTrue

   saveCurrentAutoForceFalse{if_exists == auto}
   saveCurrentAuto-->|False|saveCurrentAutoForceFalse
   saveCurrentAutoForceFalse-->|True|setNewVersionFalse
   saveCurrentAutoForceFalse-->|False|setNewVersionTrue
```

### What does datasource do with `if_exists` and `new_version`?

``` mermaid
flowchart TD
    new[/new data/]
    existing[/existing data/]
    daterange[find date ranges]
    new & existing --> daterange

    overlap{date ranges overlap?}
    daterange --> overlap

    overlapNo([add new data to store<br>at current version])
    overlap-->|no|overlapNo

    existsNew{if_exists == new}
    overlap-->|yes|existsNew

    existsNewYes{new_version == True}
    existsNew-->|yes|existsNewYes

    existsNewYesYes([add new data to store<br> at current version + 1])
    existsNewYesNo([update store w/ new data<br> at current version])
    existsNewYes-->|yes|existsNewYesYes
    existsNewYes-->|no|existsNewYesNo

    existsNewNo{if_exists == combine}
    existsNew-->|no|existsNewNo

    existsNewNoYes([NotImplementedError])
    existsNewNoNo([DataOverlapError <br>if_exists = auto])
    existsNewNo-->|yes|existsNewNoYes
    existsNewNo-->|no|existsNewNoNo

    combine[combine data somehow]
    existsNewNoYes-->combine

    combineNewVersion{new_version == True}
    combine-->combineNewVersion

    combineNewVersionYes([add combined data to store<br> at current version + 1])
    combineNewVersionNo([update store w/ combined data<br> at current version])
    combineNewVersion-->|yes|combineNewVersionYes
    combineNewVersion-->|no|combineNewVersionNo
```

Notes:

-   `update` **deletes** the existing data and writes the data provided
    (either new or combined)
-   "combine data somehow" doesn't allow for resolving conflicts

## Proposal

If we add a new flag `write_new_data_only`, the logic will look like
this:

``` mermaid
flowchart LR
    subgraph hl [Hashing and Lookup]
        direction TB
        new[/new data/]

        seen{hash seen before?}
        new-->|check hash|seen

        seenYes{force}
        seenNo[process data]
        seen-->|yes|seenYes
        seen-->|no|seenNo

        seenYesForceFalse([don't process data])
        seenYes-->|True|seenNo
        seenYes-->|False|seenYesForceFalse

        seenNo-->dsLookUp[datasource lookup]
    end

    subgraph ds1 [Datasource logic 1]
        direction TB
        dsLookup2[datasource lookup]-->newDS{new datasource?}

        newDSTrue([create datasource<br>add data to v1])
        newDS-->|True|newDSTrue

        newDSFalse{write_new_data_only}
        newDS-->|False|newDSFalse

        writeNewOnlyTrue
        newDSFalse-->|True|writeNewOnlyTrue{new_version}
        newDSFalse-->|False|checkOverlap[check overlap with new data]

        newVersionFalse([delete data in current version<br>write new data to current version])
        newVersionNotFalse([create new version<br>write new data to new version<br>old data in previous version])
        writeNewOnlyTrue-->|False|newVersionFalse
        writeNewOnlyTrue-->|True or auto|newVersionNotFalse

    end
    hl --> ds1
```

What happens in the remaining cases depends on whether there are
conflicts between the new and existing data. This expands the current
options by allowing the use to specify how data is combined.

``` mermaid
flowchart TB

    checkOverlap2[check overlap with new data]
    overlap{data overlaps?<br>i.e. data conflicts?}
    checkOverlap2-->overlap

    overlapFalse[if new_version auto,<br>set new_version = False]
    overlap-->|False|overlapFalse

    overlapTrue[if new_version auto,<br>set new_version = True]
    overlap-->|True|overlapTrue

    combinedKeepExisting[combine new and existing data<br>keep existing data on any conflicts]
    combinedUseNew[combine new and existing data<br>overwrite existing data on any conflicts]

    overlapFalse-->combinedKeepExisting

    onConflict{on_conflict}
    overlapTrue-->onConflict

    onConflictError([DataOverlapError])
    onConflict-->|error|onConflictError
    onConflict-->|new|combinedUseNew
    onConflict-->|existing|combinedKeepExisting

    newVersion{new_version}
    combinedKeepExisting & combinedUseNew --> newVersion

    newVersionTrue([write combined data to new version])
    newVersionFalse([write combined data to current version])
    newVersion-->|True|newVersionTrue
    newVersion-->|False|newVersionFalse

    newVersionAuto{data overlaps?}
    newVersion-.->|auto|newVersionAuto
    newVersionAuto-.->|yes|newVersionTrue
    newVersionAuto-.->|no|newVersionFalse
```

# Proposals

## Summary of current options

-   if date ranges do not overlap, data is added to current version
    -   we do not use `if_exists` or `new_version` in this case
-   if date ranges overlap:
    -   `if_exists == "new"`: zarr store will only contain the new data
        passed in
        -   `new_version == True`: create new version, which will only
            contain new data
        -   `new_version == False`: **overwrite** current version with
            new data
    -   `if_exists == "combine"`: new and existing data is combined
        somehow (in theory…)
        -   `new_version == True`: create new version, containing the
            combined data
            -   the state of the data before adding the new data is
                saved on the previous version
            -   this can be reversed
        -   `new_version == False`: **overwrite** current version with
            the combined data
            -   this is effectively "editing" the existing data,
                although there is no option to control what happens at
                overlapping times
            -   this cannot be reversed
    -   `if_exists == "auto"`: `DataOverlapError`
        -   so if `if_exists == "auto"`, then we raise an error on
            conflict/overlap
-   the user can set `new_version` directly:
    -   if `save_current` is "yes", `new_version` will be True
    -   if `save_current` is "no", `new_version` will be False
-   if `save_current` is "auto" and
    -   `if_exists` is "auto", then `new_version` is False
    -   `if_exists` is not "auto", then `new_version` is True
        -   if `force` is True, then `if_exists` is set to "new", so
            `new_version` will be True

## Issues

-   `if_exists` is vague:
    -   the docstrings say "what to do if existing data is present"
    -   really, it is "what to do if the new data overlaps/conflicts
        with the existing data"
    -   if there is existing data present, but there is no conflict, the
        data is just added and this flag is ignored
    -   proposal: call this `on_conflict` or `on_overlap`
        -   `"auto"` –\> `"error"`
        -   `"combine"` –\> `"use_new"`, `"keep_existing"`
        -   no option to completely overwrite existing data here: add
            separate flag `"overwrite"` (see below)
-   `if_exists="new"` can be quite destructive, and probably should not
    be dependent on whether there is a conflict
    -   I think `"overwrite"` (or `"new_data_only"`) is a more accurate
        description of what it does
    -   proposal: add separate `overwrite` (or `new_data_only`) flag
        -   if `overwrite` is True and `new_version` is False, the
            existing data is deleted and the current version will only
            contain the new data
        -   if `overwrite` is True and `new_version` is True, then the
            version is incremented and the the new version will only
            contain the new data
-   `force`
    -   message from `check_hashes` should say to use `force` to add
        files tagged as "previously standardised"
    -   docstrings in `read_file` should say "ignore checks for
        previously standardised files" (since we do not actually check
        if the data to be added is identical to the data stored)
-   I like `new_version` better than `save_current`, since it more
    directly describes what is happening

# Suggested improvements

## Flags for controlling how data is added

1.  add a new flag `write_new_data_only` to replace `if_exists="new"`,
    since this behavior doesn't depend on conflicts, but "combine" and
    "auto" do. Alternate name: `overwrite`.
2.  make `force` have no side effects; update docstrings to make it
    clear what this does (maybe call it `force_add_seen_data` or
    something more descriptive); the warnings about skipping files we've
    seen before should say that this can be bypassed by using the force
    flag
3.  replace `if_exists` by `on_conflict` (or `on_overlap`), with
    options: "error" (default), "new", "existing"
4.  rename (or alias) `save_current` to `new_version`, since that
    reflects what actually happens (we could say in the docs that, if a
    new version is created, the data currently in the object store will
    be saved in the previous version)

## Functionality to add

### Option to combine new data with existing

-   Use actual times in new data and existing data to determine overlaps
    (rather than using "date ranges")

### Option to copy old version to new

-   If a new version is requested, and the data is not being
    overwritten, then we need to combine the new data with the existing
    data.
-   One way to do this would be to load the existing data into memory,
    combine with the new data, then write this data set to a new
    version. This could potentially use a lot of memory (unless the
    merging is done in a "lazy" way)
-   Another option is to first copy the existing data to a new version,
    then combine the new data with that version. (This is more Zarr
    friendly, I think.)

## Working with versions

### combining versions

### deleting verisons

### accessing versions

To do this, we need to be able to pass a version to `_BaseData`

### save to specific version

### compare versions

### adding comments to versions

### copy one version to a different version number

## Editing datasources

### editing variable names

### editing attributes

## Logging

-   log overlap times
-   log times written to
-   log new version created
-   log flags used

## Questions

### how should missing data be handled when there are conflicts?

Options

-   follow `on_conflict`: use new or existing values on conflicts
-   use non-NaN value if there is one, otherwise follow `on_conflict`

### should we create a new version if "on conflict" is "existing"?

Suppose `new_version="auto"` and `on_conflict="existing"`.

-   **Not** creating a new version would be consistent with the
    principle: don't create new versions for non-destructive changes
-   creating a new version would be consistent with the principle:
    create new versions when there are conflicts.

Avoiding new versions when we don't need them seems reasonable.

## How-to

In all cases, if there is a warning about previously seen data, but you
wish to add the data anyway, use `force=True`.

### Edit existing data by adding missing values (but not changing existing values)

-   `on_conflict="existing"`
-   `new_version=False` best choice, since no old data is lost

Note: `new_version=False` is not *default* in flowcharts, but it could
be. Using `on_conflict="existing"` essentially restricts the new data to
non-overlapping times, and then proceeds as in the non-overlapping case.
See:
[8.6.2](#*should we create a new version if "on conflict" is "existing"?).

### Edit values in existing data

-   `on_conflict="new"`
-   `new_version=True` best choice, since old data could be lost

### Replace all of the data in a datasource

For instance, if you have data that gets replaced regularly; see [Issue
\#591
discussion](https://github.com/openghg/openghg/issues/591#issuecomment-1551955017).

-   `write_new_data_only=True` (this might be called `overwrite`)
-   `new_version=False` will delete any data on the current version and
    write the new data in its place

### Add all data "from scratch"

This is the same as [8.7.3](#*Replace all of the data in a datasource),
but if you want to save the current state of the data source, use
`new_version=True`.

### View an old version

-   You can't :(
-   We need to add this feature

### Restore an old version

-   You can't :(
-   This could be faciliated by making a new version and copying an old
    version to the new one.

# Status of Issue 881

## Class diagrams for storage submodule

Updated Thu, 27 Nov 2025:
```mermaid
---
title: storage
---
classDiagram
    class Store {
        <<abstract>>
        - \_\_bool__(self) bool
        - \_\_repr__(self) str
        + insert(self, data, on_overlap) None*
        + update(self, data, on_nonoverlap) None*
        + upsert(self, data) None
        + get(self) xr.Dataset*
        + clear(self) None*
        + overwrite(self, data) None
        + delete(self) None
        + copy_to(self, other) None
        + bytes_stored(self) int
    }

    class MemoryStore {
        - \_\_init__(self, data, append_dim, index_options) None
        - \_\_repr__(self) str
        - \_\_bool__(self) bool
        + clear(self) None
        - \_overlap_determiner(self) OverlapDeterminer
        + insert(self, data, on_overlap) None
        + update(self, data, on_nonoverlap) None
        + get(self) xr.Dataset
        + bytes_stored(self) int
    }

    class OverlapDeterminer {
        - \_\_init__(self, index, **index_options) None
        + overlaps(self, other) npt.NDArray[np.bool_]
        + nonoverlaps(self, other) npt.NDArray[np.bool_]
        + has_overlaps(self, other) bool
        + has_nonoverlaps(self, other) bool
        + select_overlaps(self, ds, dim) xr.Dataset
        + select_nonoverlaps(self, ds, dim) xr.Dataset
    }

    class VersionedStore {
        - \_\_bool__(self) bool
        + has_data(self, version) bool
        + bytes_stored(self) int
    }

    class VersionedMemoryStore {
        - \_\_init__(self, data, append_dim, index_options, default_version) None
        + data(self) xr.Dataset | None
        + data(self, value) None
    }

    class ZarrStore ~ZST~ {
        - \_\_init__(self, zarr_store, append_dim, index_options, compressor, filters, encoding, **to_zarr_kwargs) None
        + to_zarr_kwargs(self) dict
        + to_zarr_kwargs(self, value) None
        + store(self) ZST
        - \_overlap_determiner(self) OverlapDeterminer
        - \_\_bool__(self) bool
        + clear(self) None
        + bytes_stored(self) int
        - \_get(self, sort) xr.Dataset
        + get(self) xr.Dataset
        + insert(self, data, on_overlap) None
        + update(self, data, on_nonoverlap) None
    }

    class VersionedZarrStore {
        - \_\_init__(self, factory, versions, append_dim, index_options, compressor, filters, encoding, **to_zarr_kwargs) None
        - \_store(self) ZST
        - \_store(self, value) None
        + copy_to_version(self, v) None
    }

    VersionedStore ..|> Store

    VersionedStore --|> openghg.util._versioning.Versioning

    MemoryStore ..|> Store

    VersionedMemoryStore --|> VersionedStore

    VersionedMemoryStore --|> SimpleVersioning

    VersionedMemoryStore --|> MemoryStore

    ZarrStore ..|> Store

    VersionedZarrStore --|> VersionedStore

    VersionedZarrStore --|> SimpleVersioning

    VersionedZarrStore --|> ZarrStore
```

```mermaid
---
title: _versioning.py
---
classDiagram
    class HasDelete {
        <<interface>>
        + delete(self) None
    }

    class Versioning {
        <<abstract>>
        + versions(self) list[str]*
        + current_version(self) str*
        + checkout_version(self, v) None*
        + create_version(self, v, checkout, copy_current) None*
        + delete_version(self, v) None*
        + remember_current_version(self) Iterator[None]
    }

    class SimpleVersioning ~T~ {
        - \_\_init__(self, factory, versions, **kwargs) None
        + versions(self) list[str]
        + current_version(self) str
        - \_current(self) T
        - \_current(self, value) None
        + checkout_version(self, v) None
        + copy_to_version(self, v) None
        + create_version(self, v, checkout, copy_current) None
        + delete_version(self, v) None
        + delete_all_versions(self) None
    }

    class VersionError

    class VersionedDict {
        - \_\_init__(self, iterable) None
        + data(self) dict
    }

    class VersionedList {
        - \_\_init__(self, iterable) None
        + data(self) list
    }

    VersionError --|> Exception

    SimpleVersioning ..|> Versioning

    VersionedList --|> SimpleVersioning

    VersionedList --|> collections.UserList

    VersionedDict --|> SimpleVersioning

    VersionedDict --|> collections.UserDict
```
