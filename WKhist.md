## Calculate the frequencies of  keywords
* Read WK network   
* Network -> Info-> General   
```
==============================================================================
Info on 2-Mode Network 1. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\WK.net [2-Mode] (345695)
==============================================================================
Number of vertices (n): 345695
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                241745              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              33642              0
----------------------------------------------------------

2-Mode Network: Rows=332049, Cols=13646
```
* Create 1-mode network to obtain frequencies of keywords: 
  -   Network - > 2-Mode Network -> 2-Mode to 1-Mode -> Include Loops   
  -   Network - > 2-Mode Network -> 2-Mode to 1-Mode -> Columns
* Network -> Info -> General
```
==============================================================================
2. Network from COLS in affiliation network N1 (13646)
==============================================================================
Number of vertices (n): 13646
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0         592491
Number of lines with value#1              0         293781
----------------------------------------------------------
Total number of lines                     0         886272
----------------------------------------------------------
Number of loops                           0          13646
Number of multiple lines                  0              0
----------------------------------------------------------
```
* Network -> Vector -> Get loops   
* Save vector of loops (File -> Vector -> Save [WK_loopsK.clu] and examine in Excel (copy to Excel from Textpad) which vertices should be combined   
* Save Network of keywords (File -> Network -> Save [WK_1modeK_withLoops.net] that we will have the names of vertices (keywords). Copy the names of keywords in the left column in Excel beside the frequencies obtained in vector (previous step)   
* Obtained results (keyword (frequency)):   
  -   green_information_system (257) and green_is (441) has to be combined into green_is (look procedure below)
  -   green_information_technology (463) and green_it (971) has to be combined into green_ii (look procedure below)
  -   green_information_communication_technology (28), green_icts (3) and green_ict (207) has to be combined into green_ict   (in the WK network are also three phrases 'green_itis' and I'll not combine them with green_is) 
  -   information_system (689) and is (61) has to be combined into 'is'

## To combine the vertices with short and long names do the following:
* Transpose the network WK (Network -> 2-Mode Network -> Transpose 2-Mode
* Network -> Info 
```
==============================================================================
Info on 2-Mode Network 3. Transpose of N1 [2-Mode] (345695)
==============================================================================
Number of vertices (n): 345695
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                241745              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              33642              0
----------------------------------------------------------

2-Mode Network: Rows=13646, Cols=332049
```
* Inspect vertex ID's in the WK network (click on the magnifying glass at the Network section and write the vertex name):   
   -   green_information_system is vertex 22  
   -   green_is is vertex 102  
   -   Cluster - Create Empty Cluster
   -   Open Cluster - Click on the magnifying glass at Cluster section and click on 'Add new vertex'. Write the first number 22 and then 102.
   -  Cluster -> Make partition [dimention = number of  keywords  - 13646]
   -  Partition -> Info
```
==============================================================================
1. From cluster 1 (13646)
==============================================================================
Dimension: 13646
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     13644   99.9853     13644   99.9853         1
         1         2    0.0147     13646  100.0000        22
 ----------------------------------------------------------------
```
 -   Partition- > Create Constant Partition [dimension = 332049; constant = 0]   
 -   Put Constant partition (size 13646) From Cluster as 1st and Constant Partition (size 332049) - as 2nd
 -   Partitions -> Fuse partitions
 -   Info Partition
```
==============================================================================
3. Fusion of C1 and C2 (345695)
==============================================================================
Dimension: 345695
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     13644    3.9468     13644    3.9468 impression
         1         2    0.0006     13646    3.9474 green_information_system
         2    332049   96.0526    345695  100.0000 AKEMU_O(2016)53:846
 ----------------------------------------------------------------
```
 -   Partition -> Binarize partition [1]
```
==============================================================================
4. Binarized C3 [1] (345695)
==============================================================================
Dimension: 345695
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    345693   99.9994    345693   99.9994 impression
         1         2    0.0006    345695  100.0000 green_information_system
 ----------------------------------------------------------------
```
 -   Operations -> Network + Partition - > Shrink Network [Minimal number of lines between clusters: [1], Cluster that will not be shrunk: [0]
   - Network -> 2-Mode Network -> Transpose 2-Mode 
   - Network -> Info General
```
==============================================================================
Info on 2-Mode Network 4. Shrinking N3 according to C4 [1,0] (345694)
==============================================================================
Number of vertices (n): 345694
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1         241445              0
Number of lines with value#1             79              0
----------------------------------------------------------
Total number of lines                241524              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              33432              0
----------------------------------------------------------

2-Mode Network: Rows=13645, Cols=332049
```

______________________________________________________________________________________________   

* Select the  network of keywords x works (with one combined vertex = network obtained in the previous step)
* Inspect vertex ID's in the WK network (click on the magnifying glass at the Network section and write the vertex name):   
   -   green_information_commnunication_technology is vertex 2518  
   -   green_ict is vertex 1219 
   -   green_icts is vertex 3972    
   -   Cluster - Create Empty Cluster
   -   Open Cluster - Click on the magnifying glass at Cluster section and click on 'Add new vertex'. Write the first number 1219 and 3972.
   -  Cluster -> Make partition [dimention = number of  keywords  - 13645]
   -  Partition -> Info
```
==============================================================================
7. From cluster 2 (13645)
==============================================================================
Dimension: 13645
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     13642   99.9780     13642   99.9780         1
         1         3    0.0220     13645  100.0000      1219
 ----------------------------------------------------------------
 -   Partition- > Create Constant Partition [dimension = 332049; constant = 0]   (Or take such partiton generated in previous steps) 
 -   Put Constant partition (size 13645) From Cluster as 1st and Constant Partition (size 332049) - as 2nd
 -   Partitions -> Fuse partitions
 -   Info Partition
```
==============================================================================
8. Fusion of C7 and C2 (345694)
==============================================================================
Dimension: 345694
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     13642    3.9463     13642    3.9463 #green_information_system
         1         3    0.0009     13645    3.9471 green_ict
         2    332049   96.0529    345694  100.0000 AKEMU_O(2016)53:846
```
 -   Partition -> Binarize partition [1]
```
==============================================================================
10. Binarized C8 [1] (345694)
==============================================================================
Dimension: 345694
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    345691   99.9991    345691   99.9991 #green_information_system
         1         3    0.0009    345694  100.0000 green_ict
 ----------------------------------------------------------------
       Sum    345694  100.0000
```
 -   Operations -> Network + Partition - > Shrink Network [Minimal number of lines between clusters: [1], Cluster that will not be shrunk: [0]
   - Network -> Info General
```
==============================================================================
Info on 2-Mode Network 5. Shrinking N4 according to C10 [1,0] (345692)
==============================================================================
Number of vertices (n): 345692
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1         241371              0
Number of lines with value#1            106              0
----------------------------------------------------------
Total number of lines                241477              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              33388              0
----------------------------------------------------------

2-Mode Network: Rows=13643, Cols=332049
Density [2-Mode] = 0.00005330
Average Degree = 1.39706444
```

______________________________________________________________________________________________   

* Select the network of keywords x works (with one combined vertex = network obtained in the previous step)
* Inspect vertex ID's in the WK network (click on the magnifying glass at the Network section and write the vertex name):   
   -   green_information_technology is vertex 1467  
   -   green_it is vertex 336  
   -   Cluster - Create Empty Cluster
   -   Open Cluster - Click on the magnifying glass at Cluster section and click on 'Add new vertex'. Write the first number 1467 and 336
   -  Cluster -> Make partition [dimention = number of  keywords  - 13643]
   -  Partition -> Info
```
==============================================================================
12. From cluster 3 (13643)
==============================================================================
Dimension: 13643
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     13641   99.9853     13641   99.9853         1
         1         2    0.0147     13643  100.0000       336
 ----------------------------------------------------------------
```
 -   Partition- > Create Constant Partition [dimension = 332049; constant = 0]   (Or take such partiton generated in previous steps) 
 -   Put Constant partition (size 13645) From Cluster as 1st and Constant Partition (size 332049) - as 2nd
 -   Partitions -> Fuse partitions
 -   Info Partition
```
==============================================================================
13. Fusion of C12 and C2 (345692)
==============================================================================
Dimension: 345692
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     13641    3.9460     13641    3.9460 #green_ict
         1         2    0.0006     13643    3.9466 green_it
         2    332049   96.0534    345692  100.0000 AKEMU_O(2016)53:846
 ----------------------------------------------------------------
       Sum    345692  100.0000
```
 -   Partition -> Binarize partition [1]
```
==============================================================================
14. Binarized C13 [1] (345692)
==============================================================================
Dimension: 345692
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    345690   99.9994    345690   99.9994 #green_ict
         1         2    0.0006    345692  100.0000 green_it
 ----------------------------------------------------------------
       Sum    345692  100.0000
```
 -   Operations -> Network + Partition - > Shrink Network [Minimal number of lines between clusters: [1], Cluster that will not be shrunk: [0]
   - Network -> Info General
```
==============================================================================
Shrinking
==============================================================================
 Working...
 100.00% shrinking lines finished.    Time spent: 0:00:00
 100.00% shrinking vertices finished. Time spent: 0:00:00
 Time spent:  0:00:00

==============================================================================
Info on 2-Mode Network 6. Shrinking N5 according to C14 [1,0] (345691)
==============================================================================
Number of vertices (n): 345691
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1         240971              0
Number of lines with value#1            258              0
----------------------------------------------------------
Total number of lines                241229              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              33140              0
----------------------------------------------------------

2-Mode Network: Rows=13642, Cols=332049
```

* Network -> 2-Mode Networks -> Transpose 2-Mode
* Network -> Save Network [WK_combinedVertices.net]


