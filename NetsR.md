## Reduce networks to hits 
### WK
* File -> Network - Read  WK_combinedVerices.net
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
* Partition -> Create Constant Partition [Dimensionr: 13642 (number of keywords), Constant: 5]
* Select DC partition as first, Constant Partition (size: 13642) as second
* Partitions -> Fuse Partitions
* Partitions -> Info -> General
```
==============================================================================
21. Fusion of C20 and C19 (345691)
==============================================================================
Dimension: 345691
The lowest value:  0
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    320588   92.7383    320588   92.7383 AKEMU_O(2016)53:846
         1      1499    0.4336    322087   93.1719 WATSON_R(2010)34:23
         2      9530    2.7568    331617   95.9287 AMASYALI_K(2018)81:1192
         3       432    0.1250    332049   96.0537 DAVIDSON_E(2011):421
         5     13642    3.9463    345691  100.0000 #green_it
 ----------------------------------------------------------------
```
* We need clusters 1, 3 (hits = obtained original from WoS withouth citing articles) and 5 - keywords
* Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Selected clusters: 1, 3 ,5]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 12. Extracting N7 according to C21 [1,3,5] (15573)
==============================================================================
Number of vertices (n): 15573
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

2-Mode Network: Rows=1931, Cols=13642
```
* Network -> 2-Mode networks -> Partition into 2 modes
* Partition -> Info
```
==============================================================================
23. 2-Mode partition of N12 (15573)
==============================================================================
Dimension: 15573
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      1931   12.3997      1931   12.3997 DAVIDSON_E(2011):421
         2     13642   87.6003     15573  100.0000 #green_it
 ----------------------------------------------------------------
       Sum     15573  100.0000
```
* To delete the keywords which are not in hits, do the following:
   -   Partition -> Binarise partition [1]
   -   Partiton -> Info
```
==============================================================================
24. Binarized C23 [1] (15573)
==============================================================================
Dimension: 15573
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     13642   87.6003     13642   87.6003 #green_it
         1      1931   12.3997     15573  100.0000 DAVIDSON_E(2011):421
```
   -   Network -> Create Partition -> Degree -> Indegree
   -   Partition -> Binarize [1-*]
   -   Select on the two binarized partition as first and second partition
   -   Partitions - > Max of 2 partitions (First, Second)
   -   Partition -> Info
``` 
==============================================================================
27. Max of C24 and C26 (15573)
==============================================================================
Dimension: 15573
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      9616   61.7479      9616   61.7479 loa
         1      5957   38.2521     15573  100.0000 DAVIDSON_E(2011):421
 ----------------------------------------------------------------
       Sum     15573  100.0000
```
   -    Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Selected clusters: 1]
   -  Info -> Network -> General
```
==============================================================================
Info on 2-Mode Network 13. Extracting N12 according to C27 [1] (5957)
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
* Network -> Save [WK_combinedVertices_hits.net]


### WJ
* File -> Network - Read  WJ.net
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 24. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\WJ.net [2-Mode] (358855)
==============================================================================
Number of vertices (n): 358855
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                335993              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines               3534              0
----------------------------------------------------------

2-Mode Network: Rows=332049, Cols=26806
```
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
* Partition -> Create Constant Partition [Dimensionr: 26806 (number of keywords), Constant: 5]
* Select DC partition as first, Constant Partition (size: 13642) as second
* Partitions -> Fuse Partitions
* Partitions -> Info -> General
```
==============================================================================
38. Fusion of C37 and C36 (358855)
==============================================================================
Dimension: 358855
The lowest value:  0
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    320588   89.3364    320588   89.3364 AKEMU_O(2016)53:846
         1      1499    0.4177    322087   89.7541 WATSON_R(2010)34:23
         2      9530    2.6557    331617   92.4097 AMASYALI_K(2018)81:1192
         3       432    0.1204    332049   92.5301 DAVIDSON_E(2011):421
         5     26806    7.4699    358855  100.0000 *****
 ----------------------------------------------------------------
```
* We need clusters 1, 3 (hits = obtained original from WoS withouth citing articles) and 5 - journals
* Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Selected clusters: 1, 3 ,5] [New Network: Yes]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 25. Extracting N24 according to C38 [1,3,5] (28737)
==============================================================================
Number of vertices (n): 28737
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  2995              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines               1012              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=26806
```
* Network -> 2-Mode networks -> Partition into 2 modes
* Partition -> Info
```
==============================================================================
40. 2-Mode partition of N25 (28737)
==============================================================================
Dimension: 28737
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      1931    6.7196      1931    6.7196 DAVIDSON_E(2011):421
         2     26806   93.2804     28737  100.0000 *****
 ----------------------------------------------------------------
```
* To delete the journals which are not connected to hits, do the following:
   -   Partition -> Binarise partition [1]
   -   Partiton -> Info
