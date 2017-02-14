# Records

## Decoding

### Shell facility

Using JSON to Record decoding in Erlang shell is facilitated by the possibility to create a header file with all record definitions discovered in the JSON structure. 

Use option `{to, "/path/to/a/file"}` where the target file MUST be non existing OR empty (upper directory MUST exists).

Loading this header file with shell helper function `rr/1` let you see the usual record structures.

```
1> {ok, A} = jason:decode_file("priv/ref1.json",[{mode, record}, {to, "/tmp/records.hrl"}]).
{ok,{'22207878',{'34707836',"example glossary",
                            {'6257036',"S",
                                       {'131402670',{'49933946',"SGML","SGML",
                                                                "Standard Generalized Markup Language","SGML",
                                                                "ISO 8879:1986",
                                                                {'111785629',"A meta-markup language, used to create markup languages such as DocBook.",
                                                                             ["GML","XML"]},
                                                                "markup"}}}}}}
2> rr("/tmp/records.hrl").
['111785629','131402670','22207878','34707836','49933946',
 '6257036']
3> A.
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
Nested records can then be accessed without argonaut module functions inside the shell by using usual record Erlang syntax.

```
4> (A#'22207878'.glossary)#'34707836'.title .
"example glossary"

5> B = A#'22207878'{glossary = (A#'22207878'.glossary)#'34707836'{title = "another example" }}.                                                                       
#'22207878'{                                                                                                                                                          
    glossary =                                                                                                                                                        
        #'34707836'{                                                                                                                                                  
            title = "another example",                                                                                                                                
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
