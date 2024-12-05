Issues:
- `_base_search` allows any parameter to be a dictionary or list, but the signatures for the `search_` functions don't reflect this.
- any time we do formatting (in search), the formatting function needs to be overloaded to accept a dict or list, or there needs to be code to check these cases somewhere in the search functions.