
# Table of Contents

1.  [Summary](#orgc109e61)
2.  [What do we need our storage to do?](#orga60e840)
    1.  [Store data that can be retrieved by `xarray`](#org59af194)
    2.  [We need basic &ldquo;CRUD&rdquo; functionality:](#org2937d1e)
        1.  [Create a new storage instance](#org305fd0d)
        2.  [Retrieve the data](#org42ca0bd)
        3.  [Update existing data with new values](#orgba22ebd)
        4.  [Delete the data](#org06de18e)
    3.  [Extra optimizations](#orgfd5675a)
    4.  [We need to be able to edit variable names and attributes](#org8baf0b6)
3.  [Versioned storage](#org92642bb)



<a id="orgc109e61"></a>

# Summary

`Datasource` stores related data in a dictionary mapping keys to `LocalZarrStore` objects.


<a id="orga60e840"></a>

# What do we need our storage to do?


<a id="org59af194"></a>

## Store data that can be retrieved by `xarray`

For example:

-   a directory with netCDF files
-   a zarr store

This means that

-   the data consists of a collection of variables, coordinates, and dimensions
-   the data (and its components) have attributes


<a id="org2937d1e"></a>

## We need basic &ldquo;CRUD&rdquo; functionality:


<a id="org305fd0d"></a>

### Create a new storage instance

&#x2026;And insert initial data.


<a id="org42ca0bd"></a>

### Retrieve the data


<a id="orgba22ebd"></a>

### Update existing data with new values

Two distinct operations:

-   appending data along time axis
-   updating existing data with new values


<a id="org06de18e"></a>

### Delete the data


<a id="orgfd5675a"></a>

## Extra optimizations

-   quickly retrieve times where data is available (or a feature to check data availability along the time dimension)
-   &ldquo;delete&rdquo; + &ldquo;insert&rdquo; could be combined into an &ldquo;overwrite&rdquo; mode
-   &ldquo;upsert&rdquo;: insert new data and update existing data
-   &ldquo;copy&rdquo; without retrieving to memory and creating new storage in two steps


<a id="org8baf0b6"></a>

## We need to be able to edit variable names and attributes

-   Basic version: read data into memory, edit, overwrite existing data
-   Storage specific optimizations should be used if possilbe


<a id="org92642bb"></a>

# Versioned storage

Versioning can be implemented on top of a basic CRUD storage system, or could be integrated in the storage itself.

