By default [decode_hash](https://github.com/frank-ourmachinery/tm_debug_utils/wiki/tm_debug_utils_api--decode_hash) and
[try_decode_hash](https://github.com/frank-ourmachinery/tm_debug_utils/wiki/tm_debug_utils_api--try_decode_hash)
will start a database search upon the first call. Both will search two directories up from the working directory.
This function can be used to effectively override the default search path and add additional databases.
Searching the specified path and its sub directories for The Machinery symbol databases.

## Syntax
```c
void add_symbol_database(const char *path);
```

`path`

The path to either a symbol database file, or a directory to start a recursive search in.
Note that these paths are passed directly to the OS layer, so they have to be valid for the current OS.
