
# Table of Contents

1.  [Goals](#org5b75094)
2.  [Ideas](#org45dac83)
    1.  [Simple versioning: multiple copies of the data](#orgdee6f18)
        1.  [combining versions](#orgdf12b2e)
    2.  [Efficient versioning with indirection](#org593df1d)
    3.  [Versioning as a layer on top of storage](#orgfd520cc)
    4.  [Versioning by keeping deltas](#org0e1cf23)



<a id="org5b75094"></a>

# Goals

We would like to store multiple *versions* of the same datasource

1.  for traceability
2.  to fix mistakes when adding data to the object store
3.  to allow &ldquo;starting from scratch&rdquo; without losing existing data (same as point 1?)


<a id="org45dac83"></a>

# Ideas


<a id="orgdee6f18"></a>

## Simple versioning: multiple copies of the data

If each version is a separate copy of the data, then we can implement versioning at the `Datasource` level:

-   each datasource keeps a dictionary mapping version numbers to some type of storage (e.g. our `LocalZarrStore`, or a directory of netCDF files)
-   to combine new data with existing in a new version:
    1.  copy the existing data to a new version
    2.  insert the new data into new version
-   this means that the &ldquo;storage&rdquo; only needs to support:
    -   copying itself to a new location
    -   inserting new data

Let&rsquo;s look at how some operations could be implemented.


<a id="orgdf12b2e"></a>

### combining versions


<a id="org593df1d"></a>

## Efficient versioning with indirection

Using some form of &ldquo;indirection&rdquo; to avoid copying data unnecessarily.

Here &ldquo;indirection&rdquo; means using something that points to the data in place of the data.

For example:

-   if each chunk is a different file, use symbolic links to chunks that are not edited when modifying the data.
-   use Google&rsquo;s tensor store&rsquo;s fancy data structure: every modification to the data is a &ldquo;new version&rdquo; and there is some algorithm that decides what to fetch when there is overlapping data.
-   Git uses &ldquo;deltas&rdquo; of files, but that doesn&rsquo;t work for binary files. Still, with small chunks, git might work, since each commit will only need to save chunks if they change, and otherwise, it will point to old chunks.


<a id="orgfd520cc"></a>

## Versioning as a layer on top of storage

-   This would provide a &ldquo;versioned storage&rdquo; object for the datasource to use.
-   Is `Datasource` essentially just versioned storage?
    -   `Datasource` used to take care of storage on its own; when we added versions, a storage layer was added below `Datasource`&#x2026;
    -   `Datasource` has metadata
    -   `Datasource` could interpet options for writing and saving data
        -   `if_exists = "new"` and `save_current = "yes"`: create new version, select new version, insert data
        -   `if_exists = "combine"` and `save_current = "no"`: select current version, update/upsert data


<a id="org0e1cf23"></a>

## Versioning by keeping deltas

-   for each update, track times where data changes
-   not sure how this would work with zarr&#x2026;

