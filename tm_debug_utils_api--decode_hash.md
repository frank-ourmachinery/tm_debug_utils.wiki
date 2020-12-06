Reverses the specified hash into the string that generated it.
The resulting string is allocated with the specified temporary allocator, or null if the hash was not found.
Whereas [try_decode_hash](https://github.com/frank-ourmachinery/tm_debug_utils/wiki/tm_debug_utils_api--try_decode_hash)
always returns a valid string, this function can be used to check if a string matching the hash was found.

## Syntax
```c
const char* decode_hash(uint64_t hash, struct tm_temp_allocator_i *ta);
```

`hash`

The hash to try and reverse, this can come from `TM_STATIC_HASH`, any literal string, or any string manually added with 
[add_hash](https://github.com/frank-ourmachinery/tm_debug_utils/wiki/tm_debug_utils_api--add_hash).

`ta`

A pointer to the temporary allocator to use for allocating the result string.

## Return value
If the hash was found in any of the databases then a string allocator by the specified temporary allocator is returned.
Otherwise `null` is returned.  