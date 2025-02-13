While running operations in OpenGHG this will write information, warnings and errors to a local openghg.log file. This should include details of the submodule and specific file where these details were generated.

## Logger

This makes use of the Python `logging` module. Globally, the logger is set up to output to screen at the warning level and to the openghg.log file at the debug (maximum detail) level. Details of levels can be found within the [logging module documentation](https://docs.python.org/3/library/logging.html#levels). This may be set to different levels within the individual files. This writes each message with the format:

    "%(asctime)s:%(levelname)s:%(name)s:%(message)s"

At the moment, if writing to the log the sub-module and/or internal file should have its own `logger` object created to write to the log with a descriptive `name`. For example:

 - `openghg/__init__.py` creates a logger with the module-level `__name__` (in this case "openghg") - `logger = logging.getLogger(__name__)`
 - `openghg/standardise/_standardise.py` creates a logger with the name "openghg.standardise" - `logger = logging.getLogger("openghg.standardise")`

Note that a logger is not expected to be created within a file if no details would be added to the log.

### Error messages

When raising an error or an exception, we should aim for the details of this to be added to the log so details of this are stored and can be accessed afterwards. The recommended approach for this is to add details of the error message to the log before raising the error e.g.

```
        msg = f"Same key(s) supplied from different sources:\n{mismatch_str}"
        logger.error(msg)
        raise ValueError(msg)
```

### Print to screen

Because the logger is set up to print output to screen for a certain level of logging (and above) print statements should be avoided and instead should be directed through the `logger`.

```
logger.warning(f"Unable to add {data_type} data based on keywords supplied.")
```

By default, only `logger` messages set to "WARNING" or above will be printed but each `logger` can be updated to a different level:

```
logger.setLevel(logging.INFO)
```

### Known issue - running the tests

At the moment, when running the tests this also writes to the local `openghg.log` file. Updating to stop this may require some updates to the above setup.
