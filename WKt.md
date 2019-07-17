# How to 

We use Temporal quantities approach - Downloaded Python files from GitHub Nets ([more about it](https://github.com/bavla/SocNet/wiki/SetUp)) 

# Adding time to WK network

The commands are stored in the file MakeTimeWK.py.
Be sure that file is saved without BOM, and does not have [] (replace them). (!) Simplify the network: line values = 1.

And here I have a problem: 
I'm supposed to use a reduced WK network. As I understood, it should be WK_combinedVertices_hits_simplified. I called it WKhs.net (I also opened it in Pajek and saved without coordinates to make it taking less space). The info on this file: 
```
==============================================================================
Info on 2-Mode Network 1. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Green IT\WK\WKhs.net [2-Mode] (5957)
==============================================================================
Number of vertices (n): 5957
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 27044              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=4026
Density [2-Mode] = 0.00347868
Average Degree = 9.07973812
```
Then I took file Year.clu - I need it for the temporal analysis. It turned out that it could not be opened in Pajek as it contained a lot of errors (instead of the year smth else was written). I cleaned it and opened: it stores information on 332049 nodes. 
I opened DC.clu file, and it also has 332049 nodes:
```
==============================================================================
9. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Green IT\WK\DC.clu (332049)
==============================================================================
Dimension: 332049
The lowest value:  0
The highest value: 3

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
If binarized: 
```
==============================================================================
10. Binarized C9 [1-*] (332049)
==============================================================================
Dimension: 332049
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq          Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    320588          96.5484    320588   96.5484         1
         1     ***11461***    3.4516    332049  100.0000        36
 ----------------------------------------------------------------
       Sum    332049  100.0000
```
So, there are 11461 hits. Why do we have 1931 in hits WK file? Something is wrong with Year.clu and DC.clu files? 

## Using Biblioshiny R package

```
install.packages("bibliometrix", dependencies=TRUE)
library("bibliometrix")
biblioshiny()
```
It opens in the web browser. But the problem is that **savedrecs_green_ISandIT_together_phrasesTest6** file has 13311 lines (which are supposed to be hits), and it takes a lot of time and memory space to make the analysis. Finally, I got the following when I was creating co-occurences networks: 
```
Warning: Error in : cannot allocate vector of size 1.9 Gb
  120: isN0
  119: sparseDefault
  118: Matrix
  114: /
  112: normalizeSimilarity
  111: networkPlot
  110: thematicMap
  109: thematicEvolution
   96: func [C:\Users\User\Documents\R\win-library\3.5\bibliometrix\biblioshiny/server.R#1461]
   83: origRenderFunc
   82: output$TEPlot
    2: runApp
    1: biblioshiny
```


