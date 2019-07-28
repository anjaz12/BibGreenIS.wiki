# Keywords for journals _(Results corrected based on the networks without phrases)_

## JK 
* We are working with reduced networks WK_hits.net and WJ_hits.net
* Multiplication of the networks JW x WK = JK (journal * keywords. We have to multiply t(WJ_hits)*WK_hits  (t() means transpose).
* Network -> Save [JK_hits.net]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 21. Multiplying N20 * N12 [2-Mode] (4686)
==============================================================================
Number of vertices (n): 4686
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0          17043
Number of lines with value#1              0           2848
----------------------------------------------------------
Total number of lines                     0          19891
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=669, Cols=4017
Density [2-Mode] = 0.00740165
Average Degree = 8.48954332
```

## nJK (normalized)
* We are working with reduced networks WK_hits.net and WJ_hits.net
* Multiplication of the networks JW x WK = JK (journal * keywords. We have to multiply t(WJ_hits)*WK_combinedVertices_hits_Simplified  (t() means transpose).
* Info on networks
```
WJ_hits:                             Rows=1931, Cols=669
WK_combinedVertices_hits_Simplified: Rows=1931, Cols=4017
```
* Normalized both with norm2.mcr (choose number of rows = 1931 (= # of works))
 - Choose WJ_hits network AND Macro -> Play [Select: norm2.mcr] and [1931]
 - Choose WK_combinedVertices_hits_Simplified network AND Macro -> Play [Select: norm2.mcr] and [1931]
* Choose normalized Choose WJ_hits network AND  Network -> 2-Mode Networks -> Transpose 2-mode
* Choose Transposed normalizedWJs_hits - as 1stand normalizedWK_combinedVertices_hits_Simplified - as 2nd
* Networks- Multiply Networks
* Network -> Save [nJK_hits.net]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 25. Multiplying N23 * N24 [2-Mode] (4686)
==============================================================================
Number of vertices (n): 4686
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0          19891
----------------------------------------------------------
Total number of lines                     0          19891
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=669, Cols=4017
Density [2-Mode] = 0.00740165
Average Degree = 8.48954332
```
________________________________________________________________________________________________________________
# Analyze keywords in chosen journals  

## Check which journals has the largest number of published works
* Network -> Read -> WJ_hits.net
* Network -> Create Vector -> Centrality -> Degree -> Input
* Info -> Vector [+20] (look for the firs 50 jornals according to number of published works)
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      1932                    544.0000   *****
         2      2033                     48.0000   LECT NOTES COMPUT SC
         3      2047                     35.0000   IFIP ADV INF COMM TE
         4      2020                     29.0000   SUSTAIN COMPUT-INFOR
         5      2105                     23.0000   STUD SYST DECIS CONT
         6      1966                     21.0000   ADV INTELL SYST
         7      2022                     20.0000   COMM COM INF SC
         8      1985                     19.0000   ENVIRON MODELL SOFTW
         9      2048                     19.0000   FUTURE GENER COMP SY
        10      2042                     15.0000   COMPUTER
        11      1963                     15.0000   SUSTAINABILITY-BASEL
        12      2018                     12.0000   INFORMATION TECHNOLOGY PROF
        13      1986                     12.0000   PROCEDIA COMPUT SCI
        14      2341                     11.0000   CLUSTER COMPUT
        15      2138                     11.0000   J SUPERCOMPUT
        16      1971                     10.0000   INFORM SYST FRONT
        17      1959                     10.0000   J CLEAN PROD
        18      2010                      8.0000   ADV SCI LETT
        19      1968                      8.0000   COMPUT NETW
        20      1958                      8.0000   J STRATEGIC INF SYST
```


## Analysis of keywords in the journal LECT NOTES COMPUT SC [102] 
* (Select nJK_hits.net network) (non-normalized network JK_hits.net could be also used in analyses for comparison, but prefered is nJK_hits)
*  click on magnifying glass in Networks and search for LECT NOTES COMPUT SC -> it has ID number 102
* Partition -> Create Identity partition [669]   (669 = number of journals)
* Binarize Partition [102]
* Partition -> Info
```
==============================================================================
30. Binarized C29 [102] (669)
==============================================================================
Dimension: 669
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       668   99.8505       668   99.8505         1
         1         1    0.1495       669  100.0000       102
 ----------------------------------------------------------------
       Sum       669  100.0000
```
* Partition -> Create Constant Partition  [Dimension: 4017, Constant: 1] (as JK 2-Mode Network: Rows=669, Cols=4017)
* Select  binarized partition (669) as 1st and  constant partition (4017) as 2nd 
* Partitions -> Fuse partitions
* Partition -> Info
```
==============================================================================
38. Fusion of C36 and C37 (4686)
==============================================================================
Dimension: 4686
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       668   14.2552       668   14.2552 *****
         1         1    0.0213       669   14.2766 LECT NOTES COMPUT SC
         2      4017   85.7234      4686  100.0000 impression
 ----------------------------------------------------------------
       Sum      4686  100.0000
```
*  Select nJK_hits network
*  Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [1-*]
* ** The obtained network will be used later**
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 32. Extracting N31 according to C38 [1-*] (4018)
==============================================================================
Number of vertices (n): 4018
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0            310
----------------------------------------------------------
Total number of lines                     0            310
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1, Cols=4017
```

* Partition -> Info (check the obtained partition)
```
==============================================================================
39. Extracting from C38 vertices determined by C38 [1-*] (4018)
==============================================================================
Dimension: 4018
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         1    0.0249         1    0.0249 LECT NOTES COMPUT SC
         2      4017   99.9751      4018  100.0000 impression
 ----------------------------------------------------------------
```

* Network -> Create Vector -> Centrality ->  Weighted degree -> Input (to compute WEIGHTED indegree vector for network of LECT NOTES COMPUT SCL and its keywords)
* We need to Extract the Keywords part:
   - select Input WEIGHTED degree vector
   - select the previously obtained partition (1= journal, 2=keywords) 
   - Operations -> Vector+Partition -> Extract subvector [2]

* To get labels we need to 'complete' this with vector (that would have the same size as previous vector (4018 and not 4017)
* Vector -> Create Constant vector of 0 of set Journals (size of cluster that we search for): Constant vector [Dimension: 1, Constant: 0]
* Set the constant vector (of size 1) as 1st, and weighted degree network (size 4017) as 2nd
* Vectors -> Fuse vectors (New vector has size 4017)
* Info -> Vectors [+100]    (look at first 50 keywords in that journal)  (now we can see the labels - most important keywords) (Network Journal X keywords has to be selected (dim 1 x 4017))
* Save the vector values to the Excel file [TopJournals_Keywords.xlsx]
* Info -> Vector [+100]
```
==============================================================================
20. Fusion of V18 and V19 (4018)
==============================================================================
Dimension: 4018
The lowest value:                         0.0000
The highest value:                        2.4286

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        26                      2.4286   green
         2        53                      1.7801   energy
         3         7                      1.7369   information
         4        11                      1.6918   system
         5       103                      1.2553   technology
         6        50                      1.1138   computing
         7       380                      0.9072   compute
         8       371                      0.8925   cloud
         9       113                      0.7785   base
        10        19                      0.7581   environmental
        11        55                      0.6810   datum
        12         9                      0.6272   management
        13       156                      0.6082   service
        14       132                      0.5969   efficiency
        15       354                      0.5640   aware
        16       126                      0.5359   design
        17       745                      0.5103   research
        18        24                      0.4983   sustainability
        19       114                      0.4914   resource
        20        61                      0.4664   consumption
        21       107                      0.4516   performance
        22       268                      0.4483   application
        23       223                      0.4444   database
        24        82                      0.3825   informatics
        25       552                      0.3774   efficient
        26      1423                      0.3704   spatio
        27      1417                      0.3704   temporal
        28       227                      0.3473   analysis
        29       606                      0.3345   algorithm
        30       134                      0.3188   science
        31       264                      0.3150   software
        32       990                      0.2768   provision
        33       182                      0.2746   community
        34       622                      0.2722   center
        35       259                      0.2587   process
        36       360                      0.2500   method
        37      1434                      0.2500   formal
        38       137                      0.2371   optimization
        39       663                      0.2269   awareness
        40       186                      0.2133   business
        41        73                      0.2125   smart
        42      1541                      0.2000   importance
        43      2188                      0.2000   metaknowledge
        44       470                      0.1991   conservation
        45        75                      0.1937   power
        46       212                      0.1921   platform
        47       453                      0.1913   environment
        48       703                      0.1779   allocation
        49       163                      0.1778   orient
        50        83                      0.1736   fuzzy
```
* Save the nework of connected vertices (journal AND keywords inside journal):
- Network -> Create Partition -> Components -> Strong [Min size of component: 2]
- Partition -> Info
- Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [1]
- Network -> Save [nJK_LECT_NOTES_COMPUT_SC.net]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 3. Extracting N2 according to C6 [1-*] (311)
==============================================================================
Number of vertices (n): 311
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0            310
----------------------------------------------------------
Total number of lines                     0            310
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1, Cols=310
```
____________________________________________________________________________________________________
## Repeat the above procedure  for finding keywords in for the following journals (JOURNAL - ID Vertex):
* AND Save the obtained network of TheJournal x keywords  [nJK_journal_NAMEofTheJOURNAL.net]
* AND Save the vector values to the Excel file [TopJournals_Keywords.xlsx]

### Selected journals:
* INFORM SYST FRONT [40]
* FUTURE GENER COMP SY [117]
* ENVIRON MODELL SOFTW [54]
* J CLEAN PROD [28]
* IFIP ADV INF COMM TE [116]
* SUSTAIN COMPUT-INFOR [89]
* COMPUTER [111]
* STUD SYST DECIS CONT [174]


## Draw the obtained network of keywords inside journal
We would like to map keywords inside journal (to get the scope of the journal), so we decided that we will delete 8 the most frequent keywords (green, system, information, technology, energy, computing, environmental, management) from the obtained 1-mode network of keywords.
* Network -> Read [nJK_LECT_NOTES_COMPUT_SC.net]
* Network -> 2-Mode Networks -> 2-Mode to 1-Mode -> Include Loops
* Network -> 2-Mode Networks -> 2-Mode to 1-Mode -> Columns 
* Network -> Create Vector -> Get Loops (could be used to draw sizes of vertices)
* Network -> Create New Network -> Transform -> Remove Loops
* Network -> Save [nKK_LECT_NOTES_COMPUT_SC.net]
* To delete vertices (green, system, information, technology, energy, computing, environmental, management) do the following:
- Click on Magnifying glass in Networks and search for ID Number of vertices (e.g. green -> 9). The ID numbers of 8 selected keywords are: 9,3,1,32,16,15,7,2 **Note: if an 1-mode network of keywords (size 4017) constructed from  2-mode network Journal x Keywords (site 1x 4017) without deleting unconnected vertices will be used, then vertices would have the same ID numbers (25,10,6,102,52,49,18,8
) for all journals. In the next step the network could be reduced to a connected component.**
- Partition -> Create Identity partition [310]
- Partition -> Binaraze Partition [9,3,1,32,16,15,7,2]
- (If you would like to check that th right vertices would be deleted: Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [1] AND Draw -> Nerwork)
- Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [0]
- Operations -> Vector + Partition  -> Extract Subvector [1] (if we would like to have also subvector of loops)
* Analyze the obtained network, e.g. search for line islands:
- Network -> Create PArtition -> Islands -> Line Weights [Min size: 2, Max size:30]
- Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [1-*] 
- Network -> Create New Network -> Transform -> Sort Lines -> Line Values _> Asceding [MAke new network: Yes]
- Draw -> Network
* Network -> Save [nKK_LECT_NOTES_COMPUT_SC_rVert_LineIsland30.net]
 
# TF-IDF Index   
TD-IDF = term frequency-inverse document frequency. Basic definition/description could be found at http://tfidf.com/
## Files preparation (we will work with networks reduced to (original hits))
  ```WK_hits.net``` and ```WJ_hits.net```
* Network -> Read [WK_hits.net]
* Network -> Info -> General   
```
==============================================================================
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
```
* Network -> Create Partition -> Degree -> All
* Partition -> Info (All-degree partition shows no not-connected nodes. OK. Otherwise, notes with all-degree value 0 should be removed.)
```
==============================================================================
1. All Degree Partition of N1 (5948)
==============================================================================
Dimension: 5948
The lowest value:     1
The highest value: 1226

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      2105   35.3900      2105   35.3900 impression
         2       610   10.2555      2715   45.6456 LEHNHOFF_S(2016)58:1
         3       297    4.9933      3012   50.6389 SIERSZEC_K(2014)31:64
.......
```
* Network -> Read [WJ_hits.net]
* Network -> Info -> General
```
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
* Network -> Create Partition -> Degree -> All
* Partition -> Info (All-degree partition shows no not-connected nodes. OK. Otherwise, notes with all-degree value 0 should be removed.)
```
==============================================================================
2. All Degree Partition of N2 (2600)
==============================================================================
Dimension: 2600
The lowest value:    1
The highest value: 544

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      2318   89.1538      2318   89.1538 JENKIN_T(2011)21:17
         2       145    5.5769      2463   94.7308 DAVIDSON_E(2011):421
.......
```
* JK network (WJ_hits)T x WK_hits = JK (since WK_hits and WJ_hits, as shown above, are ok, we can just read the WJ_hits network prepared before.
* Network -> Read [JK_hits.net]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 5. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\Test_IS\Data_withouthModifiedPhrases\AB\NEWWW\Calculated networks\JK_hits.net [2-Mode] (4686)
==============================================================================
Number of vertices (n): 4686
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0          17043
Number of lines with value#1              0           2848
----------------------------------------------------------
Total number of lines                     0          19891
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
```
* Network -> Create Partition -> Degree -> All
* Partition -> Info (All-degree partition shows no not-connected nodes. OK. Otherwise, notes with all-degree value 0 should be removed.)
```
==============================================================================
5. All Degree Partition of N5 (4686)
==============================================================================
Dimension: 4686
The lowest value:     1
The highest value: 1721

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      2131   45.4759      2131   45.4759 impression
         2       624   13.3163      2755   58.7921 COMMUN ACM
......
```

## TF - term frequency 
 Measures how frequently a term occurs in a document. In our case, it means in how many times a word appears in the selected journal.

* Calculate:   
   (1.)  # of times keyword k appears in JOUR   
   (2.) Total # of (all) keywords K in JOUR    
   (3.) Divide  TF(keyword, JOUR) = (1.) / (2.)   

**FIRST, we selected LECT NOTES COMPUT SC journal**

**(1.)**
* Networks section -> Click on magnifying glass -> [LECT NOTES COMPUT SC
] --> 102 (the selected journal has ID number 102)

* Partition -> Create identity partition [669  =  Number of journals] 
* Partition -> Binarize Partition [102]
* Partition -> Info
```
==============================================================================
7. Binarized C6 [102] (669)
==============================================================================
Dimension: 669
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       668   99.8505       668   99.8505         1
         1         1    0.1495       669  100.0000       102
 ----------------------------------------------------------------
       Sum       669  100.0000
```
* Partition -> Constant partiton: 4017 with 1 (as JK_hits 2-Mode Network: Rows=669, Cols=4017)
* Selcect binarized partiton on 669 vertices as 1st and constant partition on 4017 vertices as 2nd
* Partitions -> Fuse patitions
* Partition -> Info
```
==============================================================================
9. Fusion of C7 and C8 (4686)
==============================================================================
Dimension: 4686
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       668   14.2552       668   14.2552 *****
         1         1    0.0213       669   14.2766 LECT NOTES COMPUT SC
         2      4017   85.7234      4686  100.0000 impression
 ----------------------------------------------------------------
       Sum      4686  100.0000
```
* Select ```JK_hits``` network
* Select JK network 
* Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [1-*]
* Network -> Info -> General
```
==============================================================================
Info on 2-Mode Network 6. Extracting N5 according to C9 [1-*] (4018)
==============================================================================
Number of vertices (n): 4018
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0            227
Number of lines with value#1              0             83
----------------------------------------------------------
Total number of lines                     0            310
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1, Cols=4017
```
* Network -> Save ```LECT_NOTES_COMPUT_SC_keywords.net```

* Network -> 2-Mode Networks -> Partition into 2 Modes
* Network -> Create Vector -> Centrality -> Weighted Degree -> Input
* Operations -> Vector + Partition -> Extract Subvector [2] _(vector will be used later)_

**(2.)**
* Select ```LECT_NOTES_COMPUT_SC_keywords.net``` network
* Network -> Create Partition -> Degree -> Input
* Network -> Info -> General
```
==============================================================================
12. Input Degree Partition of N6 (4018)
==============================================================================
Dimension: 4018
The lowest value:    0
The highest value: 310

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      3707   92.2598      3707   92.2598 impression
         1       310    7.7153      4017   99.9751 information
       310         1    0.0249      4018  100.0000 LECT NOTES COMPUT SC
 ----------------------------------------------------------------
       Sum      4018  100.0000

```
* Vector -> Create Constant Vector [Dimension: 4017, Constant: 310] (4017 is the total number of keywords in JK_hits network, 310 is the number of different keywords in LECT NOTES COMPUT SC journal.)
* Choose: Weighted Indegree vector (on 4017 vertices) as 1st and  Constant Vector (created in the previous step) as 2nd
* Vectors -> Divide (First/Second) = TF index
* Vectors -> Info [+50]
* (We can change the lebel of the vector: File -> Vector -> Change Label [TF-LECT NOTES COMPUT SC])
```
==============================================================================
4. TF-LECT NOTES COMPUT SC (4017)
==============================================================================
Dimension: 4017
The lowest value:                         0.0000
The highest value:                        0.1032

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        25                      0.1032   green
         2         6                      0.0710   information
         3        52                      0.0677   energy
         4        10                      0.0645   system
         5       102                      0.0548   technology
         6        49                      0.0452   computing
         7       379                      0.0355   compute
         8        54                      0.0323   datum
         9       370                      0.0323   cloud
        10       112                      0.0290   base
        11        18                      0.0290   environmental
        12         8                      0.0290   management
        13       125                      0.0258   design
        14       131                      0.0258   efficiency
        15        60                      0.0226   consumption
        16       106                      0.0226   performance
        17        23                      0.0226   sustainability
        18       353                      0.0226   aware
        19       155                      0.0226   service
        20       267                      0.0194   application
        21       113                      0.0161   resource
        22       226                      0.0161   analysis
        23       744                      0.0161   research
        24       133                      0.0161   science
        25       621                      0.0129   center
        26       605                      0.0129   algorithm
        27        72                      0.0129   smart
        28       551                      0.0129   efficient
        29       136                      0.0129   optimization
        30       263                      0.0129   software
        31       258                      0.0129   process
        32       989                      0.0097   provision
        33       469                      0.0097   conservation
        34       452                      0.0097   environment
        35       222                      0.0097   database
        36       211                      0.0097   platform
        37       185                      0.0097   business
        38       181                      0.0097   community
        39      1422                      0.0097   spatio
        40      1416                      0.0097   temporal
        41       702                      0.0097   allocation
        42       662                      0.0097   awareness
        43        81                      0.0097   informatics
        44        74                      0.0097   power
        45        15                      0.0065   theory
        46       124                      0.0065   engineering
        47      1969                      0.0065   cluster
        48       244                      0.0065   level
        49       489                      0.0065   source
        50       121                      0.0065   control
```



##  IDF - Inverse Document Frequency
* Calculate:
   (1.)  # of JOURNALS   
   (2.)  # of journals with keyword k in it    
   (3.)  log of divide (1.) / (2.)   

**(1.)**
* Network -> Read ```JK_hits.net```
* Network -> Info -> General  ---> we have 669 journals
```==============================================================================
Info on 2-Mode Network 5. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\Test_IS\Data_withouthModifiedPhrases\AB\NEWWW\Calculated networks\JK_hits.net [2-Mode] (4686)
==============================================================================
Number of vertices (n): 4686
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0          17043
Number of lines with value#1              0           2848
----------------------------------------------------------
Total number of lines                     0          19891
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
```

**(2.) ** 
* Network -> Create Vector -> Centrality -> Degree -> Input
* Network -> 2-Mode Networks -> Partition into 2 Modes
* Partition -> Info
```
==============================================================================
15. 2-Mode partition of N5 (4686)
==============================================================================
Dimension: 4686
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1       669   14.2766       669   14.2766 *****
         2      4017   85.7234      4686  100.0000 impression
 ----------------------------------------------------------------
       Sum      4686  100.0000
```
* Operations -> Vector + Partition -> Extract Subvector [2] 
* Vector -> Info [+50]
```
==============================================================================
6. Extracting from V5 vertices determined by C15 [2] (4017)
==============================================================================
Dimension: 4017
The lowest value:                         1.0000
The highest value:                      430.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        25                    430.0000   green
         2         6                    372.0000   information
         3        10                    344.0000   system
         4        52                    264.0000   energy
         5       102                    257.0000   technology
         6        49                    225.0000   computing
         7        18                    201.0000   environmental
         8         8                    193.0000   management
         9        54                    157.0000   datum
        10        96                    153.0000   model
        11       112                    137.0000   base
        12       370                    132.0000   cloud
        13        74                    132.0000   power
        14       106                    129.0000   performance
        15        23                    129.0000   sustainability
        16       379                    126.0000   compute
        17       331                    116.0000   communication
        18       131                    113.0000   efficiency
        19        59                    111.0000   network
        20       452                    109.0000   environment
        21       147                    107.0000   sustainable
        22       113                    102.0000   resource
        23        60                    101.0000   consumption
        24       270                    100.0000   use
        25       263                     91.0000   software
        26       226                     90.0000   analysis
        27       144                     89.0000   development
        28       551                     88.0000   efficient
        29       621                     86.0000   center
        30       605                     81.0000   algorithm
--------------------------------------------------------
```
* Vector -> Create Constant Vector [Dimension: 4017, Constant: 669] (4017 is the total number of keywords in JK_hits network,  is the number of journals.)
* Choose: Constant Vector of number of journals (created in the previous step) and Indegree vector (on 4017 vertices) of number of journals with keywords as 2nd
* Vectors -> Divide (First/Second) 
* Vector -> Transform -> Ln  (natural logarithm of the previous vector)
* (We can change the label of the vector: File -> Vector -> Change Label [IDF-LECT NOTES COMPUT SC])
* Select TF-LECT NOTES COMPUT SC vectir as 1st and IDF-LECT NOTES COMPUT SC as 2nd
* Vectors -> Multiply (First*Second) --> we got TF-IDF index
* Vector -> Save [TF-IDF_LECT NOTES COMPUT.vec]
* Select network o 4017 vertices (keywords), that the labels will be shown when serching the info of vector. (Select 2-Mode network ```LECT NOTES COMPUT_keywords.net``` and partition into 2-Modes. Then: Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [2])
* Vector -> Info [50]
```
==============================================================================
10. Product of V4 and V9 (4017)
==============================================================================
Dimension: 4017
The lowest value:                         0.0000
The highest value:                        0.0630

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        52                      0.0630   energy
         2       379                      0.0592   compute
         3       125                      0.0558   design
         4       102                      0.0525   technology
         5       370                      0.0524   cloud
         6      1422                      0.0523   spatio
         7       133                      0.0512   science
         8       353                      0.0507   aware
         9        49                      0.0492   computing
        10       155                      0.0485   service
        11      1416                      0.0474   temporal
        12        54                      0.0468   datum
        13       112                      0.0460   base
        14       131                      0.0459   efficiency
        15        25                      0.0456   green
        16       267                      0.0445   application
        17        10                      0.0429   system
        18       744                      0.0428   research
        19        60                      0.0427   consumption
        20         6                      0.0417   information
        21       181                      0.0398   community
        22       106                      0.0372   performance
        23        23                      0.0372   sustainability
        24       989                      0.0368   provision
        25         8                      0.0361   management
        26       211                      0.0350   platform
        27        18                      0.0349   environmental
        28        72                      0.0345   smart
        29       469                      0.0340   conservation
        30       258                      0.0335   process
        31       662                      0.0326   awareness
        32       226                      0.0324   analysis
        33      2738                      0.0316   evolutionary
        34       269                      0.0316   app
        35       222                      0.0311   database
        36       136                      0.0309   optimization
        37      1694                      0.0304   petri
        38      2775                      0.0304   secure
        39      2451                      0.0304   stochastic
        40        81                      0.0304   informatics
        41       113                      0.0303   resource
        42       185                      0.0294   business
        43      1697                      0.0286   net
        44      2329                      0.0286   centre
        45       605                      0.0272   algorithm
        46       489                      0.0271   source
        47       702                      0.0268   allocation
        48       621                      0.0265   center
        49       551                      0.0262   efficient
        50       345                      0.0259   experience
```

____________________________________________________________________________________________________
## Repeat the above procedure  for finding keywords in for the following journals (JOURNAL - ID Vertex):
* AND Save the obtained vector of TF-IDF index  [TF-IDF_JOURNAL NAME.vec]
* AND Save the vector values to the Excel file [TF-IDF_TopJournals_keywords.xlsx]

### Selected journals:
* INFORM SYST FRONT [40]
* FUTURE GENER COMP SY [117]
* ENVIRON MODELL SOFTW [54]
* J CLEAN PROD [28]
* IFIP ADV INF COMM TE [116]
* SUSTAIN COMPUT-INFOR [89]
* COMPUTER [111]
* STUD SYST DECIS CONT [174]
