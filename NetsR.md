## Reduce networks (without terminal vertices) = hits + citing articles
### WK
* File -> Network - Read  [WK_combinedVertices_withoutLoopsMultipleLines.net]
* Network -> Info -> General 
```

==============================================================================
Info on 2-Mode Network 5. Simplification (Single Line) of N3 (345691)
==============================================================================
Number of vertices (n): 345691
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                208087              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=332049, Cols=13642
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
* Partition -> Create Constant Partition [Dimensionr: 13642 (number of keywords), Constant: 5]
* Select DC partition as first, Constant Partition (size: 13642) as second
* Partitions -> Fuse Partitions
* Partitions -> Info -> General
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    320588   92.7383    320588   92.7383 AKEMU_O(2016)53:846
         1      1499    0.4336    322087   93.1719 WATSON_R(2010)34:23
         2      9530    2.7568    331617   95.9287 AMASYALI_K(2018)81:1192
         3       432    0.1250    332049   96.0537 DAVIDSON_E(2011):421
         5     13642    3.9463    345691  100.0000 #green_it
 ----------------------------------------------------------------
       Sum    345691  100.0000
```
* We need clusters 1, 3 (hits = obtained original from WoS withouth citing articles), 2 (=citing articles) and 5 - keywords
* Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Create New Network: Yes] [Selected clusters: 1, 2,3 ,5]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 6. Extracting N5 according to C5 [1,2,3,5] (25103)
==============================================================================
Number of vertices (n): 25103
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                208087              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=11461, Cols=13642
```
* Network -> 2-Mode networks -> Partition into 2 modes
* Partition -> Info
```
==============================================================================
7. 2-Mode partition of N6 (25103)
==============================================================================
Dimension: 25103
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     11461   45.6559     11461   45.6559 DAVIDSON_E(2011):421
         2     13642   54.3441     25103  100.0000 #green_it
 ----------------------------------------------------------------
       Sum     25103  100.0000
```
* Each keywords has indegree at least one, so there is no need to delete keywords with indegreee 0.

* Network -> Save [WK_combinedVertices_r.net]

### WJ
* File -> Network - Read  WJ.net
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 10. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\Test_IS\Calculated Networks\WJ_withoutMultipleLines.net [2-Mode] (358855)
==============================================================================
Number of vertices (n): 358855
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                332459              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=332049, Cols=26806
```
* File -> Partition -> Read DC.clu
* Partition -> Info
```
==============================================================================
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    320588   96.5484    320588   96.5484         1
         1      1499    0.4514    322087   96.9998       133
         2      9530    2.8701    331617   99.8699       222
         3       432    0.1301    332049  100.0000        36
 ----------------------------------------------------------------
       Sum    332049  100.0000
```
* Partition -> Create Constant Partition [Dimension: 26806 (number of journals), Constant: 5]
* Select DC partition as first, Constant Partition (size: 26806) as second
* Partitions -> Fuse Partitions
* Partitions -> Info -> General
```
==============================================================================
13. Fusion of C3 and C12 (358855)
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
       Sum    358855  100.0000
```
* We need clusters 1, 3 (hits = obtained original from WoS withouth citing articles), 2 (citing articles) and 5 - journals
* Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Create New Network: Yes] [Selected clusters: 1, 3 ,5] 
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 11. Extracting N10 according to C13 [1,2,3,5] (38267)
==============================================================================
Number of vertices (n): 38267
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 11871              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=11461, Cols=26806
```
* Network -> 2-Mode networks -> Partition into 2 modes
* Partition -> Info
```
==============================================================================
15. 2-Mode partition of N11 (38267)
==============================================================================
Dimension: 38267
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     11461   29.9501     11461   29.9501 DAVIDSON_E(2011):421
         2     26806   70.0499     38267  100.0000 *****
 ----------------------------------------------------------------
       Sum     38267  100.0000
```
* To delete the journals which are not connected to reduced works, do the following:
   -   (Select previous partition into 2-modes)
   -   Partition -> Binarise partition [1]
   -   Partiton -> Info
```
==============================================================================
16. Binarized C15 [1] (38267)
==============================================================================
Dimension: 38267
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     26806   70.0499     26806   70.0499 *****
         1     11461   29.9501     38267  100.0000 DAVIDSON_E(2011):421
 ----------------------------------------------------------------
       Sum     38267  100.0000
