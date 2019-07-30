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
We take clusters 1,3 (look [here](https://github.com/anjaz12/BibGreenIS/wiki/NetsHits) for details):
```
==============================================================================
12. Binarized C9 [1,3] (332049)
==============================================================================
Dimension: 332049
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    330118   99.4185    330118   99.4185         1
         1      1931    0.5815    332049  100.0000        36
 ----------------------------------------------------------------
       Sum    332049  100.0000
```
Then we create reduced Year.clu:
```
==============================================================================
13. Extracting from C8 vertices determined by C12 [1-*] (1931)
==============================================================================
Dimension: 1931
The lowest value:  1970
The highest value: 2019

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
      1970         1    0.0518         1    0.0518       713
      1974         1    0.0518         2    0.1036       712
      1977         1    0.0518         3    0.1554       711
      1978         1    0.0518         4    0.2071       710
      1982         1    0.0518         5    0.2589       709
      1983         1    0.0518         6    0.3107       708
      1984         1    0.0518         7    0.3625       707
      1989         5    0.2589        12    0.6214       127
      1990         2    0.1036        14    0.7250       701
      1991         5    0.2589        19    0.9839       696
      1992         6    0.3107        25    1.2947       690
      1993         6    0.3107        31    1.6054       684
      1994         6    0.3107        37    1.9161       660
      1995        14    0.7250        51    2.6411       545
      1996         9    0.4661        60    3.1072       658
      1997        14    0.7250        74    3.8322       644
      1998        12    0.6214        86    4.4537       538
      1999        14    0.7250       100    5.1787       582
      2000         4    0.2071       104    5.3858       380
      2001        24    1.2429       128    6.6287       397
      2002         9    0.4661       137    7.0948       434
      2003        17    0.8804       154    7.9751       461
      2004        17    0.8804       171    8.8555       126
      2005        14    0.7250       185    9.5805        45
      2006        15    0.7768       200   10.3573       173
      2007        15    0.7768       215   11.1341       410
      2008        42    2.1750       257   13.3092        39
      2009        72    3.7286       329   17.0378        22
      2010        73    3.7804       402   20.8182         4
      2011       129    6.6805       531   27.4987         1
      2012       147    7.6126       678   35.1113        27
      2013       205   10.6163       883   45.7276         3
      2014       194   10.0466      1077   55.7742        24
      2015       219   11.3413      1296   67.1155         7
      2016       221   11.4448      1517   78.5603        10
      2017       213   11.0306      1730   89.5909        15
      2018       161    8.3376      1891   97.9285        12
      2019        40    2.0715      1931  100.0000         5
 ----------------------------------------------------------------
       Sum      **1931**  100.0000
```
# New networks -- without phrases 

`WK_hits+.net` from BibGreenIS/Networks_withoutPhrases/Calculated networks/
```
==============================================================================
Info on 2-Mode Network 1. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Green IT\WK\WK_hits+.net [2-Mode] (5948)
==============================================================================
Number of vertices (n): 5948
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 28877              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1931, Cols=4017
Density [2-Mode] = 0.00372279
Average Degree = 9.70981843
```
`Year+.clu`from BibGreenIS/Networks_withoutPhrases/WoS networks and data/Year.clu
```
==============================================================================
3. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Green IT\WK\DC+.clu (332047)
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
 
`DC.clu` from  BibGreenIS/Networks_withoutPhrases/WoS networks and data/DC.clu    

We got `Year_red.clu`   


