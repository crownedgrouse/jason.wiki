# Benchmark

Disclaimer : this is a snapshot at a given time (2020-10-30). Results may differ depending data or machine used, as well projects updates can increase (or decrease) performances. Each project can provide the rare feature you are seeking. This is not a value judgment. Do your own benchmarks !

Below benchmark was done with Erlang/OTP 23.1 on a x86_64 GNU/Linux Laptop.

## Encoding

Encoding is as efficient, and sometime better, than other project not using C code.
In particular, standard deviation is lower in most case.

```
2> jason_bench:encode(150000).
*** Encode (150000)
                Range (mics)    Median (mics)   Average (mics)  Data
                                                                [{<<"abc">>,
                                                                  <<"def">>}]
      jason          0 - 407             2                2   
      jiffy                                                     N/A
      jsone          0 - 776             3                3   
      jsonx          0 - 6895            1                2   
        jsx          2 - 918            13               10   

                                                                {[{<<"abc">>,
                                                                   <<"def">>}]}
      jason          0 - 815             2                2   
      jiffy          0 - 2456            2                2   
      jsone          0 - 906             3                3   
      jsonx          0 - 2697            1                1   
        jsx                                                     N/A

                                                                [{abc,
                                                                  <<"def">>}]
      jason          0 - 808             2                2   
      jiffy                                                     N/A
      jsone          0 - 850             3                3   
      jsonx          0 - 6775            1                2   
        jsx          1 - 936            13               12   

                                                                [1,2,3,4,5]
      jason          0 - 773             3                3   
      jiffy          0 - 4015            2                3   
      jsone          0 - 1240            3                3   
      jsonx          0 - 2641            3                3   
        jsx          2 - 1513            4                5   

                                                                ["a","b","c",
                                                                 "d"]
      jason          0 - 786             3                3   
      jiffy          0 - 2298            3                3   
      jsone          1 - 1187            4                4   
      jsonx          0 - 2537            3                3   
        jsx          4 - 1062           14               11   

                                                                [1,1.2345,
                                                                 <<"a">>]
      jason          1 - 815             4                4   
      jiffy          0 - 2487            3                3   
      jsone          1 - 1529            4                4   
      jsonx          0 - 2606            3                3   
        jsx          6 - 365             9               10   

                                                                #{<<"abc">> =>
                                                                      <<"def">>}
      jason          0 - 888             2                2   
      jiffy          0 - 2769            2                3   
      jsone          0 - 1712            3                3   
      jsonx          0 - 50              4                3   
        jsx          2 - 1307           13               12   

                                                                [1,2.3,true,
                                                                 false,null,
                                                                 atom,
                                                                 <<"string">>,
                                                                 []]
      jason          3 - 568            14               14   
      jiffy          1 - 3011            4                4   
      jsone          1 - 845             4                4   
      jsonx          1 - 1565            4                4   
        jsx          9 - 884            12               13 
```

## Decoding

Decoding is slower in magnitude 1.5 (using option `{binary, kv}`) compared to projects not using C code, due to choice of using a two step approach, lexical analyzer (Leex) then LALR-1 parser (Yecc). However this permit powerful bottom up creation of record module helpers for deeply nested JSON structures.

```
1> jason_bench:decode(150000)
*** Decode (150000)
                Range (mics)    Median (mics)   Average (mics)  Data
                                                                <<"{\"abc\": \"def\"}">>
      jason          3 - 887             7                8   
      jiffy          0 - 1507            1                2   
      jsone          0 - 779             1                1   
      jsonx          0 - 1197            1                1   
        jsx          1 - 853             4                4   

                                                                <<"[1, 2, 3, 4]">>
      jason          3 - 809            14               14   
      jiffy          0 - 2187            2                3   
      jsone          0 - 884             1                1   
      jsonx          0 - 147             1                1   
        jsx          1 - 2478            4                4   

                                                                <<"[1, 2.345, \"abc\"]">>
      jason          5 - 1315            8               10   
      jiffy          0 - 2460            3                3   
      jsone          0 - 2419            2                2   
      jsonx          0 - 957             1                1   
        jsx          1 - 928             4                4   

                                                                <<"{\"abc\" : { \"def\" : [1, 2.345, \"abc\"]} }">>
      jason          8 - 1370           11               12   
      jiffy          1 - 1995            4                4   
      jsone          1 - 1333            4                4   
      jsonx          0 - 1327            1                2   
        jsx          3 - 1309            7                8   

                                                                File "ex1.json"
      jason         44 - 2485           57               59   
      jiffy          3 - 937             7                7   
      jsone         11 - 1114           14               15   
      jsonx          1 - 339             4                4   
        jsx         21 - 1405           25               25   

                                                                File "ex2.json"
      jason         27 - 2506           39               39   
      jiffy          1 - 1507            4                5   
      jsone          6 - 1313            9               10   
      jsonx          1 - 795             4                4   
        jsx         13 - 1204           16               17   

                                                                File "ex3.json"
      jason         55 - 958            66               71   
      jiffy          4 - 914             8                8   
      jsone         15 - 1589           18               19   
      jsonx          3 - 892            14               13   
        jsx         28 - 1204           39               39   

                                                                File "ex4.json"
      jason        282 - 3531          347              350   
      jiffy         19 - 387            22               24   
      jsone         77 - 1924           90               91   
      jsonx         14 - 513            17               17   
        jsx        143 - 1990          156              157   

                                                                File "ex5.json"
      jason         89 - 494           110              115   
      jiffy          9 - 1016           12               12   
      jsone         22 - 1343           26               27   
      jsonx          5 - 1376            7                8   
        jsx         44 - 866            52               53
```