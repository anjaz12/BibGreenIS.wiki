## Reduce networks to hits  (_Results corrected based on the networks without phrases_)
### WK
* File -> Network - Read  [WK.net]
* Network -> Info -> General 
```
==============================================================================
Info on 2-Mode Network 1. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\Test_IS\Data_withouthModifiedPhrases\AB\WK.net [2-Mode] (345682)
==============================================================================
Number of vertices (n): 345682
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                247491              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              34588              0
----------------------------------------------------------

2-Mode Network: Rows=332047, Cols=13635

Density [2-Mode] = 0.00005466
Average Degree = 1.43189984

```
* Network -> Transform -> Remove -> Multiple Lines -> SIngle Line
* File -> Partition -> Read DC.clu
* Partition -> Info [1,0]
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    320586   96.5484    320586   96.5484         1
         1      1499    0.4514    322085   96.9998       133
         2      9530    2.8701    331615   99.8699       222
         3       432    0.1301    332047  100.0000        36
 ----------------------------------------------------------------
       Sum    332047  100.0000
```
* Partition -> Create Constant Partition [Dimensionr: 13642 (number of keywords), Constant: 5]
* Select DC partition as first, Constant Partition (size: 13642) as second
* Partitions -> Fuse Partitions
* Partitions -> Info -> General
```
==============================================================================
3. Fusion of C2 and C1 (345682)
==============================================================================
Dimension: 345682
The lowest value:  0
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    320586   92.7401    320586   92.7401         1
         1      1499    0.4336    322085   93.1738       133
         2      9530    2.7569    331615   95.9307       222
         3       432    0.1250    332047   96.0556        36
         5     13635    3.9444    345682  100.0000    332048
 ----------------------------------------------------------------
       Sum    345682  100.0000
 ----------------------------------------------------------------
```
* We need clusters 1, 3 (hits = obtained original from WoS withouth citing articles) and 5 - keywords
* Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Create New Network: Yes] [Selected clusters: 1, 3 ,5]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 32. Extracting N31 according to C3 [1,3,5] (15566)
==============================================================================
Number of vertices (n): 15566
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 28895              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=13635
```
* Network -> 2-Mode networks -> Partition into 2 modes
* Partition -> Info
```
==============================================================================
29. 2-Mode partition of N32 (15566)
==============================================================================
Dimension: 15566
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      1931   12.4052      1931   12.4052 DAVIDSON_E(2011):421
         2     13635   87.5948     15566  100.0000 impression
 ----------------------------------------------------------------
       Sum     15566  100.0000
```
* To delete the keywords which are not in hits, do the following:
   -   Partition -> Binarise partition [1]
   -   Partiton -> Info
```
==============================================================================
30. Binarized C29 [1] (15566)
==============================================================================
Dimension: 15566
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     13635   87.5948     13635   87.5948 impression
         1      1931   12.4052     15566  100.0000 DAVIDSON_E(2011):421
 ----------------------------------------------------------------
       Sum     15566  100.0000
```
   -   Network -> Create Partition -> Degree -> Indegree
   -   Partition -> Binarize [1-*]
   -   Select one of the two binarized partition as first and the other one as second partition
   -   Partitions - > Max of 2 partitions (First, Second)
   -   Partition -> Info
``` 
==============================================================================
34. Max of C32 and C30 (15566)
==============================================================================
Dimension: 15566
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      9618   61.7885      9618   61.7885      5947
         1      5948   38.2115     15566  100.0000         1
 ----------------------------------------------------------------
       Sum     15566  100.0000

```
   -    Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Selected clusters: 1]
   -  Info -> Network -> General
```
==============================================================================
Info on 2-Mode Network 34. Extracting N32 according to C34 [1] (5948)
==============================================================================
Number of vertices (n): 5948
Number of vertices (n): 5948
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 28895              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=4017
Density [2-Mode] = 0.00372511
Average Degree = 9.71587088
```
* Network -> Save [WK_hits.net]


