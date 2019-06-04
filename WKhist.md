## Calculate the frequencies of  keywords
* Read WK network   
* Network -> Info-> General   
```
==============================================================================
Info on 2-Mode Network 1. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\Data\Pajek datasets\WK.net [2-Mode] (345693)
==============================================================================
Number of vertices (n): 345693
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                241694              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              33605              0
----------------------------------------------------------

2-Mode Network: Rows=332049, Cols=13644
Density [2-Mode] = 0.00005335
Average Degree = 1.39831585
```
* Create 1-mode network to obtain frequencies of keywords: 
  -   Network - > 2-Mode Network -> 2-Mode to 1-Mode -> Include Loops   
  -   Network - > 2-Mode Network -> 2-Mode to 1-Mode -> Columns
* Network -> Info -> General
```==============================================================================
2. Network from COLS in affiliation network N1 (13644)
==============================================================================
Number of vertices (n): 13644
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0         592461
Number of lines with value#1              0         293458
----------------------------------------------------------
Total number of lines                     0         885919
----------------------------------------------------------
Number of loops                           0          13644
Number of multiple lines                  0              0
----------------------------------------------------------
```
* Network -> Vector -> Get loops   
* Save vector of loops (File -> Vector -> Save [WK_loopsK.clu] and examine in Excel (copy to Excel from Textpad) which vertices should be combined   
* Save Network of keywords (File -> Network -> Save [WK_1modeK_withLoops.net] that we will have the names of vertices (keywords). Copy the names of keywords in the left column in Excel beside the frequencies obtained in vector (previous step)   
* Obtained results (keyword (frequency)):   
  -   green_information_system (256) and green_is (61) has to be combined into green_is (look procedure below)
  -   green_information_communication_technology (28), green_icts (3) and green_ict (205) has to be combined into green_ict   (in the WK network are also three phrases 'green_itis' and I'll not combine them with green_is) 
  -   information_system (689) and green_is (61) has to be combined into 'is'

## To combine the vertices with short and long names do the following:
* Transpose the network (Network -> 2-Mode Network -> Transpose 2-Mode
* Network -> Info 
```
==============================================================================
Info on 2-Mode Network 4. Transpose of N1 [2-Mode] (345693)
==============================================================================
Number of vertices (n): 345693
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                241694              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              33605              0
----------------------------------------------------------
2-Mode Network: Rows=13644, Cols=332049
```
* Inspect vertex ID's in the WK network (click on the magnifying glass at the Network section and write the vertex name):   
   -   green_information_system is vertex 58  
   -   green_is is vertex 297  
   -   Cluster - Create Empty Cluster
   -   Open Cluster - Click on the magnifying glass at Cluster section and click on 'Add new vertex'. Write the first number 332072 and then 332346.
   -  Cluster -> Make partition [dimention = number of  keywords  - 13644]
   -  Partition -> Info
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     13642   99.9853     13642   99.9853         1
         1         2    0.0147     13644  100.0000        23
 -------------------------------
```
 -   Partition- > Create Constant Partition [dimension = 332049; constant = 0]   
 -   Put Constant partition (size 13644) From Cluster as 1st and Constant Partition (size 332049) - as 2nd
 -   Partitions -> Fuse partitions
 -   Info Partition
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     13642    3.9463     13642    3.9463 impression
         1         2    0.0006     13644    3.9469 green_information_system
         2    332049   96.0531    345693  100.0000 AKEMU_O(2016)53:846
 ----------------------------------------------------------------
```
 -   Partition -> Binarize partition [1]
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    345691   99.9994    345691   99.9994 impression
         1         2    0.0006    345693  100.0000 green_information_system
 ----------------------------------------------------------------
```
 -   Operations -> Network + Partition - > Shrink Network [Minimal number of lines between clusters: [1], Cluster that will not be shrunk: [0]
   - Network -> 2-Mode Network -> Transpose 2-Mode 
   - Network -> Info General
```
==============================================================================
Info on 2-Mode Network 6. Transpose of N5 [2-Mode] (345692)
==============================================================================
Number of vertices (n): 345692
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1         241561              0
Number of lines with value#1             39              0
----------------------------------------------------------
Total number of lines                241600              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              33511              0
----------------------------------------------------------

2-Mode Network: Rows=332049, Cols=13643
```

______________________________________________________________________________________________   

* Select the untransposed network of keywords x works (with one combined vertex)
* Inspect vertex ID's in the WK network (click on the magnifying glass at the Network section and write the vertex name):   
   -   green_information_commnunication_technology is vertex 2517   
   -   green_ict is vertex 1219 
   -   green_icts is vertex 3971    
   -   Cluster - Create Empty Cluster
   -   Open Cluster - Click on the magnifying glass at Cluster section and click on 'Add new vertex'. Write the first number 2517, then 1219 and  3971.
   -  Cluster -> Make partition [dimention = number of  keywords  - 13643]
   -  Partition -> Info
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     13640   99.9780     13640   99.9780         1
         1         3    0.0220     13643  100.0000      1219
 -------------------------------
```
 -   Partition- > Create Constant Partition [dimension = 332049; constant = 0]   
 -   Put Constant partition (size 13643) From Cluster as 1st and Constant Partition (size 332049) - as 2nd
 -   Partitions -> Fuse partitions
 -   Info Partition
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     13640    3.9457     13640    3.9457 #green_information_system
         1         3    0.0009     13643    3.9466 green_ict
         2    332049   96.0534    345692  100.0000 AKEMU_O(2016)53:846
 ----------------------------------------------------------------
```
 -   Partition -> Binarize partition [1]
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    345689   99.9991    345689   99.9991 #green_information_system
         1         3    0.0009    345692  100.0000 green_ict
 ----------------------------------------------------------------
```
 -   Operations -> Network + Partition - > Shrink Network [Minimal number of lines between clusters: [1], Cluster that will not be shrunk: [0]
   - Network -> 2-Mode Network -> Transpose 2-Mode 
   - Network -> Info General
```
==============================================================================
Info on 2-Mode Network 7. Shrinking N5 according to C14 [1,0] (345690)
==============================================================================
Number of vertices (n): 345690
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1         241487              0
Number of lines with value#1             66              0
----------------------------------------------------------
Total number of lines                241553              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              33467              0
----------------------------------------------------------

2-Mode Network: Rows=13641, Cols=332049
```
* Network -> 2-Mode Network -> Transpose 2-Mode
* Network -> Info -> General   
```
==============================================================================
Info on 2-Mode Network 8. Transpose of N7 [2-Mode] (345690)
==============================================================================
Number of vertices (n): 345690
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1         241487              0
Number of lines with value#1             66              0
----------------------------------------------------------
Total number of lines                241553              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              33467              0
----------------------------------------------------------

2-Mode Network: Rows=332049, Cols=13641
```
* Network -> Save Network [WK_combinedVertices1.net]

_____________________________________________________   
* Rename vertices: 
information_technology (463) to "IT"
sustainable_information_system to "sustainable IS"  (NOTE: Think if this phrase should be divided into two parts.)

