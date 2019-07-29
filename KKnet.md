# Construct KK network  (network network of keywords co-occurence) (Results corrected to networks withouth phrases.)

 (the below procedure is the same as multiplying t(WK)*WK network and transforming bidirected arcs to edges)

* Network -> Read [WK_hits.net]
* Network -> 2-mode Network -> 2-Mode to 1-Mode -> Include Loops (first we have to select that we would like to have also loops)
* Network -> 2-mode Network -> 2-Mode to 1-Mode -> Columns
* Network -> Info -> General
```
==============================================================================
49. Network from COLS in affiliation network N48 (4017)
==============================================================================
Number of vertices (n): 4017
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0         100803
Number of lines with value#1              0          29853
----------------------------------------------------------
Total number of lines                     0         130656
----------------------------------------------------------
Number of loops                           0           4017
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.01594512
Average Degree = 65.05153099
```
* Network -> Create Vector -> Get Loops  (this counts the number of occurrences of a keyword in papers)
* Vector -> Info [+50]    (of course, we get the same results as above for indegree ok WK)
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        25                   1226.0000   green
         2         6                    936.0000   information
         3        10                    767.0000   system
         4        52                    668.0000   energy
         5       102                    633.0000   technology
         6        49                    559.0000   computing
         7        18                    413.0000   environmental
         8         8                    378.0000   management
         9        54                    313.0000   datum
        10       379                    299.0000   compute
        11       370                    298.0000   cloud
        12        96                    291.0000   model
        13        74                    267.0000   power
        14        23                    248.0000   sustainability
        15       112                    245.0000   base
        16       131                    241.0000   efficiency
        17       106                    217.0000   performance
        18       331                    213.0000   communication
        19        60                    209.0000   consumption
        20       147                    187.0000   sustainable
        21       263                    184.0000   software
        22        59                    182.0000   network
        23       452                    182.0000   environment
        24       551                    177.0000   efficient
        25       621                    163.0000   center
        26       270                    162.0000   use
        27       113                    161.0000   resource
        28       353                    149.0000   aware
        29       605                    147.0000   algorithm
        30       144                    143.0000   development
        31       125                    142.0000   design
        32       226                    137.0000   analysis
        33       155                    137.0000   service
        34       267                    127.0000   application
        35       425                    105.0000   approach
        36       224                    103.0000   study
        37       304                    102.0000   virtual
        38        34                     96.0000   framework
        39       152                     92.0000   impact
        40        66                     90.0000   machine
        41       136                     86.0000   optimization
        42      1176                     84.0000   scheduling
        43       258                     84.0000   process
        44       323                     82.0000   server
        45       104                     81.0000   strategy
        46       158                     78.0000   architecture
        47       284                     78.0000   dynamic
        48        72                     77.0000   smart
        49       983                     76.0000   virtualization
        50       190                     76.0000   case
```
* Network -> Create New Network -> Transform -> Remove Loops
* Network -> Save [KKc_hits.net] (clean network of Keywords without loops)

## Analyze the KKc network
* Network -> Info -> Line Values [#20]
* We can delete line values lower to selected threshold or search for line islands:
* Network -> Create Partiton -> Islands -> Generate Network with Island
* Network -> Create Partiton -> Islands -> Line Weights [Min Size: 2, Max Size:75]
* Partition -> Info -> General
```
==============================================================================
102. Islands [Line Weights] in N50 [2,75] (4017, Islands=6)
==============================================================================
Dimension: 4017
The lowest value:  0
The highest value: 6

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      3932   97.8840      3932   97.8840 impression
         1         2    0.0498      3934   97.9338 contamination
         2         2    0.0498      3936   97.9836 quantum
         3         2    0.0498      3938   98.0334 raspberry
         4         2    0.0498      3940   98.0831 petri
         5         2    0.0498      3942   98.1329 remote
         6        75    1.8671      4017  100.0000 information
 ----------------------------------------------------------------
       Sum      4017  100.0000
