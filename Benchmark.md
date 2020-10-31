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