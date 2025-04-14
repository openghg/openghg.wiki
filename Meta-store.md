We store metadata in a database called the *metastore*.
Our current database backend is `TinyDB`, which store "documents" in JSON files.
This provides flexible storage, with no fixed schema for the metadata.

We have an interface for the metastore, the `Metastore` abstract base class.
This defines the operations the metastore should support, including:
- `search` by a dictionary of metadata to match
- `insert` a new metadata document/record/entry by passing a dictionary
- `update` an entry specified by search metadata; this entry's metadata can be updated, or parts of its metadata can be deleted
- `delete` an entry specified by search metadata

Our implementation of this in terms of `TinyDB` extends `search` to allow:
- searching by a dictionary of metadata
- searching by applying a predicate (i.e. True/False valued) function to entries
- searching for entries that *do not* have a particular metadata key

We use the following type aliases in the class diagram:
- SearchTerms: "Dictionary of key-value pairs to match"
- Metadata: "Dictionary"
- QueryResults: "List of dictionaries"
- Key: "Type of keys used in metadata dictionary; typically just strings."
   

``` mermaid
---
  config:
    class:
      hideEmptyMembersBox: true
---
classDiagram
   namespace Types{
      class SearchTerms
      class Metadata
      class QueryResults
      class Key
      
   }
   
   class MetaStore{
      <<Abstract>>
      search(search_terms: SearchTerms) QueryResults*
      insert(metadata: Metadata)*
      delete(metadata: Metadata, delete_one: bool)*
      update(where: SearchTerms, to_update: Metadata, to_delete: Iterable[Key])*
      select(key: Key) list[Any]
   }
   
   class TinyDBMetaStore{
      _db: tinydb.TinyDB
      __init__(database: tinydb.TinyDB)
   }
   
   MetaStore<|..TinyDBMetaStore
```

Notes:

- `TinyDBMetaStore` does a lot of work processing `SearchTerm` inputs,
  and part of this work is done in the `_search_helpers.py` module. This
  should probably be reconsidered; ideally we would have a standard
  format for search terms (like our current dictionary with special
  meanings for list and dict) and then the translation for `TinyDB` (or
  whatever database we use) should be done on the data layer.
- We aren't showing a lot of private methods from `TinyDBMetaStore`
- Key point: the `__init__` method is not specified in `MetaStore`,
  which gives us flexibility in how concrete implementations of
  `MetaStore` are created. In `_classic_metastore.py`, we have a
  function `open_metastore` that creates a `TinyDBMetaStore` object.
