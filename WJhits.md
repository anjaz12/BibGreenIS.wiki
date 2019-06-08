## Analyze WKhits network

* Read network WK_combinedVertices_hits.net
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 32. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\Calculated networks\WJ_hits.net [2-Mode] (2600)
==============================================================================
Number of vertices (n): 2600
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  2995              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines               1012              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=669
```
* Network - 2-mode network - partition into 2 modes
* Partition -> Info
```
==============================================================================
17. 2-Mode partition of N32 (2600)
==============================================================================
Dimension: 2600
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      1931   74.2692      1931   74.2692 DAVIDSON_E(2011):421
         2       669   25.7308      2600  100.0000 *****
 ----------------------------------------------------------------
       Sum      2600  100.0000
```
* Network -> Create New Network -> Transform -> Line Values  -> Set all line values to 1
* Network -> Create New Network -> Transform -> Remove  -> Multiple Lines -> Single Line
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 34. Simplification (Single Line) of N33 (2600)
==============================================================================
Number of vertices (n): 2600
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  1983              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=669
```

## Indegree 

* Network -> Create VEctor -> Centrality -> Degree -> Input
* Info -> Vector [+50]   (look for the firs 50 jornals according to number of published works)
```
==============================================================================
16. Input Degree of N34 (2600)
==============================================================================
Dimension: 2600
The lowest value:                         0.0000
The highest value:                      544.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      1932                    544.0000   *****
         2      2033                     48.0000   LECT NOTES COMPUT SC
         3      2047                     35.0000   IFIP ADV INF COMM TE
         4      2020                     29.0000   SUSTAIN COMPUT-INFOR
         5      2105                     23.0000   STUD SYST DECIS CONT
         6      1966                     21.0000   ADV INTELL SYST
         7      2022                     20.0000   COMM COM INF SC
         8      1985                     19.0000   ENVIRON MODELL SOFTW
         9      2048                     19.0000   FUTURE GENER COMP SY
        10      2042                     15.0000   COMPUTER
        11      1963                     15.0000   SUSTAINABILITY-BASEL
        12      2018                     12.0000   IT PROF
        13      1986                     12.0000   PROCEDIA COMPUT SCI
        14      2341                     11.0000   CLUSTER COMPUT
        15      2138                     11.0000   J SUPERCOMPUT
        16      1971                     10.0000   INFORM SYST FRONT
        17      1959                     10.0000   J CLEAN PROD
        18      2010                      8.0000   ADV SCI LETT
        19      1968                      8.0000   COMPUT NETW
        20      1958                      8.0000   J STRATEGIC INF SYST
        21      2221                      8.0000   FUJITSU SCI TECH J
        22      2193                      8.0000   P ANN HICSS
        23      2185                      8.0000   CONCURR COMP-PRACT E
        24      2126                      8.0000   ADV MATER RES-SWITZ
        25      2058                      8.0000   ACSR ADV COMPUT
        26      2043                      7.0000   IEEE ACCESS
        27      1960                      7.0000   INFORM SYST J
        28      1945                      7.0000   RENEW SUST ENERG REV
        29      2388                      7.0000   INT J ADV COMPUT SC
        30      2362                      7.0000   INT CON ADV INFO NET
        31      2222                      7.0000   ENVIRON SCI ENG
        32      2066                      7.0000   LECT NOTES BUS INF P
        33      2054                      7.0000   J NETW COMPUT APPL
        34      2021                      6.0000   J SOFTW-EVOL PROC
        35      2545                      6.0000   SUSTAIN ENERG DEV
        36      2384                      6.0000   KSII T INTERNET INF
        37      2230                      6.0000   ADV ENVIRON RES
        38      2201                      6.0000   APPL MECH MATER
        39      2117                      6.0000   COMPUT J
        40      2111                      6.0000   PROGR IS
        41      2044                      5.0000   COMPUTING
        42      2035                      5.0000   COMPUT SCI-RES DEV
        43      2031                      5.0000   BUS INFORM SYST ENG+
        44      1979                      5.0000   COMMUN ASSOC INF SYS
        45      1954                      5.0000   COMPUT HUM BEHAV
        46      1933                      5.0000   MIS QUART
        47      2425                      5.0000   INT CONF UTIL CLOUD
        48      2377                      5.0000   INT CONF CLOUD COMP
        49      2063                      5.0000   LECT NOTES ARTIF INT
        50      2030                      4.0000   EUR J INFORM SYST
```

* Operations - Vector + Partition - Extract SubVector [2] (=669 nodes)
* File -> Vector -> Save [WJ_hits_Indegree.clu]