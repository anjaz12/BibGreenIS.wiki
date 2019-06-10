# Keywords for journals

## JK 
* We are working with reduced networks WK_combinedVertices_hits.net and WJ_hits.net
* Multiplication of the networks JW x WK = JK (journal * keywords. We have to multiply t(WJ_hits)*WK_combinedVertices_hits_Simplified  (t() means transpose).
* Network -> Save [JK_hits.net]
* Network -> Info -> General

## nJK (normalized)
* We are working with reduced networks WK_combinedVertices_hits.net and WJ_hits.net
* Multiplication of the networks JW x WK = JK (journal * keywords. We have to multiply t(WJ_hits)*WK_combinedVertices_hits_Simplified  (t() means transpose).
* Info on networks
```
WJ_hits:                             Rows=1931, Cols=669
WK_combinedVertices_hits_Simplified: Rows=1931, Cols=4026
```
* Normalized both with norm2.mcr (choose number of rows = 1931)
 - Choose WJ_hits network AND Macro -> Play [Select: norm2.mcr] and [1931]
 - Choose WK_combinedVertices_hits_Simplified network AND Macro -> Play [Select: norm2.mcr] and [1931]
* Choose normalized Choose WJ_hits network AND  Network -> 2-Mode Networks -> Transpose 2-mode
* Choose Transposed normalizedWJs_hits - as 1stand normalizedWK_combinedVertices_hits_Simplified - as 2nd
* Networks- Multiply Networks
* Network -> Save [nJK_hits.net]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 9. Multiplying N8 * N5 [2-Mode] (4695)
==============================================================================
Number of vertices (n): 4695
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              3
Number of lines with value#1              0          19447
----------------------------------------------------------
Total number of lines                     0          19450
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=669, Cols=4026
```
________________________________________________________________________________________________________________
# Analyze keywords in chosen journals (first with JK_hits.net (later with normalized one)

## SUSTAINABILITY-BASEL [32]
* Partition -> Create Identity partition [669]
* Binarize Partition [32]
* Partition -> Info
```

==============================================================================
8. Binarized C7 [32] (669)
==============================================================================
Dimension: 669
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       668   99.8505       668   99.8505         1
         1         1    0.1495       669  100.0000        32
 ----------------------------------------------------------------

```
* Partition -> Create Constant Partition  [Dimension: 4026, Constant: 1] (as JK 2-Mode Network: Rows=669, Cols=4026)
* Select constant partition (4026) as 1st and  partition obtained from cluster (669) as 2nd
* Partitions -> Fuse partitions
* Partition -> Info
```
==============================================================================
Fusing Partitions
==============================================================================
 Time spent:  0:00:00

==============================================================================
10. Fusion of C8 and C9 (4695)
==============================================================================
Dimension: 4695
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       668   14.2279       668   14.2279 *****
         1         1    0.0213       669   14.2492 SUSTAINABILITY-BASEL
         2      4026   85.7508      4695  100.0000 #green_it
 ----------------------------------------------------------------
```
*  Select JK_hits network
*  Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [1-*]
* ** The obtained network will be used later**
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 3. Extracting N1 according to C10 [1-*] (4027)
==============================================================================
Number of vertices (n): 4027
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0             34
Number of lines with value#1              0            181
----------------------------------------------------------
Total number of lines                     0            215
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1, Cols=4026
```

* Partition -> Info (check the obtained partition)
```
==============================================================================
11. Extracting from C10 vertices determined by C10 [1-*] (4027)
==============================================================================
Dimension: 4027
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         1    0.0248         1    0.0248 SUSTAINABILITY-BASEL
         2      4026   99.9752      4027  100.0000 #green_it
 ----------------------------------------------------------------
       Sum      4027  100.0000
```

* Network -> Create Vector -> Centrality ->  Weighted degree -> Input (to compute WEIGHTED indegree vector for network of SUSTAINABILITY-BASEL and keywords)
* We need to Extract the Keywords part:
- select Input WEIGHTED degree vector
- select the previously obtained partition (1= journal, 2=keywords) 
- Operations -> Vector+Partition -> Extract subvector [2]

* To get labels we need to 'complete' this with vector (that would have the same size as previous vector (4027 and not 4016)
* Vector -> Create Constant vector of 0 of set Journals (size of cluster that we search for)
* Constant vector [Dimension: 1, COnstant: 0]
* Set the constant vector (of size 1) as 2st, and weighted degree network (size 4026) as 2nd
* Vectors -> Fuse vectors
* Info -> Vectors [+50]    (look at first 50 keywords in that journal)  (now we can see the labels - most important keywords)
* Save the vector values to the Excel file [TopJournals_Keywords.xlsx]
* Info -> Vector [+50]
```
==============================================================================
8. Fusion of V4 and V7 (4027)
==============================================================================
Dimension: 4027
The lowest value:                         0.0000
The highest value:                       27.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       150                     27.0000   sustainable
         2        30                     24.0000   information
         3        14                     18.0000   adoption
         4       147                     17.0000   development
         5       109                     16.0000   performance
         6        11                     16.0000   management
         7        15                     15.0000   innovation
         8        20                     14.0000   environmental
         9        25                     13.0000   sustainability
        10         2                     12.0000   #green_it
        11         8                     11.0000   organizational
        12       189                     10.0000   business
        13       144                     10.0000   technology
        14       122                      8.0000   outcome
        15       117                      8.0000   manufacturing
        16       230                      8.0000   study
        17        56                      8.0000   datum
        18       107                      8.0000   strategy
        19        99                      8.0000   model
        20         4                      8.0000   #green_information_system
        21       348                      7.0000   mining
        22       155                      7.0000   small
        23       154                      7.0000   enterprise
        24       148                      7.0000   medium
        25       143                      7.0000   evidence
        26        62                      6.0000   consumption
        27         3                      6.0000   #green_ict
        28       115                      6.0000   base
        29       108                      6.0000   role
        30       195                      6.0000   case
        31       185                      6.0000   community
        32       738                      6.0000   culture
        33        79                      6.0000   learn
        34      1014                      5.0000   regulation
        35       123                      5.0000   view
        36       121                      5.0000   organization
        37       118                      5.0000   resource
        38       234                      5.0000   determinant
        39       460                      5.0000   environment
        40       911                      5.0000   motivation
        41       112                      5.0000   perception
        42       111                      5.0000   firm
        43        54                      5.0000   energy
        44      1638                      5.0000   legal
        45       182                      5.0000   behavior
        46       347                      5.0000   ict
        47       338                      5.0000   theoretical
        48       670                      5.0000   green_computing
        49        39                      5.0000   perspective
        50       156                      5.0000   impact
```


## J CLEAN PROD  [28]

* Partition -> Create Identity partition [669]
* Binarize Partition [89]
* Partition -> Info
```
==============================================================================
3. Binarized C2 [28] (669)
==============================================================================
Dimension: 669
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       668   99.8505       668   99.8505         1
         1         1    0.1495       669  100.0000        28
 ----------------------------------------------------------------
```
* Partition -> Create Constant Partition  [Dimension: 4026, Constant: 1] (as JK 2-Mode Network: Rows=669, Cols=4026)
* Select partition obtained from cluster (669)  as 1st constant partition (4026) as 2nd
* Partitions -> Fuse partitions
* Partition -> Info
```
==============================================================================
5. Fusion of C3 and C4 (4695)
==============================================================================
Dimension: 4695
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       668   14.2279       668   14.2279 *****
         1         1    0.0213       669   14.2492 J CLEAN PROD
         2      4026   85.7508      4695  100.0000 #green_it
 ----------------------------------------------------------------
```
*  Select JK_hits network
*  Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [1-*]
* ** The obtained network will be used later**
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 2. Extracting N1 according to C5 [1,2] (4027)
==============================================================================
Number of vertices (n): 4027
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0             61
Number of lines with value#1              0             96
----------------------------------------------------------
Total number of lines                     0            157
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1, Cols=4026
```

* Partition -> Info (check the obtained partition)
```
==============================================================================
9. Extracting from C8 vertices determined by C8 [1-*] (4027)
==============================================================================
Dimension: 4027
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         1    0.0248         1    0.0248 J CLEAN PROD
         2      4026   99.9752      4027  100.0000 #green_it
 ----------------------------------------------------------------
       Sum      4027  100.0000
```

* Network -> Create Vector -> Centrality ->  Weighted degree -> Input (to compute WEIGHTED indegree vector for network of J CLEAN PROD and keywords)
* We need to Extract the Keywords part:
- select Input WEIGHTED degree vector
- select the previously obtained partition (1= journal, 2=keywords) 
- Operations -> Vector+Partition -> Extract subvector [2]

* To get labels we need to 'complete' this with vector (that would have the same size as previous vector (4027 and not 4026)
* Vector -> Create Constant vector of 0 of set J (size of cluster that we search for)
* Constant vector [Dimension: 1, Constant: 0]
* Set the constant vector (of size 1) as 2st, and weighted degree network (size 4026) as 2nd
* Vectors -> Fuse vectors
* Info -> Vectors [+50]    (look at first 50 keywords in that journal)  (now we can see the labels - most important keywords)
* Save the vector values to the Excel file [TopJournals_Keywords.xlsx]

________________________________________________________________________________________________________________
# Analyze keywords in chosen journals with normalized nJK_hits.net 

## SUSTAINABILITY-BASEL [32]
* Select nJK_net.net
* Partition -> Create Identity partition [669]
* Binarize Partition [32]
* Partition -> Info
```

==============================================================================
8. Binarized C7 [32] (669)
==============================================================================
Dimension: 669
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       668   99.8505       668   99.8505         1
         1         1    0.1495       669  100.0000        32
 ----------------------------------------------------------------

```
* Partition -> Create Constant Partition  [Dimension: 4026, Constant: 1] (as JK 2-Mode Network: Rows=669, Cols=4026)
* Select constant partition (4026) as 1st and  partition obtained from cluster (669) as 2nd
* Partitions -> Fuse partitions
* Partition -> Info
```
==============================================================================
10. Fusion of C8 and C9 (4695)
==============================================================================
Dimension: 4695
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       668   14.2279       668   14.2279 *****
         1         1    0.0213       669   14.2492 SUSTAINABILITY-BASEL
         2      4026   85.7508      4695  100.0000 #green_it
 ----------------------------------------------------------------
```
*  Select nJK_hits network
*  Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [1-*]
* ** The obtained network will be used later**
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 10. Extracting N9 according to C10 [1-*] (4027)
==============================================================================
Number of vertices (n): 4027
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0            215
----------------------------------------------------------
Total number of lines                     0            215
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=1, Cols=4026
Density [2-Mode] = 0.05340288

2-Mode Network: Rows=1, Cols=4026
```

* Partition -> Info (check the obtained partition)
```
==============================================================================
11. Extracting from C10 vertices determined by C10 [1-*] (4027)
==============================================================================
Dimension: 4027
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         1    0.0248         1    0.0248 SUSTAINABILITY-BASEL
         2      4026   99.9752      4027  100.0000 #green_it
 ----------------------------------------------------------------
       Sum      4027  100.0000
```

* Network -> Create Vector -> Centrality ->  Weighted degree -> Input (to compute WEIGHTED indegree vector for network of SUSTAINABILITY-BASEL and keywords)
* We need to Extract the Keywords part:
- select Input WEIGHTED degree vector
- select the previously obtained partition (1= journal, 2=keywords) 
- Operations -> Vector+Partition -> Extract subvector [2]

* To get labels we need to 'complete' this with vector (that would have the same size as previous vector (4027 and not 4026)
* Vector -> Create Constant vector of 0 of set Journals (size of cluster that we search for)
* Constant vector [Dimension: 1, COnstant: 0]
* Set the constant vector (of size 1) as 2st, and weighted degree network (size 4026) as 2nd
* Vectors -> Fuse vectors
* Info -> Vectors [+50]    (look at first 50 keywords in that journal)  (now we can see the labels - most important keywords)
* Save the vector values to the Excel file [TopJournals_Keywords.xlsx]
* Info -> Vector [+50]
```
==============================================================================
22. Fusion of V4 and V21 (4027)
==============================================================================
Dimension: 4027
The lowest value:                         0.0000
The highest value:                        0.4151

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       150                      0.4151   sustainable
         2         2                      0.3635   #green_it
         3        30                      0.3526   information
         4        11                      0.3431   management
         5       147                      0.2814   development
         6        20                      0.2282   environmental
         7       109                      0.2229   performance
         8      1349                      0.2000   audit
         9      2604                      0.2000   governance
        10        36                      0.2000   framework
        11        14                      0.1981   adoption
        12       380                      0.1678   cloud
        13       377                      0.1678   compute
        14         8                      0.1659   organizational
        15        25                      0.1616   sustainability
        16        15                      0.1594   innovation
        17        54                      0.1593   energy
        18       117                      0.1472   manufacturing
        19       189                      0.1396   business
        20       195                      0.1394   case
        21       115                      0.1370   base
        22       185                      0.1360   community
        23        83                      0.1333   demand
        24       670                      0.1325   green_computing
        25       230                      0.1280   study
        26       738                      0.1259   culture
        27        62                      0.1188   consumption
        28         3                      0.1188   #green_ict
        29       271                      0.1166   software
        30        56                      0.1135   datum
        31       144                      0.1103   technology
        32        27                      0.1037   social
        33        87                      0.1037   energy_informatics
        34        99                      0.0996   model
        35       433                      0.0989   approach
        36       156                      0.0923   impact
        37       400                      0.0909   best
        38      2997                      0.0909   refined
        39       661                      0.0909   generic
        40        18                      0.0909   practice
        41      1212                      0.0909   saa
        42       265                      0.0909   improvement
        43       264                      0.0909   process
        44       347                      0.0812   ict
        45       143                      0.0800   evidence
        46       155                      0.0770   small
        47       154                      0.0770   enterprise
        48       148                      0.0770   medium
        49       965                      0.0769   g
        50       866                      0.0769   factory
```




## Repeat the above procedure for the following journals:

LECT NOTES COMPUT SC - 577 
SOC NETWORKS - 51 
COMPUT HUM BEHAV
PLOS ONE - 3339
SOC SCI MED
PHYSICA A - 212
PHYS REV E
SOC NETW ANAL MIN
SCIENTOMETRICS
AM J SOCIOL - 23 
J MATH SOCIOL
ANIM BEHAV - 1085
ACAD MANAGE J
