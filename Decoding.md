# Decoding

## Exported functions

* `jason:decode/1` 
* `jason:decode/2`
* `jason:decode_file/1`
* `jason:decode_file/2`

## Options
Arity 2 functions accept a property list of `{key, Value}` tuples.

**key**                        | **value**                             | **Comment**
-------------------------------|---------------------------------------|---------------------------------
`mode`                         | `struct`, `proplist`, `map`, `record` | `struct` default.
``


## Return value

## Data Input

`jason:decode/x` functions can accept binary, string and even atom data to decode. 

Tip : it is worth noting that using atom in Erlang shell is easier than using string or binary for character escaping . For your mental health, use atoms in the shell for short JSON statements !
```erlang
1> jason:decode('["a","b\\""]').              % Atom (but limited to 255 characters !)
{ok,[<<"a">>,<<"b\"">>]}
2> jason:decode(<<"[\"a\",\"b\\\"\"]">>).     % Binary
{ok,[<<"a">>,<<"b\"">>]}
3> jason:decode("[\"a\",\"b\\\"\"]").         % String
{ok,[<<"a">>,<<"b\"">>]}
```
