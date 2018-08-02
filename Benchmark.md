# Benchmark

Disclaimer : this is a snapshot at a given time (2017-09-18). Results may differ depending data or machine used, as well projects updates can increase (or decrease) performances. Each project can provide the rare feature you are seeking. This is not a value judgment. Do your own benchmarks !

## Encoding

Encoding is as efficient, and sometime better, than other project not using C code.
In particular, standard deviation is lower.

```
2> jason_bench:encode(150000).
*** Encode (150000)
                Range (mics)    Median (mics)   Average (mics)  Data
                                                                [{<<"abc">>,
                                                                  <<"def">>}]
      jason          1 - 306             1                1   
      jiffy                                                     N/A
      jsone          1 - 2404            1                2   
      jsonx          0 - 2086            1                1   
        jsx          3 - 2369            3                3   

                                                                {[{<<"abc">>,
                                                                   <<"def">>}]}
      jason          1 - 526             1                1   
      jiffy          1 - 692             1                1   
      jsone          1 - 704             1                1   
      jsonx          0 - 2016            0                1   
        jsx                                                     N/A

                                                                [{abc,
                                                                  <<"def">>}]
      jason          1 - 456             1                1   
      jiffy                                                     N/A
      jsone          1 - 685             1                2   
      jsonx          0 - 2072            1                1   
        jsx          3 - 652             3                3   

                                                                [1,2,3,4,5]
      jason          1 - 521             1                1   
      jiffy          2 - 695             2                2   
      jsone          1 - 1548            1                2   
      jsonx          1 - 3702            1                1   
        jsx          3 - 2601            4                4   

                                                                ["a","b","c",
                                                                 "d"]
      jason          1 - 351             1                1   
      jiffy          3 - 680             3                3   
      jsone          2 - 553             2                2   
      jsonx          1 - 1375            1                1   
        jsx          6 - 362             7                7   

                                                                [1,1.2345,
                                                                 <<"a">>]
      jason          3 - 626             3                3   
      jiffy          2 - 773             2                2   
      jsone          2 - 2023            2                2   
      jsonx          1 - 2539            1                1   
        jsx         10 - 630            11               11   

                                                                #{<<"abc">> =>
                                                                      <<"def">>}
      jason          1 - 518             1                1   
      jiffy          1 - 789             1                1   
      jsone          1 - 2183            1                2   
      jsonx          0 - 566             1                1   
        jsx          3 - 586             3                4   

                                                                [1,2.3,true,
                                                                 false,null,
                                                                 atom,
                                                                 <<"string">>,
                                                                 []]
      jason          4 - 383             5                5   
      jiffy          3 - 607             3                3   
      jsone          4 - 398             4                4   
      jsonx          1 - 689             2                2   
        jsx         13 - 1471           14               15 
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