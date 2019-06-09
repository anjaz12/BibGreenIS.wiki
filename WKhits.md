## Analyze WKhits network

* Read network WK_combinedVertices_hits.net
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 1. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\Calculated networks\WK_combinedVertices_hits.net [2-Mode] (5957)
==============================================================================
Number of vertices (n): 5957
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          39554              0
Number of lines with value#1            254              0
----------------------------------------------------------
Total number of lines                 39808              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              12764              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=4026
```
* Network -> Create New Network -> Transform -> Line Values -> Set all line values to 1
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 20. All line values of N19 set to 1 (5957)
==============================================================================
Number of vertices (n): 5957
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 39808              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              12764              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=4026
```
* Network -> Create New Network -> Transform -> Remove ->Multiple Lines -> Single line
```
==============================================================================
Info on 2-Mode Network 21. Simplification (Single Line) of N20 (5957)
==============================================================================
Number of vertices (n): 5957
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 27044              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=4026
```
* Network -> 2-Mode Network -> Partition into 2 Modes
* Partition -> Info
```
==============================================================================
44. 2-Mode partition of N21 (5957)
==============================================================================
Dimension: 5957
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      1931   32.4156      1931   32.4156 DAVIDSON_E(2011):421
         2      4026   67.5844      5957  100.0000 #green_it
 ----------------------------------------------------------------
```
* Network -> Save [WK_combinedVertice_hits_Simplified.net]
* In WK_combinedVertice_hits_Simplified network now we have:
```
	N nodes N arcs 
Net	5957	27044
# W	1931 
# K	4026
```
## Indegree  (frequencies of keywords = number of works with a keyword)
* Network -> Create Cector -> Centrality -> Degree -> Input
* Vector -> Info [+100]
```
==============================================================================
2. Input Degree of N21 (5957)
==============================================================================
Dimension: 5957
The lowest value:                         0.0000
The highest value:                      651.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      1984                    651.0000   energy
         2      2600                    486.0000   green_computing
         3      2198                    420.0000   green
         4      1941                    378.0000   management
         5      1950                    371.0000   environmental
         6      1932                    351.0000   #green_it
         7      1986                    313.0000   datum
         8      2310                    298.0000   cloud
         9      2307                    297.0000   compute
        10      2029                    291.0000   model
        11      2007                    267.0000   power
        12      1960                    266.0000   information
        13      1955                    248.0000   sustainability
        14      2045                    245.0000   base
        15      2064                    241.0000   efficiency
        16      2039                    217.0000   performance
        17      1992                    209.0000   consumption
        18      1974                    208.0000   information_system
        19      2074                    195.0000   technology
        20      2080                    184.0000   sustainable
        21      1991                    182.0000   network
        22      2390                    182.0000   environment
        23      2490                    177.0000   efficient
        24      2559                    163.0000   center
        25      2208                    162.0000   use
        26      2048                    161.0000   resource
        27      2201                    153.0000   software
        28      2291                    149.0000   aware
        29      2543                    147.0000   algorithm
        30      2077                    143.0000   development
        31      2058                    142.0000   design
        32      2162                    137.0000   analysis
        33      2090                    137.0000   service
        34      1982                    132.0000   computing
        35      2205                    127.0000   application
        36      1933                    118.0000   #green_ict
        37      2363                    105.0000   approach
        38      2160                    103.0000   study
        39      2242                    102.0000   virtual
        40      1966                     96.0000   framework
        41      2086                     92.0000   impact
        42      1999                     90.0000   machine
        43      1934                     88.0000   #green_information_system
        44      2069                     86.0000   optimization
        45      3116                     84.0000   scheduling
        46      2194                     84.0000   process
        47      2261                     82.0000   server
        48      2037                     81.0000   strategy
        49      2295                     78.0000   communication
        50      2222                     78.0000   dynamic
        51      2095                     78.0000   architecture
        52      2005                     77.0000   smart
        53      2923                     76.0000   virtualization
        54      2125                     76.0000   case
        55      1993                     75.0000   decision
        56      2683                     74.0000   research
        57      2197                     73.0000   green_software
        58      1994                     72.0000   support
        59      2126                     72.0000   environmental_information_system
        60      1948                     71.0000   practice
        61      1969                     70.0000   perspective
        62      1945                     68.0000   innovation
        63      3239                     68.0000   distribute
        64      2087                     68.0000   web
        65      2119                     66.0000   business
        66      2277                     65.0000   ict
        67      2028                     64.0000   time
        68      2011                     64.0000   internet
        69      1947                     64.0000   theory
        70      2641                     64.0000   allocation
        71      2210                     64.0000   implementation
        72      2057                     63.0000   engineering
        73      2034                     62.0000   information_technology
        74      2657                     62.0000   evaluation
        75      2204                     62.0000   mobile
        76      2091                     62.0000   assessment
        77      1944                     60.0000   adoption
        78      2112                     59.0000   behavior
        79      2504                     57.0000   save
        80      2003                     56.0000   sensor
        81      2876                     54.0000   carbon
        82      2510                     54.0000   integrate
        83      2145                     54.0000   monitoring
        84      1957                     52.0000   social
        85      2356                     52.0000   infrastructure
        86      1975                     51.0000   challenge
        87      3910                     51.0000   cluster
        88      2321                     50.0000   simulation
        89      2134                     50.0000   policy
        90      2054                     50.0000   control
        91      1976                     49.0000   gi
        92      2298                     49.0000   method
        93      2939                     48.0000   multi
        94      2511                     47.0000   waste
        95      2122                     47.0000   grid
        96      2695                     45.0000   issue
        97      2405                     44.0000   scale
        98      2976                     42.0000   emission
        99      2396                     42.0000   industry
       100      2215                     42.0000   eco
--------------------------------------------------------
```
* Vector -> Save [WK_combinedVertices_hits_indegree.vec]  

