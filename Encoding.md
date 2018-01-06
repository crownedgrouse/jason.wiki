# Encoding

## Exported functions

* `jason:encode/1`
  ```erlang
   jason:encode(Term) -> string() | no_return()
  ```
* `jason:encode/2`
  ```erlang
   jason:encode(Term, Options) -> string() | no_return() | {ok, string()} | {error, Reason}
  ```
* `jason:encode_file/2`
  ```erlang
   jason:encode_file(Term, TargetFile) -> ok | {error, Reason}
  ```
* `jason:encode_file/3`
  ```erlang
   jason:encode_file(Term, TargetFile, Options) -> ok | {error, Reason}
  ```

## Options
Arity 2 functions accept a property list of `{key, Value}` tuples.

**Key**         | **Value Type**             | **Value**                                  | **Comment**
----------------|----------------------------|--------------------------------------------|---------------------------------
`mode`          | `atom()`                   | `struct`, `proplist`, `map`, `record`      | `struct` default.
`indent`        | `atom()`                   | `true`, `false`                            | `false` (compact) default. 
`records`       | `{atom(), [atom(), ...]}`  | `[{RecName, RecFields}, ...]`              | List of Record definitions               
`records`       | `atom()` or `[atom(), ...]`| Module name(s) where record(s) declared    | Extract record info from module(s) (slower)

## Data input

## Return value