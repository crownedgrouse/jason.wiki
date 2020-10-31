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
*** Decode (150000)
                Range (mics)    Median (mics)   Average (mics)  Data
                                                                <<"{\"abc\": \"def\"}">>
      jason          3 - 4624            7                9   
      jiffy          0 - 2543            1                2   
      jsone          0 - 1462            1                1   
      jsonx          0 - 996             1                1   
        jsx          1 - 2506            4                4   

                                                                <<"[1, 2, 3, 4]">>
      jason          3 - 932            14               14   
      jiffy          0 - 2035            2                3   
      jsone          0 - 1114            1                1   
      jsonx          0 - 202             1                1   
        jsx          1 - 1364            4                4   

                                                                <<"[1, 2.345, \"abc\"]">>
      jason          5 - 1364            8               10   
      jiffy          0 - 2703            3                3   
      jsone          0 - 1367            2                2   
      jsonx          0 - 933             1                1   
        jsx          1 - 895             4                4   

                                                                <<"{\"abc\" : { \"def\" : [1, 2.345, \"abc\"]} }">>
      jason          8 - 1405           11               12   
      jiffy          1 - 1728            4                4   
      jsone          1 - 1808            4                4   
      jsonx          0 - 956             1                1   
        jsx          3 - 1323            7                8   

                                                                File "ex1.json"
      jason         44 - 2542           57               59   
      jiffy          3 - 895             7                7   
      jsone         11 - 1063           14               15   
      jsonx          1 - 356             4                5   
        jsx         21 - 1361           24               26   

                                                                File "ex2.json"
      jason         26 - 1510           38               39   
      jiffy          1 - 1499            4                4   
      jsone          6 - 1357            9               10   
      jsonx          1 - 794             4                4   
        jsx         13 - 1030           16               17   

                                                                File "ex3.json"
      jason         55 - 957            66               72   
      jiffy          5 - 980             8                8   
      jsone         14 - 1614           18               19   
      jsonx          3 - 844            14               13   
        jsx         28 - 1412           39               39   

                                                                File "ex4.json"
      jason        280 - 4243          347              350   
      jiffy         20 - 557            22               24   
      jsone         76 - 1817           88               90   
      jsonx         13 - 364            17               17   
        jsx        141 - 2060          153              157   

                                                                File "ex5.json"
      jason         89 - 2602          109              115   
      jiffy          8 - 1065           12               12   
      jsone         22 - 1370           26               27   
      jsonx          4 - 1305            7                8   
        jsx         44 - 890            52               53 
```