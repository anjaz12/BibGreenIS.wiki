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
Number of lines with value=1          39563              0
Number of lines with value#1            254              0
----------------------------------------------------------
Total number of lines                 39817              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              12771              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=4026
```
* Network -> Create New Network -> Transform -> Line Values -> Set all line values to 1
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 2. All line values of N1 set to 1 (5957)
==============================================================================
Number of vertices (n): 5957
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 39817              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              12771              0
----------------------------------------------------------
2-Mode Network: Rows=1931, Cols=4026
```
* Network -> Create New Network -> Transform -> Remove ->Multiple Lines -> Single line
```
==============================================================================
Info on 2-Mode Network 3. Simplification (Single Line) of N2 (5957)
==============================================================================
Number of vertices (n): 5957
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 27046              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
```
* Network -> 2-Mode Network -> Partition into 2 Modes
* PArtition -> Info
```
==============================================================================
1. 2-Mode partition of N3 (5957)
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
* In WH_combinedVertice_hits network we have:
```
	N nodes N arcs 
Net	5957	27046
# W	1931 
# K	4026
```
## Indegree
* Network -> Create Cector -> Centrality -> Degree -> Input
```
==============================================================================
1. Input Degree of N3 (5957)
==============================================================================
Dimension: 5957
The lowest value:                         0.0000
The highest value:                      651.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      1984                    651.0000   energy
         2      2600                    486.0000   green_computing
         3      2198                    423.0000   green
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
        43      1934                     87.0000   #green_information_system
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
Sum (all values):                     27046.0000
```
* Vector -> Save [WK_combinedVertices_hits_indegree.vec]