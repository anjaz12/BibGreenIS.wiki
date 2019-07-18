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

