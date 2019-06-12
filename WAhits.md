# Analyze WA_hits.net

##  Multiply t(WA)*WA
* Read Network [WA_hits.net]
* Network -> 2-Mode Networks -> Transpose 2-Mode
* Select transposed network as 1st, and WA_hist as 2nd
* Networks -> Multiply Networks
* Network -> Create Vector -> Get loops
* Vector -> Info [+50]
```

```
* Network -> Create New Network -> Transform -> Remove -> Loops [Create New Network: yes]
* Network -> Create New Network -> Transform -> Arcs to Edges -> Bidirected only -> Min value [Create New Network: yes]
* Network -> Save [AA_hits.net]
* Network -> Info -> Line Values [#30]
```
 ==============================================================================
5. Min of Bidirected Arcs of N4 (4342)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:             30.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]         8510     90.8024         8510   90.8024
 (                1.0000 ...                2.0000]          677      7.2236         9187   98.0260
 (                2.0000 ...                3.0000]          126      1.3444         9313   99.3705
 (                3.0000 ...                4.0000]           41      0.4375         9354   99.8079
 (                4.0000 ...                5.0000]            7      0.0747         9361   99.8826
 (                5.0000 ...                6.0000]            6      0.0640         9367   99.9466
 (                6.0000 ...                7.0000]            0      0.0000         9367   99.9466
 (                7.0000 ...                8.0000]            2      0.0213         9369   99.9680
 (                8.0000 ...                9.0000]            0      0.0000         9369   99.9680
 (                9.0000 ...               10.0000]            0      0.0000         9369   99.9680
 (               10.0000 ...               11.0000]            0      0.0000         9369   99.9680
 (               11.0000 ...               12.0000]            0      0.0000         9369   99.9680
 (               12.0000 ...               13.0000]            2      0.0213         9371   99.9893
 (               13.0000 ...               14.0000]            0      0.0000         9371   99.9893
 (               14.0000 ...               15.0000]            0      0.0000         9371   99.9893
 (               15.0000 ...               16.0000]            0      0.0000         9371   99.9893
 (               16.0000 ...               17.0000]            0      0.0000         9371   99.9893
 (               17.0000 ...               18.0000]            0      0.0000         9371   99.9893
 (               18.0000 ...               19.0000]            0      0.0000         9371   99.9893
 (               19.0000 ...               20.0000]            0      0.0000         9371   99.9893
 (               20.0000 ...               21.0000]            0      0.0000         9371   99.9893
 (               21.0000 ...               22.0000]            0      0.0000         9371   99.9893
 (               22.0000 ...               23.0000]            0      0.0000         9371   99.9893
 (               23.0000 ...               24.0000]            0      0.0000         9371   99.9893
 (               24.0000 ...               25.0000]            0      0.0000         9371   99.9893
 (               25.0000 ...               26.0000]            0      0.0000         9371   99.9893
 (               26.0000 ...               27.0000]            0      0.0000         9371   99.9893
 (               27.0000 ...               28.0000]            0      0.0000         9371   99.9893
 (               28.0000 ...               29.0000]            0      0.0000         9371   99.9893
 (               29.0000 ...               30.0000]            1      0.0107 
```
* To look only of those actors who highly collaborate:
* Network -> Create New Network -> Remove -> Lines with Value -> Lower Than [3]
* Network -> Create PArtition -> Degree -> All
* Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [1-*]
* Network -> Info -> General
```
==============================================================================
14. Extracting N13 according to C6 [1-*] (674)
==============================================================================
Number of vertices (n): 674
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0            862
----------------------------------------------------------
Total number of lines                     0            862
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
```
* Draw -> Network + First Partition
* Proceed with islands:
- Line islands [3,  200]
- Canonized [Decreasing frequencies] 
- Extract [1-56]  (obtained islands of at least 4 authors)
- Draw Network -> Export [Figures/AA_islands_4orMoreAuthors]

# Second co-authorship network

* Calculate t(WA_hits)*nWA_hits   (nWA is normalized network of WA_hits)
* Select WA_hits network
* Macro -> Play -> [select the macro in the folder] norm2.mcr (1931 (= size of rows (works)) (Note: The macro is not originally in the Pajek files, Vlado prepared it. It is for normalization...)
* Select transposed vector WA as 1st, and normalized WA as 2nd
* Networks -> Multiply Networks [Result is 1-mode network]
* Network -> Info -> General
```
==============================================================================
60. Multiplying N59 * N58 [1-Mode] (4342)
==============================================================================
Number of vertices (n): 4342
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1            309              0
Number of lines with value#1          22777              0
----------------------------------------------------------
Total number of lines                 23086              0
----------------------------------------------------------
Number of loops                        4342              0
Number of multiple lines                  0              0
----------------------------------------------------------
```
* Network -> Create Vector -> Get Loops
* Info -> Vector [+50]
```
==============================================================================
19. Loops from N60 (4342)
==============================================================================
Dimension: 4342
The lowest value:                         0.0455
The highest value:                       12.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      2234                     12.0000   TAKIZAWA_M
         2      2232                     12.0000   ENOKIDO_T
         3       391                     10.0000   [ANONYMO_
         4       260                      6.0274   KHAN_S
         5        75                      6.0000   RADU_L
         6       175                      4.9667   LAGO_P
         7       249                      4.8095   KERN_E
         8       534                      4.5000   CAMERON_K
         9      2233                      4.1667   AIKEBAIE_A
        10       111                      4.1667   CORBETT_J
        11       332                      4.0373   WANG_Y
        12        71                      3.9000   MOLLA_A
        13      1384                      3.5000   LAMB_J
        14      2387                      3.5000   LENT_R
        15      1135                      3.4100   DENZER_R
        16       335                      3.3167   LEE_S
        17        51                      3.3167   ZHANG_J
        18        16                      3.3083   WATSON_R
        19       136                      3.2929   ZHANG_Y
        20       389                      3.2917   LEE_J
        21       469                      3.2500   KHARCHEN_V
        22      2186                      3.2500   SINGH_S
        23       117                      3.1167   WANG_X
        24       134                      3.1167   PARK_S
        25       125                      3.0833   USLANDER_T
        26       112                      3.0000   HERNANDE_A
        27        52                      3.0000   ANTHONY_B
        28       743                      3.0000   THIMM_H
        29      1051                      2.9040   WANG_L
        30       289                      2.7833   HANKEL_A
        31        73                      2.7667   PERNICI_B
        32      1691                      2.7500   MLAKAR_P
        33      1689                      2.7500   BOZNAR_M
        34      1205                      2.7500   BUYYA_R
        35      1050                      2.6667   MITTAL_S
        36       473                      2.5000   ZULKEPLE_S
        37       472                      2.5000   SUPARTA_W
        38       196                      2.5000   KOO_C
        39       159                      2.5000   MISHRA_A
        40      2499                      2.5000   TYURIN_S
        41       178                      2.4762   NAUMANN_S
        42         5                      2.4000   BUTLER_T
        43        46                      2.3667   KIM_J
        44      2139                      2.3667   LI_K
        45       502                      2.3667   PIATTINI_M
        46      2777                      2.3333   ISSA_T
        47       693                      2.3333   WANG_D
        48      2127                      2.3333   PEDRAM_M
        49       222                      2.2417   LI_X
        50       254                      2.2000   PATTINSO_C
```
* Network ->... -> Remove -> Loops
* ...  Arcs->Edges -> Bidirected only -> Sum values
* Network -> info -> General 
```
==============================================================================
62. Bidirected Arcs to Edges (SUM) of N61 (4342)
==============================================================================
Number of vertices (n): 4342
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0            384
Number of lines with value#1              0           8988
----------------------------------------------------------
Total number of lines                     0           9372
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
```
* Network -> Save [Co_hits.net]

* Look at islands:
 -  Network -> Create Partition -> Islands > Generate Networks with Islands
 -  Network -> Create Partition -> Islands > Lin Weight [Min: 2, Max 50]  (try with different sizes)
 - Partition -> Canonical Partition -> Decreasing Frequencies
 - Info -> Partition
```
==============================================================================
46. Canonized [Decreasing frequencies] C45 (4342)
==============================================================================
Dimension: 4342
The lowest value:    0
The highest value: 800

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       659   15.1773       659   15.1773 MELVILLE_N
         1        49    1.1285       708   16.3058 COOPER_V
         2        46    1.0594       754   17.3653 KUMAR_P
         3        41    0.9443       795   18.3095 ARDITO_L
         4        39    0.8982       834   19.2077 BRAUN_E
         5        33    0.7600       867   19.9678 HILTY_L
         6        31    0.7140       898   20.6817 LEE_M
         7        29    0.6679       927   21.3496 FENG_Y
         8        27    0.6218       954   21.9714 SHARMA_S
         9        22    0.5067       976   22.4781 GUAMAN_D
        10        22    0.5067       998   22.9848 GUPTA_M
        11        22    0.5067      1020   23.4915 MOGHADDA_F
        12        21    0.4836      1041   23.9751 SIMOES_M
        13        20    0.4606      1061   24.4357 ANTHONY_J
        14        20    0.4606      1081   24.8964 GARCIA-M_G
        15        20    0.4606      1101   25.3570 JENKIN_T
.......
```
* Select some islands and extract them
 -  Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [1-3]
 -  Draw -> Network + First Partition

## WHICH ISLANDS to find?
 - the largest island
 - island with the largest weights
- islands with interesting authors