## Outdegree (number of different keywords in a paper)
* Network -> Create Cector -> Centrality -> Degree -> Output
* Vector -> Info [+100]
```
==============================================================================
3. Output Degree of N21 (5957)
==============================================================================
Dimension: 5957
The lowest value:                         0.0000
The highest value:                       56.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      1074                     56.0000   XU_J(2018)12:501
         2      1062                     56.0000   GILL_S(2019)51:3241038
         3         9                     54.0000   MOSAVI_A(2019)12:en12071301
         4      1499                     49.0000   KATAGIRI_T(2011)4:2124
         5      1075                     45.0000   VERMA_G(2018)12:150
         6       119                     43.0000   STARKL_M(2018)71:132
         7      1821                     42.0000   KHAN_M(2014)38:237
         8         8                     42.0000   DINEVA_A(2019)12:en12061049
         9       146                     41.0000   LU_J(2013)43:1557
        10       539                     40.0000   THOMSON_M(2000)14:227
        11       267                     40.0000   LI_S(2016)54:2136
        12        97                     39.0000   GIL_D(2018)10:su10103471
        13        81                     38.0000   KETTER_W(2018)9:3230712
        14      1828                     36.0000   MILOVANT_N(2016)127:282
        15      1237                     36.0000   MOLETSAN_R(2018):
        16       567                     36.0000   ELLIOTT_P(2004)112:998
        17      1070                     36.0000   ZHANG_N(2015)96:62
        18        50                     35.0000   DALVI-ES_M(2017)34:583
        19        23                     35.0000   LOESER_F(2017)27:503
        20      1324                     35.0000   HU_P(2016)33:1149
        21       726                     34.0000   SAVITA_K(2016)9:35
        22        55                     33.0000   OYOSHI_K(2019)14:103
        23       205                     33.0000   KURKALOV_L(2017)96:83
        24       404                     33.0000   CZECHOWS_P(2013)39:123
        25       188                     33.0000   YANG_Z(2017)9:su9081369
        26       246                     32.0000   LIN_S(2017)36:294
        27       233                     32.0000   DELUIS_M(2015)51:792
        28       196                     32.0000   MARETT_K(2013)37:1301
        29      1394                     32.0000   AHAMED_A(2014):129
        30       318                     32.0000   AEBISCHE_B(2015)310:71
        31        32                     32.0000   ANTHONY_B(2019)26:1033
        32       957                     31.0000   DEZDAR_S(2017)13:292
        33      1908                     31.0000   TOWNSEND_J(2014):68
        34       470                     31.0000   XIONG_Y(2007)209:97
        35       230                     31.0000   MASA'DEH_R(2017)8:395
        36      1819                     31.0000   JOUNG_J(2015)17:315
        37      1660                     31.0000   CHAN_R(2017)26:489
        38       793                     31.0000   BAI_C(2017)164:1105
        39       185                     31.0000   GUO_J(2017)10:s12517-017-3228-1
        40      1412                     31.0000   MAGOULES_F(2014):304
        41       344                     31.0000   SOUZA_D(2015)21:32
        42        82                     31.0000   TIEFENBE_V(2018)64:1458
        43       151                     31.0000   COLAK_E(2015)24:1446
        44      1069                     31.0000   BAEK_H(2015)7:1308
        45       254                     30.0000   SCHLACHT_T(2017)507:360
        46      1648                     30.0000   LEUNG_N(2019)11:88
        47       755                     30.0000   MANN_Z(2015)48:2797211
        48        11                     30.0000   AKMAN_I(2015)49:477
        49       719                     30.0000   ROMER_B(2015)25:47
        50       350                     30.0000   RODRIGUE_E(2015)8:148
        51      1175                     30.0000   PRAMANIK_P(2019)20:259
        52       568                     30.0000   JARUP_L(2004)112:995
        53      1088                     30.0000   HSU_C(2017)23:261
        54       504                     29.0000   SALZMANN_U(2008)17:432
        55      1000                     29.0000   KALLAM_S(2018)7:258
        56       999                     29.0000   PRZYCHOD_W(2018)201:570
        57       960                     29.0000   ENOKIDO_T(2017)13:145
        58       474                     29.0000   YANG_F(2009)26:1025
        59       234                     29.0000   YANG_Z(2017)23:486
        60       229                     29.0000   PIEL_J(2017)34:994
        61      1827                     29.0000   YANG_W(2016)18:28052
        62       111                     29.0000   CAI_S(2013)146:491
        63       884                     29.0000   HORNER_N(2016)11:103001
        64       852                     29.0000   CHUANG_S(2018)150:991
        65       845                     29.0000   KOO_C(2015)35:64
        66       197                     29.0000   KHAN_S(2017)24:16829
        67      1537                     29.0000   SALAHUDD_M(2016)76:185
        68       179                     29.0000   CORBETT_J(2018)147:261
        69        14                     28.0000   BUTLER_T(2011)20:6
        70      1879                     28.0000   CECERE_G(2019)28:45
        71      1847                     28.0000   HOLMNER_A(2012)5:1
        72       844                     28.0000   KOO_C(2014)88:140
        73       204                     28.0000   NANATH_K(2017)34:3
        74       770                     28.0000   MITTAL_S(2015)47:2636342
        75      1536                     28.0000   SALAHUDD_M(2015)32:862
        76       764                     28.0000   ORO_E(2015)42:429
        77       376                     28.0000   PONDEVIL_S(2013)24:317
        78       716                     28.0000   TAN_B(2015)66:818
        79       178                     28.0000   MACHIN_A(2018)34:0102-311X00006617
        80       331                     28.0000   SUGATHAN_S(2015)353:491
        81       325                     28.0000   KOTSEV_A(2015)8:353
        82        77                     28.0000   DALEN_A(2017)59:361
        83        35                     28.0000   BOSE_R(2011)20:38
        84       533                     28.0000   VASEASHT_A(2007)8:47
        85       265                     28.0000   FERREIRA_A(2016)98:709
        86      1037                     28.0000   AHAMED_A(2014):46
        87       124                     27.0000   YANG_Z(2018)20:627
        88        26                     27.0000   MOLLA_A(2013)15:705
        89        53                     27.0000   GROSSE_M(2019)11:su11030857
        90       843                     27.0000   MAHANI_A(2015)88:75
        91       408                     27.0000   BARETH_G(2009)2:134
        92        24                     27.0000   MISHRA_D(2014)36:29
        93       379                     27.0000   EUN_J(2009)14:364
        94      1405                     27.0000   FANG_J(2014):591
        95        72                     27.0000   CORBETT_J(2013)15:747
        96         2                     27.0000   JENKIN_T(2011)21:17
        97       135                     27.0000   TIEFENBE_V(2013):4768
        98      1078                     27.0000   YADAV_R(2018)6:55923
        99        16                     27.0000   DALVI-ES_M(2017)117:582
       100      1068                     27.0000   YUAN_H(2018)15:1138
--------------------------------------------------------
```
* Vector -> Save [WK_combinedVertices_hits_outdegree.vec]

