
# Table of Contents

1.  [What does the object store do?](#org6c90b37)
2.  [Current components of the object store](#org9df7a23)
    1.  [`Metastore`](#org2fb24d7)
    2.  [`Datasource`](#orgbd13eb3)
    3.  [`_BaseStore`](#org581408f)
    4.  [`DataManager`](#org1f1763c)
    5.  [`Store` and `LocalZarrStore`](#orgcab0488)



<a id="org6c90b37"></a>

# What does the object store do?

-   Stores metadata and data
-   Metadata stored in *metastore*
-   Records in metastore have UUIDs that point to the data that belongs to that record
-   Records in metastore correspond to &ldquo;data sources&rdquo;: logical collections of data (e.g. observations at specific site and inlet height, for a specific gas, with a specific instrument)
-   Tracks what raw files have been standardised
-   Keeps versions of the data
-   Combines new data with existing


<a id="org9df7a23"></a>

# Current components of the object store


<a id="org2fb24d7"></a>

## `Metastore`


<a id="orgbd13eb3"></a>

## `Datasource`

-   has function for adding data to `LocalZarrStore`
-   has metadata that mostly mirrors the metastore record for that datasource
-   produces UUIDs on creation
-   manages versions


<a id="org581408f"></a>

## `_BaseStore`

-   coordinates adding metadata to `Metastore` and data to `Datasources`
-   also base class for data type specific classes that coordinate parsing data and adding data to object store
-   tracks file hashes


<a id="org1f1763c"></a>

## `DataManager`

-   used for editing metadata and data


<a id="orgcab0488"></a>

## `Store` and `LocalZarrStore`

-   manages zarr stores containing data
-   also manages versions
-   has functions for adding and deleteing data

