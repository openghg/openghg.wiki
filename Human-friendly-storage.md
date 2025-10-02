# Human-readable storage

Part of the purpose of OpenGHG is to organise data using metadata, rather than directory structures or file names.
We use UUIDs to achieve this, but this makes the data storage opaque, and is a turn-off to some users.

A human readable option for storing data by automatically generating file paths based on metadata, while still retaining search by metadata (and some method for ensuring unique paths) could potentially make the object store more appealing.

## Implementation ideas

1. create read-only object stores based on existing collections of data stored using structure directories and specific filename formats
   - we can create a metastore by parsing diretories and file names, and store the paths with the extracted metadata
   - for example, in the `/group/chem/acrg/LPDM/fp_NAME` directory on Blue Pebble, the first level of directories is "domain" (in upper case), the second level is "{site (upper case)}-{inlet}", the next level is "species", and within these species directories are files of the form `{SITE}-{inlet magl}__{MODEL}__{MET MODEL}_{DOMAIN}_{species}_{year}{month}.nc`
2. automatically generate human readable paths for storing data, based on metadata
   - this is like the "autofile" feature of the bibliography manager "bibdesk"
   - users can specify a template for making folders and file names, and these will be filled using the metadata provide (with some extra hash/number/version at the end of the file to ensure uniqueness)
   
Option 2 would be read/write. Option 1 is read only (for simplicity).