# KK network   (the below procedure is the same as multiplying t(WK)*WK network and transforming bidirected arcs to edges)
* Network -> Read [WK_combinedVertices_hits_Simplified.net]
* Network -> 2-mode Network -> 2-Mode to 1-Mode -> Include Loops (first we have to select that we would like to have also loops)
* Network -> 2-mode Network -> 2-Mode to 1-Mode -> Columns
* Network -> Info -> General
```
==============================================================================
22. Network from COLS in affiliation network N21 (4026)
==============================================================================
Number of vertices (n): 4026
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0         100895
Number of lines with value#1              0          28886
----------------------------------------------------------
Total number of lines                     0         129781
----------------------------------------------------------
Number of loops                           0           4026
Number of multiple lines                  0              0
----------------------------------------------------------
```
* Network -> Create Vector -> Get Loops  (this counts the number of occurrences of a keyword in papers)
* Vector -> Info [+50]    (of course, we get the same results as above for indegree ok WK)
```
==============================================================================
4. Loops from N22 (4026)
==============================================================================
Dimension: 4026
The lowest value:                         1.0000
The highest value:                      651.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        53                    651.0000   energy
         2       669                    486.0000   green_computing
         3       267                    420.0000   green
         4        10                    378.0000   management
         5        19                    371.0000   environmental
         6         1                    351.0000   #green_it
         7        55                    313.0000   datum
         8       379                    298.0000   cloud
         9       376                    297.0000   compute
        10        98                    291.0000   model
        11        76                    267.0000   power
        12        29                    266.0000   information
        13        24                    248.0000   sustainability
        14       114                    245.0000   base
        15       133                    241.0000   efficiency
        16       108                    217.0000   performance
        17        61                    209.0000   consumption
        18        43                    208.0000   information_system
        19       143                    195.0000   technology
        20       149                    184.0000   sustainable
        21        60                    182.0000   network
        22       459                    182.0000   environment
        23       559                    177.0000   efficient
        24       628                    163.0000   center
        25       277                    162.0000   use
        26       117                    161.0000   resource
        27       270                    153.0000   software
        28       360                    149.0000   aware
        29       612                    147.0000   algorithm
        30       146                    143.0000   development
        31       127                    142.0000   design
        32       231                    137.0000   analysis
        33       159                    137.0000   service
        34        51                    132.0000   computing
        35       274                    127.0000   application
        36         2                    118.0000   #green_ict
        37       432                    105.0000   approach
        38       229                    103.0000   study
        39       311                    102.0000   virtual
        40        35                     96.0000   framework
        41       155                     92.0000   impact
        42        68                     90.0000   machine
        43         3                     88.0000   #green_information_system
        44       138                     86.0000   optimization
        45      1185                     84.0000   scheduling
        46       263                     84.0000   process
        47       330                     82.0000   server
        48       106                     81.0000   strategy
        49       364                     78.0000   communication
        50       164                     78.0000   architecture
--------------------------------------------------------
```
* Network -> Create New Network -> Transform -> Remove Loops
* Network -> Save [KKc.net] (clean network of Keywords without loops)

## Analyze the KKc network
* Network -> Info -> Line Values [#20]

# HAS TO BE CORRECTED FROM THERE ON
# KKnorm 
* File -> Network -> Read [WK_combinedVertice_hits_Simplified.net]
* Macro -> Play -> [select the macro in the folder] norm2.mcr (1931  (= size of rows (works))  (Note: The macro is not originally in the Pajek files, Vlado prepared it. It is for normalization...)
* Normalized network Transpose 2-mode
