# Keywords for journals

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
* Network -> Save [JK_hits.net]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 6. Multiplying N5 * N4 [2-Mode] (4695)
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
# Analyze keywords in chosen journals

## SUSTAIN COMPUT-INFOR  [89]
* Cluster -> Create Empty Cluster 
 - Click on magnifing glass in Cluster and Click Add Vertex [89]
* Cluster -> Make Partiton [669  = (number of journals (=rows) in JW_hits.net)]
* Partition -> Info
```
==============================================================================
6. From cluster 2 (669)
==============================================================================
Dimension: 669
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       668   99.8505       668   99.8505         1
         1         1    0.1495       669  100.0000        89
 ----------------------------------------------------------------
       Sum       669  100.0000
```
* Partition -> Create Constant Partition  [Dimension: 4026, Constant: 1] (as JK 2-Mode Network: Rows=669, Cols=4026)
* Select constant partition (4026) as 1st and  partition obtained from cluster (669) as 2nd
* Partitions -> Fuse partitions
* Partition -> Info
```
==============================================================================
14. Fusion of C6 and C12 (4695)
==============================================================================
Dimension: 4695
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       668   14.2279       668   14.2279 *****
         1         1    0.0213       669   14.2492 SUSTAIN COMPUT-INFOR
         2      4026   85.7508      4695  100.0000 #green_it
 ----------------------------------------------------------------
       Sum      4695  100.0000
```
*  Select JK_hits network
*  Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [1-*]
* ** The obtained network will be used later**
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 10. Extracting N8 according to C14 [1-*] (4027)
==============================================================================
Number of vertices (n): 4027
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0            188
----------------------------------------------------------
Total number of lines                     0            188
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1, Cols=4026
Density [2-Mode] = 0.04669647
Average Degree = 0.09336975
```

* Partition -> Info (check the obtained partition)
```
==============================================================================
16. Extracting from C14 vertices determined by C14 [1-*] (4027)
==============================================================================
Dimension: 4027
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         1    0.0248         1    0.0248 SUSTAIN COMPUT-INFOR
         2      4026   99.9752      4027  100.0000 #green_it
 ----------------------------------------------------------------
```

* Network -> Create Vector -> Centrality ->  Weighted degree -> Input (to compute WEIGHTED indegree vector for network of SUSTAIN COMPUT-INFOR and keywords)
* We need to Extract the Keywords part:
- select Input WEIGHTED degree vector
- select the previously obtained partition (1= journal, 2=keywords) 
- Operations -> Vector+Partition -> Extract subvector [2]
____________________________________
CORRECT THIS   
To get labels we need to complete this with vector:
Constant vector of 0 of set J (size of cluster that we search for)
Constant vector
Extracted vector
Fuse vectors

Vector - Info - we can see the labels (most important keywords for certain island)
__________________________________


## J CLEAN PROD  [89]

* Identity parttion [669]
* Binarize Partition [28]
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
____________________________________
To get labels we need to complete this with vector:
Constant vector of 0 of set J (size of cluster that we search for)


Constant vector [1, 0]
Extracted vector
Fuse vectors

Vector - Info - we can see the labels (most important keywords for certain island)

_______________________________________________________________________________________________________
## Selected journals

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
