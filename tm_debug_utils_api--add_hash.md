This utility function gives the same result as calling `tm_murmur_hash_string_inline`, it however also adds the hash generated to a runtime symbol database that can later be queried by either [decode_hash](https://github.com/frank-ourmachinery/tm_debug_utils/wiki/tm_debug_utils_api--decode_hash) or [try_decode_hash](https://github.com/frank-ourmachinery/tm_debug_utils/wiki/tm_debug_utils_api--try_decode_hash). Normally these function cannot decode hashes generated on runtime, this function allows these hashes to be decoded. This is particularity useful for strings from either the file system or the end user directly as those often have to be logged back to the user. Note that these hashes only live for the lifetime of the dll. If the dll is hot reloaded or the application is shutdown then these hashes get deleted.

## Syntax
```c
uint64_t add_hash(const char *string);
```

`string`

The string to convert into a hash using `tm_murmur_hash_string_inline`.

## Return value
The result of `tm_murmur_hash_string_inline` with the specified string as its parameter is returned.