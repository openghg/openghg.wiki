# Programming concepts

A catalogue of slightly esoteric programming constructs. 

## Lambda functions

"Lambda" functions or "anonymous" functions are functions that are not assigned a name.
Since Python supports "first class functions" (i.e. functions can be passed as variables), "lambda"
functions can be used to supply simple functions as arguments to other functions.

A common use case is sorting by a custom criteria.
By default, Python will sort an array of strings alphabetically:
```
>>> arr = ["ant", "catch", "band"]
>>> sorted(arr)
["ant", "band", "catch"]
```
We can sort by the length of words by passing the `key` argument to `sorted`:
```
>>> sorted(arr, key=lambda x: len(x))
["catch", "band", "arr"]
```
This is exactly the same as defining a key explicitly:
```
>>> def key_func(x: str) -> int:
>>>     return len(x)
>>> sorted(arr, key=key_func)
["catch", "band", "arr"]
```
Using a lambda function means we don't need to define the throwaway function `key_func`.

Another common case is sorting a dictionary by keys or values.
```
>>> my_dict = {"x": 3, "a": 10, "m": 1}
>>> key_sorted_dict = dict(sorted(my_dict.items(), key=lambda x: x[0]))
>>> key_sorted dict
{'a': 10, 'm': 1, 'x': 3}
>>> value_sorted_dict = dict(sorted(my_dict.items(), key=lambda x: x[1]))
>>> value_sorted_dict
{'m': 1, 'x': 3, 'a': 10}
```
In `sorted(my_dict.items(), key=lambda x: x[0])`, the things being sorted are tuples of
keys and values, so the lambda function will receive these tuples. To sort by keys, we
return the first part of this tuple (the "key" in the key-value pair).
To sort by values, we return the second part of this tuple.

In this example, sorting by keys is the same as
```
>>> dict(sorted(my_dict.items()))
```
since the tuples can be sorted lexicographically (i.e. by key, then by value). However,
if the values are not something that can be sorted, then this will fail, and we must
use the keys to sort.
