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
* Save vector of loops (File -> Vector -> Save [WK_loopsK.clu] and examine in Excel which vertices should be combined   
*