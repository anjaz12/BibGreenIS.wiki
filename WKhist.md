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
*
* Network -> Vector -> Get loops   
* Save vector of loops (File -> Vector -> Save [WK_loopsK.clu] and examine in Excel (copy to Excel from Textpad) which vertices should be combined   
* Save Network of keywords (File -> Network -> Save [WK_1modeK_withLoops.net] that we will have the names of vertices (keywords). Copy the names of keywords in the left column in Excel beside the frequencies obtained in vector (previous step)   
* Obtained results (keyword (frequency)):   
  -   green_information_system (256) and green_is (61) has to be combined into green_is (look procedure below)
  -   green_information_communication_technology (28), green_icts (3) and green_ict (205) has to be combined into green_ict   (in the WK network are also three phrases 'green_itis' and I'll not combine them with green_is) 
  -   information_system (689) and green_is (61) has to be combined into 'is'
* Inspect vertex ID's in the WK network (click on the magnifying glass at the Network section and write the vertex name):   
   -   green_information_system is vetex 332072   
   -   green_is is vertex 332346   
   -   green_information_communication_technologysystem is vertex 334567   
   -   green_ict is vertex 333269
   -   green_icts is vertex 336021   
* For each pair of vertices you would like to join, do the following:
   -   Cluster - Create Empty Cluster
   -   Click on the magnifying glass at Cluster section and click on 'Add new vertex. Write first number 332072 and then 332346.
   -   

_____________________________________________________   
* Rename vertices: 
information_technology (463) to "IT"
sustainable_information_system to "sustainable IS"  (NOTE: Think if this phrase should be divided into two parts.)

