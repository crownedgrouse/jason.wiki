# Benchmark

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

Decoding is slower in magnitude 1.5 (using option `{binary, kv}`) compared to projects not using C code, due to choice of using a two step approach, lexical analyzer (Leex) then LALR-1 parser (Yecc). However this permit powerful bottom up creation of record module helpers for deeply nested JSON structures.

```
1> jason_bench:decode(150000).
*** Decode (150000)
                Range (mics)    Median (mics)   Average (mics)  Data
                                                                <<"{\"abc\": \"def\"}">>
      jason          3 - 7514            3                3   
      jiffy          1 - 1237            1                1   
      jsone          1 - 1214            1                1   
      jsonx          0 - 771             0                0   
        jsx          2 - 3152            2                2   

                                                                <<"[1, 2, 3, 4]">>
      jason          2 - 753             2                2   
      jiffy          1 - 1264            1                2   
      jsone          1 - 863             1                1   
      jsonx          0 - 955             1                1   
        jsx          3 - 861             3                3   

                                                                <<"[1, 2.345, \"abc\"]">>
      jason          3 - 795             4                4   
      jiffy          1 - 1212            1                1   
      jsone          1 - 493             1                1   
      jsonx          1 - 54              1                1   
        jsx          3 - 504             3                3   

                                                                <<"{\"abc\" : { \"def\" : [1, 2.345, \"abc\"]} }">>
      jason          6 - 992             6                7   
      jiffy          2 - 1798            2                2   
      jsone          3 - 565             3                3   
      jsonx          1 - 876             1                1   
        jsx          6 - 559             6                6   

                                                                File "ex1.json"
      jason         43 - 1423           45               48   
      jiffy          7 - 430             8                8   
      jsone         26 - 573            27               27   
      jsonx          5 - 848             5                5   
        jsx         34 - 546            35               35   

                                                                File "ex2.json"
      jason         25 - 639            27               29   
      jiffy          4 - 433             5                5   
      jsone         15 - 826            15               15   
      jsonx          3 - 534             3                3   
        jsx         21 - 851            22               22   

                                                                File "ex3.json"
      jason         50 - 668            52               57   
      jiffy         10 - 773            10               10   
      jsone         33 - 563            34               34   
      jsonx          6 - 527             6                6   
        jsx         42 - 597            44               45   

                                                                File "ex4.json"
      jason        295 - 3149          327              337   
      jiffy         36 - 444            37               38   
      jsone        165 - 1240          169              170   
      jsonx         28 - 423            28               28   
        jsx        200 - 1162          208              209   

                                                                File "ex5.json"
      jason         84 - 1411           88               96   
      jiffy         17 - 880            17               18   
      jsone         51 - 644            53               54   
      jsonx         10 - 867            10               10   
        jsx         73 - 985            76               77  
```