```

   *   Network -> Create Partition -> Degree -> Indegree
   -   Partition -> Binarize [1-*]
   -   Partition -> Info
```
==============================================================================
18. Binarized C17 [1-*] (38267)
==============================================================================
Dimension: 38267
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     35772   93.4800     35772   93.4800 DAVIDSON_E(2011):421
         1      2495    6.5200     38267  100.0000 *****
 ----------------------------------------------------------------
```
   -   Select on of the two binarized partition as first and second partition
   -   Partitions - > Max of 2 partitions (First, Second)
   -   Partition -> Info
``` 
==============================================================================
19. Max of C18 and C16 (38267)
==============================================================================
Dimension: 38267
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     24311   63.5299     24311   63.5299 J MANAGE STUD
         1     13956   36.4701     38267  100.0000 DAVIDSON_E(2011):421
 ----------------------------------------------------------------
       Sum     38267  100.0000
```
   -    Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Selected clusters: 1]
   -  Info -> Network -> General
```
==============================================================================
Info on 2-Mode Network 12. Extracting N11 according to C19 [1] (13956)
==============================================================================
Number of vertices (n): 13956
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 11871              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=11461, Cols=2495
```
* Network -> Save [WJ_r.net]





### WA
* File -> Network - Read  WA_withouthMultipleLines.net
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 15. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\Test_IS\Calculated Networks\WA_withoutMultipleLines.net [2-Mode] (480404)
==============================================================================
Number of vertices (n): 480404
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                364009              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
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
* Select DC partition as first, Constant Partition (size: 148355) as second
* Partitions -> Fuse Partitions
* Partitions -> Info -> General
```
==============================================================================
22. Fusion of C3 and C21 (480404)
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
       Sum    480404  100.0000
```
* We need clusters 1, 3 (hits = obtained original from WoS withouth citing articles), 2 (citing articles) and 5 - journals
* Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [New Network: Yes] [Selected clusters: 1, 3 ,5]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 16. Extracting N15 according to C22 [1,2,3,5] (159816)
==============================================================================
Number of vertices (n): 159816
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 43421              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=11461, Cols=148355
```
* Network -> 2-Mode networks -> Partition into 2 modes
* Partition -> Info
```
==============================================================================
24. 2-Mode partition of N16 (159816)
==============================================================================
Dimension: 159816
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     11461    7.1714     11461    7.1714 DAVIDSON_E(2011):421
         2    148355   92.8286    159816  100.0000 CARBERRY_E
 ----------------------------------------------------------------
       Sum    159816  100.0000
```
* To delete the journals which are not connected to hits, do the following:
   1.   Partition -> Binarise partition [1]
   2.   Partiton -> Info
```
==============================================================================
25. Binarized C24 [1] (159816)
==============================================================================
Dimension: 159816
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    148355   92.8286    148355   92.8286 CARBERRY_E
         1     11461    7.1714    159816  100.0000 DAVIDSON_E(2011):421
 ----------------------------------------------------------------
       Sum    159816  100.0000
```

   3.   Network -> Create Partition -> Degree -> Indegree
   4.   Partition -> Binarize [1-*]
   5.   Select on the two binarized partition as first and second partition
   6.   Partitions - > Max of 2 partitions (First, Second)
   7.   Partition -> Info
``` 
==============================================================================
28. Max of C27 and C25 (159816)
==============================================================================
Dimension: 159816
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    126131   78.9226    126131   78.9226 AKEMU_O
         1     33685   21.0774    159816  100.0000 DAVIDSON_E(2011):421
 ----------------------------------------------------------------
       Sum    159816  100.0000
```
   8.    Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [Create new network: yes] [Selected clusters: 1]
   9.  Info -> Network -> General
```
==============================================================================
Info on 2-Mode Network 17. Extracting N16 according to C28 [1] (33685)
==============================================================================
Number of vertices (n): 33685
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 43421              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=11461, Cols=22224
```
   10. Network -> Save [WA_r.net]


### Cite

* File -> Network - Read  Cite_withouthMultipleLinesAndLoops.net
* Network -> Info -> General
```
==============================================================================
21. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\Test_IS\Calculated Networks\Cite_withouthMultipleLinesAndLoops.net (332049)
==============================================================================
Number of vertices (n): 332049
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                527679              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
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
   -    Operations -> Network + Partition -> Extract Network -> SubNetwork  Induced by Union of Selected Clusters [New network: yes] [Selected clusters: 1, 2, 3 ]
   -  Info -> Network -> General
```
==============================================================================
22. Extracting N21 according to C3 [1,2,3] (11461)
==============================================================================
Number of vertices (n): 11461
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 27446              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
```
* Network -> Save [Cite_r.net]