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
* Network -> Create Vector -> Centrality -> Degree -> Input
* Partition -> Canonical partition -> With decreasing frequencies
* Partition -> Info [100]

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
* 