```
* Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [6]
* Draw -> Network
   - Network -> Create New Network -> Transform -> Sort Lines -> Line Values -> Asceding
   - Select  previous partition of islands (size 4017) and vector of Loops (size 4017). Operations -> Vector + Partition -> Extract Subvector [6]
- Draw -> Network + First Vector
- Network -> Save [KKc_hits_LineIsland75.net]
- Save Figure as: Draw window -> Export -> 2D -> SVG -> Genral  [KKc_LineIsland75.svg]


***

## Construct normalized WK network (a normalized network of works x keywords)
* File -> Network -> Read [WK_hits.net]
* Macro -> Play -> [select the macro in the folder] norm2.mcr (1931  (= size of rows (works))  (Note: The macro is not originally in the Pajek files, Vlado prepared it. It is for normalization...)
* Network -> Save Network [nWK_combinedVertice_hits.net]
* Network -> Create Partition -> Degree -> Input
* Partition -> Canonical partition -> With decreasing frequencies
* Partition -> Info [100]
```
The highest clusters values: 

      Rank    Vertex   Cluster     Id
-------------------------------------
         1      1992       113     decision
         2      2301       112     cloud
         3      2262       111     communication
         4      2116       110     business
         5      2279       109     life
         6      2083       108     impact
         7      2254       107     server
         8      2198       106     application
         9      2055       105     engineering
        10      2310       104     compute
        11      1943       103     adoption
        12      2043       102     base
        13      2356       101     approach
        14      2044       100     resource
        15      1965        99     framework
        16      2552        98     center
        17      2109        97     behavior
        18      1968        96     perspective
        19      2201        95     use
        20      1956        94     green
        21      2687        93     issue
        22      1983        92     energy
        23      2033        91     technology
        24      2003        90     smart
        25      1947        89     practice
        26      2140        88     monitoring
        27      2497        87     save
        28      2398        86     scale
        29      2078        85     sustainable
        30      2075        84     development
        31      2513        83     metric
        32      2194        82     software
        33      1937        81     information
        34      1941        80     system
        35      2155        79     study
        36      2062        78     efficiency
        37      2056        77     design
        38      2284        76     aware
        39      1985        75     datum
        40      2027        74     model
        41      1997        73     machine
        42      1991        72     consumption
        43      1949        71     environmental
        44      2675        70     research
        45      1980        69     computing
        46      2298        68     computer
        47      2536        67     algorithm
        48      1954        66     sustainability
        49      1939        65     management
        50      2037        64     performance
        51      2235        63     virtual
        52      2067        62     optimization
        53      2035        61     strategy
        54      2482        60     efficient
        55      1993        59     support
        56      2005        58     power
        57      2012        57     informatics
        58      2001        56     sensor
        59      2930        55     multi
        60      1973        54     challenge
        61      3900        54     cluster
        62      2215        53     dynamic
        63      2089        53     architecture
        64      2157        52     analysis
        65      2086        52     service
        66      1957        51     social
        67      2349        51     infrastructure
        68      2914        50     virtualization
        69      2121        50     case
        70      1990        49     network
        71      2383        49     environment
        72      3107        48     scheduling
        73      2189        48     process
        74      1974        47     gi
        75      2290        47     method
        76      2867        46     carbon
        77      2503        46     integrate
        78      2504        45     waste
        79      2119        45     grid
        80      2029        44     review
        81      3029        44     cost
        82      2225        44     make
        83      2314        43     simulation
        84      2129        43     policy
        85      2052        43     control
        86      2039        42     firm
        87      2006        42     big
        88      2272        42     knowledge
        89      2306        41     user
        90      2269        41     factor
        91      4239        41     consolidation
        92      2649        40     evaluation
        93      2197        40     mobile
        94      2092        40     assessment
        95      1944        39     innovation
        96      3230        39     distribute
        97      2091        39     web
        98      1972        38     education
        99      2670        38     heterogeneous
       100      2296        38     survey
