# Welcome to the jason wiki!

## Decoding
Functions to use for decoding : 

* `jason:decode/1` 
* `jason:decode/2`
* `jason:decode_file/1`
* `jason:decode_file/2`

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


### Keys
Keys, if no `mode` is set, or if `{mode, struct}` is used are utf8 binaries.
For all other modes, keys will be converted to atoms.

### Values
Values, if no `mode` is set, or if `{mode, struct}` is used are utf8 binaries.
For all other modes, values will be converted to string if printable, otherwise kept in utf8 binary.

