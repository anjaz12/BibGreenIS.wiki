# Construct KK network  (network network of keywords co-occurence)

 (the below procedure is the same as multiplying t(WK)*WK network and transforming bidirected arcs to edges)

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


***

## Construct normalized WK network (a normalized network of works x keywords)
* File -> Network -> Read [WK_combinedVertice_hits_Simplified.net]
* Macro -> Play -> [select the macro in the folder] norm2.mcr (1931  (= size of rows (works))  (Note: The macro is not originally in the Pajek files, Vlado prepared it. It is for normalization...)
* Network -> Save Network [nWK_combinedVertice_hits.net]
* Network -> Create Partition -> Centrality -> Degree -> Input
* Partition -> Canonical partition -> With decreasing frequencies
* Partition -> Info [100]
```
The highest clusters values: 

      Rank    Vertex   Cluster     Id
-------------------------------------
         1      2064       115     efficiency
         2      1986       114     datum
         3      2205       113     application
         4      2057       112     engineering
         5      2048       111     resource
         6      2029       110     model
         7      2363       109     approach
         8      1974       108     information_system
         9      2242       107     virtual
        10      2119       106     business
        11      1966       105     framework
        12      1941       104     management
        13      2695       103     issue
        14      2160       102     study
        15      1934       101     #green_information_system
        16      1969       100     perspective
        17      2261        99     server
        18      1993        98     decision
        19      1960        97     information
        20      2310        96     cloud
        21      2058        95     design
        22      2291        94     aware
        23      2112        93     behavior
        24      1955        92     sustainability
        25      2277        91     ict
        26      2504        90     save
        27      2683        89     research
        28      2003        88     sensor
        29      1982        87     computing
        30      1999        86     machine
        31      2198        85     green
        32      2039        84     performance
        33      1992        83     consumption
        34      2939        82     multi
        35      2074        81     technology
        36      1950        80     environmental
        37      2600        79     green_computing
        38      2069        78     optimization
        39      2490        77     efficient
        40      2037        76     strategy
        41      2520        75     metric
        42      2077        74     development
        43      2045        73     base
        44      2307        72     compute
        45      2086        71     impact
        46      1932        70     #green_it
        47      2405        69     scale
        48      2080        68     sustainable
        49      2286        67     life
        50      2201        66     software
        51      2005        65     smart
        52      1948        64     practice
        53      2007        63     power
        54      2543        62     algorithm
        55      2559        61     center
        56      1933        60     #green_ict
        57      2208        59     use
        58      2197        58     green_software
        59      1984        57     energy
        60      1944        56     adoption
        61      1991        55     network
        62      2390        55     environment
        63      1976        54     gi
        64      2298        54     method
        65      3116        53     scheduling
        66      2194        53     process
        67      2162        52     analysis
        68      2090        52     service
        69      2511        51     waste
        70      2122        51     grid
        71      1957        50     social
        72      2356        50     infrastructure
        73      1975        49     challenge
        74      3910        49     cluster
        75      2923        48     virtualization
        76      2125        48     case
        77      1994        47     support
        78      2126        47     environmental_information_system
        79      2031        46     review
        80      3038        46     cost
        81      2232        46     make
        82      2321        45     simulation
        83      2134        45     policy
        84      2054        45     control
        85      2319        44     user
        86      2276        44     factor
        87      4249        44     consolidation
        88      2295        43     communication
        89      2222        43     dynamic
        90      2095        43     architecture
        91      1945        42     innovation
        92      3239        42     distribute
        93      2087        42     web
        94      2876        41     carbon
        95      2510        41     integrate
        96      2145        41     monitoring
        97      2041        40     firm
        98      2008        40     big
        99      2280        40     knowledge
       100      1971        39     digital
```

### Construct normalized KK network (normalized network of keywords co-occurence)
* Select Normalized WK network (nWK) and transpose it into one mode
* Network -> 2-Mode Network -> 2-Mode Network to 1-Mode -> Columns [Mark Option include loops]
* Network -> Info -> General
```
==============================================================================
3. Network from COLS in affiliation network N2 (4026)
==============================================================================
Number of vertices (n): 4026
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0         129781
----------------------------------------------------------
Total number of lines                     0         129781
----------------------------------------------------------
Number of loops                           0           4026
Number of multiple lines                  0              0
----------------------------------------------------------
```
*  Network -> Create New Network -> Transform -> Remove Loops
*  Network -> Save [nKKc.net] (clean normalized network of Keywords without loops)
* Network -> Info -> General
```
==============================================================================
29. nKKc (4026)
==============================================================================
Number of vertices (n): 4026
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0         125755
----------------------------------------------------------
Total number of lines                     0         125755
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
```

## Analyze nKKC network
* Network -> Create Partition -> Islands -> mark [Generate network with islands]
* Network -> Create Partition -> Islands -> Line Weights -> sizes [Min: 2, Max:50]  (For sizes [Min: 2, Max: 200] the same number of islands is obtained. So island with 50 vertices is a subset of island with 200 vertices.)
* Partition -> Canonical Partition -> With Decreasing Frequencies
* Partition -> Info
```
55. Canonized [Decreasing frequencies] C54 (4026)
==============================================================================
Dimension: 4026
The lowest value:   0
The highest value: 36

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      3903   96.9449      3903   96.9449 impression
         1        50    1.2419      3953   98.1868 #green_it
         2         4    0.0994      3957   98.2861 site
         3         3    0.0745      3960   98.3607 energy_informatics
         4         2    0.0497      3962   98.4103 kong
         5         2    0.0497      3964   98.4600 species
         6         2    0.0497      3966   98.5097 geochemistry
         7         2    0.0497      3968   98.5594 raspberry
         8         2    0.0497      3970   98.6090 long
         9         2    0.0497      3972   98.6587 interaction
        10         2    0.0497      3974   98.7084 semi
        11         2    0.0497      3976   98.7581 competitive
        12         2    0.0497      3978   98.8077 publish
        13         2    0.0497      3980   98.8574 junction
        14         2    0.0497      3982   98.9071 agent
        15         2    0.0497      3984   98.9568 greenhouse
        16         2    0.0497      3986   99.0065 bin
        17         2    0.0497      3988   99.0561 mode
        18         2    0.0497      3990   99.1058 physical
        19         2    0.0497      3992   99.1555 scorecard
        20         2    0.0497      3994   99.2052 land
        21         2    0.0497      3996   99.2548 balancing
        22         2    0.0497      3998   99.3045 temporal
        23         2    0.0497      4000   99.3542 quality
        24         2    0.0497      4002   99.4039 review
        25         2    0.0497      4004   99.4536 chain
        26         2    0.0497      4006   99.5032 carbon
        27         2    0.0497      4008   99.5529 petri
        28         2    0.0497      4010   99.6026 e
        29         2    0.0497      4012   99.6523 remote
        30         2    0.0497      4014   99.7019 coastal
        31         2    0.0497      4016   99.7516 internet
        32         2    0.0497      4018   99.8013 life
        33         2    0.0497      4020   99.8510 change
        34         2    0.0497      4022   99.9006 random
        35         2    0.0497      4024   99.9503 case
        36         2    0.0497      4026  100.0000 diode
 ----------------------------------------------------------------

```