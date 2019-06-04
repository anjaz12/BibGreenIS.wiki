## Reduce networks to hits 
* File -> Network - Read  WK_combinedVerices1.net
* File -> Partition -> Read DC.clu
* Partition -> Info
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    320588   96.5484    320588   96.5484         1
         1      1499    0.4514    322087   96.9998       133
         2      9530    2.8701    331617   99.8699       222
         3       432    0.1301    332049  100.0000        36
```
* Partition -> Create Constant Partition [Dimensionr: 13641 (number of keywords), Constant: 5]
* Select DC partition as first, Constant Partition (size: 13641) as second
* Partitions -> Fuse Partitions
* Partitions -> Info -> General
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    320588   92.7386    320588   92.7386 AKEMU_O(2016)53:846
         1      1499    0.4336    322087   93.1722 WATSON_R(2010)34:23
         2      9530    2.7568    331617   95.9290 AMASYALI_K(2018)81:1192
         3       432    0.1250    332049   96.0540 DAVIDSON_E(2011):421
         5     13641    3.9460    345690  100.0000 #green_ict
 ----------------------------------------------------------------
```
* We need clusters 1, 3 (hits = obtained original from WoS withouth citing articles) and 5 - keywords
* Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Selected clusters: 1, 3 ,5]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 13. Extracting N8 according to C21 [1,3,5] (15572)
==============================================================================
Number of vertices (n): 15572
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          40071              0
Number of lines with value#1             65              0
----------------------------------------------------------
Total number of lines                 40136              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              13092              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=13641
```
* Network -> Save [WK_combinedVertices1_hits1.net]

