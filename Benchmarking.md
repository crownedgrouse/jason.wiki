# Benchmarking

Disclaimer : this is a snapshot at a given time (2017-09-18). Results may differ depending data or machine used, as well projects updates can increase (or decrease) performances. Each project can provide the rare feature you are seeking. This is not a value judgment. Do your own benchmarks !

## Encoding

Encoding is as efficient, and sometime better, than other project not using C code.
In particular, standard deviation is lower.

```
6> jason_bench:encode(150000).
*** Encode (150000)
                Range (mics)    Median (mics)   Average (mics)  Data
                                                                [{<<"abc">>,
                                                                  <<"def">>}]
      jason          1 - 9167            2                2   
      jiffy                                                     N/A
      jsone          1 - 902             2                2   
      jsonx          0 - 1395            1                1   
        jsx          3 - 905             6                6   

                                                                {[{<<"abc">>,
                                                                   <<"def">>}]}
      jason          1 - 2774            1                2   
      jiffy          1 - 1240            1                2   
      jsone          1 - 12607           2                2   
      jsonx          0 - 1843            1                1   
        jsx                                                     N/A

                                                                [{abc,
                                                                  <<"def">>}]
      jason          1 - 2629            1                1   
      jiffy                                                     N/A
      jsone          1 - 3426            2                2   
      jsonx          0 - 12695           1                1   
        jsx          3 - 6975            5                5   

                                                                [1,2,3,4,5]
      jason          1 - 866             2                2   
      jiffy          2 - 792             2                3   
      jsone          1 - 1156            3                3   
      jsonx          1 - 2273            1                2   
        jsx          3 - 11257           6                6   

                                                                ["a","b","c",
                                                                 "d"]
      jason          1 - 625             1                2   
      jiffy          3 - 813             3                5   
      jsone          2 - 2565            4                4   
      jsonx          1 - 1920            2                2   
        jsx          6 - 2008           10               10   

                                                                [1,1.2345,
                                                                 <<"a">>]
      jason          2 - 2915            3                4   
      jiffy          2 - 843             2                3   
      jsone          2 - 12975           3                3   
      jsonx          1 - 126             1                2   
        jsx          9 - 10236          14               16   

                                                                #{<<"abc">> =>
                                                                      <<"def">>}
      jason          1 - 2625            1                2   
      jiffy          1 - 852             2                3   
      jsone          1 - 1376            2                2   
      jsonx          0 - 4825            2                2   
        jsx          3 - 8177            6                6   

                                                                [1,2.3,true,
                                                                 false,null,
                                                                 atom,
                                                                 <<"string">>,
                                                                 []]
      jason          4 - 617             7                7   
      jiffy          3 - 713             3                4   
      jsone          4 - 11233           7                7   
      jsonx          1 - 1038            3                3   
        jsx         13 - 9799           25               23   


```

## Decoding

Decoding is slower in magnitude 2 compared to projects not using C code, due to choice of using a two step approach, lexical analyzer (Leex) then LALR-1 parser (Yecc). However this permit powerful bottom up creation of record module helpers for deeply nested JSON structures.

```
1> jason_bench:decode(150000).
*** Decode (150000)
                Range (mics)    Median (mics)   Average (mics)  Data
                                                                <<"{\"abc\": \"def\"}">>
      jason          2 - 1768            3                4   
      jiffy          0 - 1245            1                1   
      jsone          1 - 558             1                1   
      jsonx          0 - 687             0                0   
        jsx          2 - 933             2                3   

                                                                <<"[1, 2, 3, 4]">>
      jason          2 - 914             2                3   
      jiffy          1 - 1219            1                1   
      jsone          1 - 771             1                1   
      jsonx          0 - 3322            1                1   
        jsx          3 - 863             3                3   

                                                                <<"[1, 2.345, \"abc\"]">>
      jason          3 - 845             3                4   
      jiffy          1 - 1426            1                2   
      jsone          1 - 445             2                2   
      jsonx          1 - 120             1                1   
        jsx          3 - 1370            4                4   

                                                                <<"{\"abc\" : { \"def\" : [1, 2.345, \"abc\"]} }">>
      jason          6 - 844             7                9   
      jiffy          2 - 2016            2                3   
      jsone          3 - 1149            3                4   
      jsonx          1 - 1305            1                2   
        jsx          6 - 808             6                7   

                                                                File "ex1.json"
      jason         43 - 4205           54               59   
      jiffy          7 - 7852           13               12   
      jsone         26 - 586            39               36   
      jsonx          5 - 2451            5                6   
        jsx         35 - 925            39               43   

                                                                File "ex2.json"
      jason         25 - 2650           34               37   
      jiffy          4 - 750             7                7   
      jsone         15 - 953            15               18   
      jsonx          3 - 498             4                4   
        jsx         21 - 2686           25               27   

                                                                File "ex3.json"
      jason         50 - 1791           67               72   
      jiffy         10 - 1651           15               14   
      jsone         33 - 1106           39               42   
      jsonx          6 - 687             6                7   
        jsx         44 - 1006           54               57   

                                                                File "ex4.json"
      jason        287 - 8457          388              408   
      jiffy         36 - 551            49               50   
      jsone        166 - 2796          196              207   
      jsonx         28 - 648            40               38   
        jsx        209 - 2913          252              257   

                                                                File "ex5.json"
      jason         82 - 2946          119              123   
      jiffy         16 - 1148           22               23   
      jsone         51 - 1870           59               64   
      jsonx         10 - 1168           11               13   
        jsx         76 - 2722           99              101 
```