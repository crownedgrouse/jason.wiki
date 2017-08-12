# Encoding

## Exported functions

## Options
Arity 2 functions accept a property list of `{key, Value}` tuples.

**Key**         | **Value Type**           | **Value**                             | **Comment**
----------------|--------------------------|---------------------------------------|---------------------------------
`mode`          | `atom()`                 | `struct`, `proplist`, `map`, `record` | `struct` default.
`indent`        | `atom()`                 | `true`, `false`                       | `false` (compact) default. 
`records`       | `{atom, [atom(), ...]}`  | `[{RecName, RecFields}, ...]`         | List of Record definitions               
`records`       | `pid()` or `[pid(), ...]`| Process PID where records declared    | Extract record info from process(es) (slower)


## Return value