```

### Construct normalized KK network (normalized network of keywords co-occurence)
* Select Normalized WK network (nWK) and transpose it into one mode
* Network -> 2-Mode Network -> 2-Mode Network to 1-Mode -> Columns [Mark Option include loops]
* Network -> Info -> General
```
==============================================================================
56. Network from COLS in affiliation network N55 (4017)
==============================================================================
Number of vertices (n): 4017
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0         130656
----------------------------------------------------------
Total number of lines                     0         130656
----------------------------------------------------------
Number of loops                           0           4017
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.01594512
```
*  Network -> Create New Network -> Transform -> Remove Loops
*  Network -> Save [nKKc.net] (clean normalized network of Keywords without loops)
* Network -> Info -> General
```
==============================================================================
57. Deleted loops in N56 (4017)
==============================================================================
Number of vertices (n): 4017
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0         126639
----------------------------------------------------------
Total number of lines                     0         126639
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
```

## Analyze nKKC network
* Network -> Create Partition -> Islands -> Mark [Generate network with islands]
* Network -> Create Partition -> Islands -> Line Weights -> sizes [Min: 2, Max: 75]  (For sizes [Min: 2, Max: 200] the same number of islands is obtained. So island with 50 vertices is a subset of island with 200 vertices.)
* Partition -> Canonical Partition -> With Decreasing Frequencies
* Partition -> Info
```
==============================================================================
110. Canonized [Decreasing frequencies] C109 (4017)
==============================================================================
Dimension: 4017
The lowest value:   0
The highest value: 13

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      3915   97.4608      3915   97.4608 impression
         1        75    1.8671      3990   99.3279 information
         2         4    0.0996      3994   99.4274 site
         3         3    0.0747      3997   99.5021 simulation
         4         2    0.0498      3999   99.5519 species
         5         2    0.0498      4001   99.6017 remote
         6         2    0.0498      4003   99.6515 raspberry
         7         2    0.0498      4005   99.7013 petri
         8         2    0.0498      4007   99.7511 bin
         9         2    0.0498      4009   99.8008 long
        10         2    0.0498      4011   99.8506 semi
        11         2    0.0498      4013   99.9004 life
        12         2    0.0498      4015   99.9502 junction
        13         2    0.0498      4017  100.0000 diode
 ----------------------------------------------------------------
```

* Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [6]
* Draw -> Network
   - Network -> Create New Network -> Transform -> Sort Lines -> Line Values -> Ascending
- Draw -> Network
- Network -> Save [nKKc_hits_LineIsland75.net]
- Save Figure as: Draw window -> Export -> 2D -> SVG -> Genral  [nKKc_LineIsland75.svg]

## Analysis of the ```nKKc_hits``` network without 8 the most frequent words (which were included also in our search query) phrases)
* Read ```nKKc_hits``` network
* Search for the ID numbers of the following words: green, system, information, technology, energy, computing, environmental, and management. 
   - Click on magnifying glass in Network section and write down each word separately.
   - The obtain ID numbers are: 25, 10, 6, 102, 52, 49, 18, 8
* Partition -> Create Identity partition [4017]
* Partition -> Binarize Partition [25, 10, 6, 102, 52, 49, 18, 8]
* Partition -> Info
```
==============================================================================
113. Binarized C112 [25,,10,,6,,102,,52,,49,,18,,8] (4017)
==============================================================================
Dimension: 4017
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      4009   99.8008      4009   99.8008 impression
         1         8    0.1992      4017  100.0000 information
 ----------------------------------------------------------------
       Sum      4017  100.0000