### WJ
* File -> Network - Read  WJ.net
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 1. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\Test_IS\Data_withouthModifiedPhrases\AB\WJ.net [2-Mode] (358853)
==============================================================================
Number of vertices (n): 358853
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                335991              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines               3534              0
----------------------------------------------------------

2-Mode Network: Rows=332047, Cols=26806
```
* File -> Partition -> Read DC.clu
* Partition -> Info
```
==============================================================================
1. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\Test_IS\Data_withouthModifiedPhrases\AB\DC.clu (332047)
==============================================================================
Dimension: 332047
The lowest value:  0
The highest value: 3

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    320586   96.5484    320586   96.5484         1
         1      1499    0.4514    322085   96.9998       133
         2      9530    2.8701    331615   99.8699       222
         3       432    0.1301    332047  100.0000        36
 ----------------------------------------------------------------
       Sum    332047  100.0000
```
* Partition -> Create Constant Partition [Dimensionr: 26806 (number of journals), Constant: 5]
* Select DC partition as first, Constant Partition (size: 26806) as second
* Partitions -> Fuse Partitions
* Partitions -> Info -> General
```
==============================================================================
3. Fusion of C1 and C2 (358853)
==============================================================================
Dimension: 358853
The lowest value:  0
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    320586   89.3363    320586   89.3363 AKEMU_O(2016)53:846
         1      1499    0.4177    322085   89.7540 WATSON_R(2010)34:23
         2      9530    2.6557    331615   92.4097 AMASYALI_K(2018)81:1192
         3       432    0.1204    332047   92.5301 DAVIDSON_E(2011):421
         5     26806    7.4699    358853  100.0000 *****
 ----------------------------------------------------------------
       Sum    358853  100.0000
```
* We need clusters 1, 3 (hits = obtained original from WoS withouth citing articles) and 5 - journals
* Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Create New Network: Yes] [Selected clusters: 1, 3 ,5] 
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 2. Extracting N1 according to C3 [1,3,5] (28737)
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
5. 2-Mode partition of N2 (28737)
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
       Sum     28737  100.0000
```
* To delete the journals which are not connected to hits, do the following:
   -   Partition -> Binarise partition [1]
   -   Partiton -> Info
```
==============================================================================
6. Binarized C5 [1] (28737)
==============================================================================
Dimension: 28737
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     26806   93.2804     26806   93.2804 *****
         1      1931    6.7196     28737  100.0000 DAVIDSON_E(2011):421
 ----------------------------------------------------------------
       Sum     28737  100.0000
```

   *   Network -> Create Partition -> Degree -> Indegree
   -   Partition -> Binarize [1-*]
   -   Select on the two binarized partition as first and second partition
   -   Partitions - > Max of 2 partitions (First, Second)
   -   Partition -> Info
``` 
==============================================================================
9. Max of C8 and C6 (28737)
==============================================================================
Dimension: 28737
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     26137   90.9524     26137   90.9524 J MANAGE STUD
         1      2600    9.0476     28737  100.0000 DAVIDSON_E(2011):421
 ----------------------------------------------------------------
       Sum     28737  100.0000
```
   -    Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Selected clusters: 1]
