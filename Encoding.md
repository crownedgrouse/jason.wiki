# Encoding

## Exported functions

## Options
Arity 2 functions accept a property list of `{key, Value}` tuples.

**key**                        | **value**                             | **Comment**
-------------------------------|---------------------------------------|---------------------------------
`mode`                         | `struct`, `proplist`, `map`, `record` | `struct` default.
`indent`                       | `true`, `false`                       | `false` (compact) default. 
`records`                      | [{RecName, Fields}, ...]              | List of Record definitions
                                 `RecName :: atom()`                    
``                               `Fields` :: atomlist()`                
`records`                      | pid()                                 | Extract record info from process (slower)


## Return value