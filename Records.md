# Records

## Decoding

### Shell facility

```
1> {ok, B} = jason:decode_file("priv/ref1.json",[{mode, record}, {to, "/tmp/test.hrl"}]).
{ok,{'22207878',{'34707836',"example glossary",
                            {'6257036',"S",
                                       {'131402670',{'49933946',"SGML","SGML",
                                                                "Standard Generalized Markup Language","SGML",
                                                                "ISO 8879:1986",
                                                                {'111785629',"A meta-markup language, used to create markup languages such as DocBook.",
                                                                             ["GML","XML"]},
                                                                "markup"}}}}}}
2> rr("/tmp/test.hrl").
['111785629','131402670','22207878','34707836','49933946',
 '6257036']
3> B.
#'22207878'{
    glossary = 
        #'34707836'{
            title = "example glossary",
            'GlossDiv' = 
                #'6257036'{
                    title = "S",
                    'GlossList' = 
                        #'131402670'{
                            'GlossEntry' = 
                                #'49933946'{
                                    'ID' = "SGML",'SortAs' = "SGML",
                                    'GlossTerm' = "Standard Generalized Markup Language",
                                    'Acronym' = "SGML",'Abbrev' = "ISO 8879:1986",
                                    'GlossDef' = 
                                        #'111785629'{
                                            para = 
                                                "A meta-markup language, used to create markup languages such as DocBook.",
                                            'GlossSeeAlso' = ["GML","XML"]},
                                    'GlossSee' = "markup"}}}}}

```