* Network -> Create New Network -> Transform -> Remove -> Multiple LInes -> Single Line
* Info -> Network -> General
```
==============================================================================
Info on 2-Mode Network 4. Simplification (Single Line) of N3 (2600)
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
* Network -> Save [WJ_hits.net]





### WA
* File -> Network - Read  WA.net
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 5. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\Test_IS\Data_withouthModifiedPhrases\AB\WA.net [2-Mode] (480395)
==============================================================================
Number of vertices (n): 480395
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                372311              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines               8304              0
----------------------------------------------------------

2-Mode Network: Rows=332047, Cols=148348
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
* Partition -> Create Constant Partition [Dimension: 148348 (number of authors), Constant: 5]
* Select DC partition as first, Constant Partition (size: 148355) as second
* Partitions -> Fuse Partitions
* Partitions -> Info -> General
```
==============================================================================
12. Fusion of C1 and C11 (480395)
==============================================================================
Dimension: 480395
The lowest value:  0
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    320586   66.7338    320586   66.7338 AKEMU_O(2016)53:846
         1      1499    0.3120    322085   67.0459 WATSON_R(2010)34:23
         2      9530    1.9838    331615   69.0297 AMASYALI_K(2018)81:1192
         3       432    0.0899    332047   69.1196 DAVIDSON_E(2011):421
         5    148348   30.8804    480395  100.0000 CARBERRY_E
 ----------------------------------------------------------------
```
* We need clusters 1, 3 (hits = obtained original from WoS withouth citing articles) and 5 - journals
* Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [New Network: Yes] [Selected clusters: 1, 3 ,5]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 6. Extracting N5 according to C12 [1,3,5] (150279)
==============================================================================
Number of vertices (n): 150279
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  8776              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines               2589              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=148348
```
* Network -> Create Network -> Remove -> Mulitple Lines -> Single Line
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 7. Simplification (Single Line) of N6 (150279)
==============================================================================
Number of vertices (n): 150279
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  6187              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=148348
```
* Network -> 2-Mode networks -> Partition into 2 modes
* Partition -> Info
```
==============================================================================
14. 2-Mode partition of N7 (150279)
==============================================================================
Dimension: 150279
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      1931    1.2849      1931    1.2849 DAVIDSON_E(2011):421
         2    148348   98.7151    150279  100.0000 CARBERRY_E
 ----------------------------------------------------------------
       Sum    150279  100.0000
```
* To delete the journals which are not connected to hits, do the following:
   1.   Partition -> Binarise partition [1]
   2.   Partiton -> Info
```
==============================================================================
17. Binarized C14 [1] (150279)
==============================================================================
Dimension: 150279
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    148348   98.7151    148348   98.7151 CARBERRY_E
         1      1931    1.2849    150279  100.0000 DAVIDSON_E(2011):421
 ----------------------------------------------------------------
       Sum    150279  100.0000
```

   3.   Network -> Create Partition -> Degree -> Indegree
   4.   Partition -> Binarize [1-*]
   5.   Select on the two binarized partition as first and second partition
   6.   Partitions - > Max of 2 partitions (First, Second)
   7.   Partition -> Info
``` 
==============================================================================
18. Max of C16 and C17 (150279)
==============================================================================
Dimension: 150279
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    144006   95.8258    144006   95.8258 AKEMU_O
         1      6273    4.1742    150279  100.0000 DAVIDSON_E(2011):421
 ----------------------------------------------------------------
       Sum    150279  100.0000
```
   8.    Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Create new network: yes] [Selected clusters: 1]
   9.  Info -> Network -> General
```
==============================================================================
Info on 2-Mode Network 8. Extracting N7 according to C18 [1] (6273)
==============================================================================
Number of vertices (n): 6273
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  6187              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=4342
```
   10. Network -> Save [WA_hits.net]


### Cite

* File -> Network - Read  Cite.net
* Network -> Info -> General
```
==============================================================================
9. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\Test_IS\Data_withouthModifiedPhrases\AB\Cite.net (332047)
==============================================================================
Number of vertices (n): 332047
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                530198              0
----------------------------------------------------------
Number of loops                          32              0
Number of multiple lines               2490              0
----------------------------------------------------------

Density [loops allowed] = 0.00000481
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
10. Extracting N9 according to C1 [1,3] (1931)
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

Density [loops allowed] = 0.00053288
```
* Network -> Create New Network -> Transform -> Remove -> Loops [New Network: Yes]
* Network -> Create New Network -> Transform -> Remove -> Multiple Lines -> Single Line [New Network: Yes]
* Network -> Save [Cite_hits.net]