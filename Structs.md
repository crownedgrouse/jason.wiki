# Structs

## Decoding



```
1> {ok, A} = jason:decode_file("priv/ref1.json",[{mode, struct}]).
{ok,[{<<"glossary">>,
      [{<<"title">>,<<"example glossary">>},
       {<<"GlossDiv">>,
        [{<<"title">>,<<"S">>},
         {<<"GlossList">>,
          [{<<"GlossEntry">>,
            [{<<"ID">>,<<"SGML">>},
             {<<"SortAs">>,<<"SGML">>},
             {<<"GlossTerm">>,<<"Standard Generalized Markup Lang"...>>},
             {<<"Acronym">>,<<"SGML">>},
             {<<"Abbrev">>,<<"ISO 8879:1986">>},
             {<<"GlossDef">>,
              [{<<"para">>,<<"A meta-m"...>>},
               {<<"GlossSee"...>>,[<<...>>|...]}]},
             {<<"GlossSee">>,<<"markup">>}]}]}]}]}]}
```
