# Encoding

## Exported functions

* `jason:encode/1` 
* `jason:encode/2`
* `jason:encode_file/2`
* `jason:encode_file/3`

## Options
Arity 2 functions accept a property list of `{key, Value}` tuples.

**Key**         | **Value Type**             | **Value**                                  | **Comment**
----------------|----------------------------|--------------------------------------------|---------------------------------
`mode`          | `atom()`                   | `struct`, `proplist`, `map`, `record`      | `struct` default.
`indent`        | `atom()`                   | `true`, `false`                            | `false` (compact) default. 
`records`       | `{atom(), [atom(), ...]}`  | `[{RecName, RecFields}, ...]`              | List of Record definitions               
`records`       | `atom()` or `[atom(), ...]`| Module name(s) where record(s) declared    | Extract record info from module(s) (slower)


## Return value