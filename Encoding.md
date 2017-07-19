# Encoding

## Exported functions

## Options
Arity 2 functions accept a property list of `{key, Value}` tuples.

**key**                        | **value**                             | **Comment**
-------------------------------|---------------------------------------|---------------------------------
`mode`                         | `struct`, `proplist`, `map`, `record` | `struct` default.
`indent`                       | `true`, `false`                       | `false` (compact) default. 
`records`                      | `[{RecName, Fields}, ...]` `RecName :: atom()`  `Fields` :: atomlist()`  | List of Record definitions               
`records`                      | `pid()` or `[pid(), ...]`             | Extract record info from process(es) (slower)


## Return value