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


## Decorators

(This section is mostly based off of section 5.18 of /Python Distilled/ by David Beazley, as well as
some examples from our code base.)

A decorator is a function that creates a wrapper around another function.
They are typically used to alter or enhance the behaviour of that function.

In terms of implementation, decorators are functions that return functions, combined with
a special Python syntax for applying them:
```
@decorate
def func(x):
    ...
```
This is the same as
```
def func(x):
    ...

func = decorate(func)
```
which makes it clear that `decorate` must be a function that returns a function.

Here is a simple concrete example:
```
>>> def trace(func):
>>>     def call(*args, **kwargs):
>>>         """Wrapper function that prints name."""
>>>         print("Calling", func.__name__)
>>>         return func(*args, **kwargs)
>>>     return call

>>> @trace
>>> def square(x):
>>>     """Square the value of x"""
>>>     return x * x

>>> square(10)
Calling square
100
```

There is a slight problem here: the docstring of `square` has been replaced by the docstring
of `call`:
```
>>> square.__doc__
Wrapper function that prints name.
```

To fix this, we use the `wraps` decorator from `functools`:
```
>>> from functools import wraps

>>> def trace(func):
>>>     @wraps(func)
>>>     def call(*args, **kwargs):
>>>         """Wrapper function that prints name."""
>>>         print("Calling", func.__name__)
>>>         return func(*args, **kwargs)
>>>     return call

>>> @trace
>>> def square(x):
>>>     """Square the value of x"""
>>>     return x * x

>>> square.__doc__
Square the value of x
```

Notice that the `wraps` decorator takes an argument.
This means that `wraps(func)` is a function that maps functions to functions.

Here is an example of such a decorator, which adds a suffix to all the data variables
in a dataset. The suffix is passed to the decorator as a variable.
```
>>> import xarray as xr

>>> def add_suffix(suffix: str):
>>>     """Decorator to add suffix to variable names of dataset returned by decorated function.
>>> 
>>>     For example:
>>> 
>>>     @add_suffix("abc")
>>>     def some_func():
>>>        ...
>>> 
>>>     will add "_abc" to the end of all the data variables in the dataset returned by
>>>     `some_func`. (So this only works is the output of `some_func` is an xr.Dataset or xr.DataArray.)
>>>     """
>>> 
>>>     def decorate(func):
>>>         @wraps(func)
>>>         def call(*args, **kwargs):
>>>             result = func(*args, **kwargs)
>>>             rename_dict = {dv: str(dv) + "_" + suffix for dv in result.data_vars}
>>>             return result.rename(rename_dict)
>>> 
>>>         return call
>>> 
>>>     return decorate

>>> @add_suffix("mean")
>>> def calc_time_mean(ds: xr.Dataset) -> xr.Dataset:
>>>     return ds.mean("time")

>>> ds = xr.Dataset({"x": (["time"], [1, 2, 3])}, coords={"time": (["time"], ["2020-01-01", "2020-02-01", "2020-03-01"])})
>>> ds
<xarray.Dataset> Size: 144B
Dimensions:  (time: 3)
Coordinates:
  * time     (time) <U10 120B '2020-01-01' '2020-02-01' '2020-03-01'
Data variables:
    x        (time) int64 24B 1 2 3


>>> calc_time_mean(ds)
<xarray.Dataset> Size: 8B
Dimensions:  ()
Data variables:
    x_mean   float64 8B 2.0

```