```
* Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [0]
* Network -> Save [nKKc_hits_removed8vertices.net]
* Analyze the obtained network with Line Island approach:
   - Network -> Create Partition -> Islands -> Mark [Generate network with islands]
   - Network -> Create Partition -> Islands -> Line Weights -> sizes [Min: 2, Max: 50]  
   - Partition -> Canonical Partition -> With Decreasing Frequencies
* Partition -> Info
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      3790   94.5373      3790   94.5373 impression
         1        50    1.2472      3840   95.7845 practice
         2         6    0.1497      3846   95.9341 municipal
         3         6    0.1497      3852   96.0838 stakeholder
         4         5    0.1247      3857   96.2085 von
         5         4    0.0998      3861   96.3083 site
         6         4    0.0998      3865   96.4081 collaborative
         7         3    0.0748      3868   96.4829 carbon
         8         3    0.0748      3871   96.5577 protection
         9         3    0.0748      3874   96.6326 agent
        10         3    0.0748      3877   96.7074 gan
        11         3    0.0748      3880   96.7822 2
        12         3    0.0748      3883   96.8571 informatics
        13         3    0.0748      3886   96.9319 species
        14         3    0.0748      3889   97.0067 simulation
        15         3    0.0748      3892   97.0816 decision
        16         3    0.0748      3895   97.1564 transfer
        17         2    0.0499      3897   97.2063 scorecard
        18         2    0.0499      3899   97.2562 bridge
        19         2    0.0499      3901   97.3061 raspberry
        20         2    0.0499      3903   97.3559 czech
        21         2    0.0499      3905   97.4058 establishment
        22         2    0.0499      3907   97.4557 response
        23         2    0.0499      3909   97.5056 long
        24         2    0.0499      3911   97.5555 competitive
        25         2    0.0499      3913   97.6054 global
        26         2    0.0499      3915   97.6553 wi
        27         2    0.0499      3917   97.7052 publish
        28         2    0.0499      3919   97.7551 eco
        29         2    0.0499      3921   97.8049 sustain
        30         2    0.0499      3923   97.8548 random
        31         2    0.0499      3925   97.9047 material
        32         2    0.0499      3927   97.9546 business
        33         2    0.0499      3929   98.0045 public
        34         2    0.0499      3931   98.0544 physical
        35         2    0.0499      3933   98.1043 reality
        36         2    0.0499      3935   98.1542 build
        37         2    0.0499      3937   98.2040 kong
        38         2    0.0499      3939   98.2539 route
        39         2    0.0499      3941   98.3038 society
        40         2    0.0499      3943   98.3537 fine
        41         2    0.0499      3945   98.4036 theoretical
        42         2    0.0499      3947   98.4535 employee
        43         2    0.0499      3949   98.5034 state
        44         2    0.0499      3951   98.5533 importance
        45         2    0.0499      3953   98.6031 bin
        46         2    0.0499      3955   98.6530 mode
        47         2    0.0499      3957   98.7029 basin
        48         2    0.0499      3959   98.7528 country
        49         2    0.0499      3961   98.8027 cultural
        50         2    0.0499      3963   98.8526 programming
        51         2    0.0499      3965   98.9025 temporal
        52         2    0.0499      3967   98.9524 status
        53         2    0.0499      3969   99.0022 junction
        54         2    0.0499      3971   99.0521 quality
        55         2    0.0499      3973   99.1020 review
        56         2    0.0499      3975   99.1519 balancing
        57         2    0.0499      3977   99.2018 coastal
        58         2    0.0499      3979   99.2517 semi
        59         2    0.0499      3981   99.3016 chain
        60         2    0.0499      3983   99.3515 remote
        61         2    0.0499      3985   99.4013 greenhouse
        62         2    0.0499      3987   99.4512 time
        63         2    0.0499      3989   99.5011 e
        64         2    0.0499      3991   99.5510 change
        65         2    0.0499      3993   99.6009 petri
        66         2    0.0499      3995   99.6508 hci
        67         2    0.0499      3997   99.7007 geochemistry
        68         2    0.0499      3999   99.7506 challenge
        69         2    0.0499      4001   99.8004 internet
        70         2    0.0499      4003   99.8503 life
        71         2    0.0499      4005   99.9002 special
        72         2    0.0499      4007   99.9501 case
        73         2    0.0499      4009  100.0000 diode
 ----------------------------------------------------------------
       Sum      4009  100.0000


```
* Analyze first the largest island:
   - Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [1]
   - Draw the network [nKKc-without8vertices-LineIsland50.svg] and save the network [nKKc-without8vertices-LineIsland50.net]
* Analyze first the islands of size 2 to 6:
   - Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [2-73]
   - Draw the network [nKKc-without8vertices-LineIsland-Size2to6.svg] and save the network [nKKc-without8vertices-LineIsland-Size2to6.net]