```
==============================================================================
41. Binarized C40 [1] (28737)
==============================================================================
Dimension: 28737
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     26806   93.2804     26806   93.2804 *****
         1      1931    6.7196     28737  100.0000 DAVIDSON_E(2011):421
```

   *   Network -> Create Partition -> Degree -> Indegree
   -   Partition -> Binarize [1-*]
   -   Select on the two binarized partition as first and second partition
   -   Partitions - > Max of 2 partitions (First, Second)
   -   Partition -> Info
``` 
==============================================================================
45. Max of C44 and C41 (28737)
==============================================================================
Dimension: 28737
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     26137   90.9524     26137   90.9524 J MANAGE STUD
         1      2600    9.0476     28737  100.0000 DAVIDSON_E(2011):421
```
   -    Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Selected clusters: 1]
   -  Info -> Network -> General
```
==============================================================================
Info on 2-Mode Network 27. Extracting N25 according to C45 [1-*] (2600)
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
* Network -> Save [WJ_hits.net]





### WA
* File -> Network - Read  WA.net
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 28. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\WA.net [2-Mode] (480404)
==============================================================================
Number of vertices (n): 480404
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                372313              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines               8304              0
----------------------------------------------------------

2-Mode Network: Rows=332049, Cols=148355
```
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
* Partition -> Create Constant Partition [Dimension: 148355 (number of authors), Constant: 5]
* Select DC partition as first, Constant Partition (size: 13642) as second
* Partitions -> Fuse Partitions
* Partitions -> Info -> General
```
==============================================================================
48. Fusion of C37 and C47 (480404)
==============================================================================
Dimension: 480404
The lowest value:  0
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    320588   66.7330    320588   66.7330 AKEMU_O(2016)53:846
         1      1499    0.3120    322087   67.0450 WATSON_R(2010)34:23
         2      9530    1.9837    331617   69.0288 AMASYALI_K(2018)81:1192
         3       432    0.0899    332049   69.1187 DAVIDSON_E(2011):421
         5    148355   30.8813    480404  100.0000 CARBERRY_E
 ----------------------------------------------------------------
```
* We need clusters 1, 3 (hits = obtained original from WoS withouth citing articles) and 5 - journals
* Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [New Network: Yes] [Selected clusters: 1, 3 ,5]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 29. Extracting N28 according to C48 [1,3,5] (150286)
==============================================================================
Number of vertices (n): 150286
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  8776              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines               2589              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=148355
```
* Network -> 2-Mode networks -> Partition into 2 modes
* Partition -> Info
```
==============================================================================
50. 2-Mode partition of N29 (150286)
==============================================================================
Dimension: 150286
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      1931    1.2849      1931    1.2849 DAVIDSON_E(2011):421
         2    148355   98.7151    150286  100.0000 CARBERRY_E
 ----------------------------------------------------------------
```
* To delete the journals which are not connected to hits, do the following:
   1.   Partition -> Binarise partition [1]
   2.   Partiton -> Info
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    148355   98.7151    148355   98.7151 CARBERRY_E
         1      1931    1.2849    150286  100.0000 DAVIDSON_E(2011):421
```

   3.   Network -> Create Partition -> Degree -> Indegree
   4.   Partition -> Binarize [1-*]
   5.   Select on the two binarized partition as first and second partition
   6.   Partitions - > Max of 2 partitions (First, Second)
   7.   Partition -> Info
``` 
==============================================================================
54. Max of C53 and C51 (150286)
==============================================================================
Dimension: 150286
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    144013   95.8260    144013   95.8260 AKEMU_O
         1      6273    4.1740    150286  100.0000 DAVIDSON_E(2011):421
```
   8.    Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Create new network: yes] [Selected clusters: 1]
   9.  Info -> Network -> General
```
==============================================================================
Info on 2-Mode Network 30. Extracting N29 according to C54 [1-*] (6273)
==============================================================================
Number of vertices (n): 6273
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  8776              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines               2589              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=4342
```
   10. Network -> Save [WA_hits.net]


### Cite

* File -> Network - Read  Cite.net
* Network -> Info -> General
```
==============================================================================
31. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\Cite.net (332049)
==============================================================================
Number of vertices (n): 332049
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                530198              0
----------------------------------------------------------
Number of loops                          32              0
Number of multiple lines               2490              0
----------------------------------------------------------
```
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
   -    Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [New network: yes] [Selected clusters: 1, 3 ]
   -  Info -> Network -> General
```
==============================================================================
32. Extracting N31 according to C37 [1,3] (1931)
==============================================================================
Number of vertices (n): 1931
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  1987              0
----------------------------------------------------------
Number of loops                          13              0
Number of multiple lines                  4              0
----------------------------------------------------------
```
* Network -> Save [Cite_hits.net]