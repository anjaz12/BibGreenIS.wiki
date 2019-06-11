# Main Path (with Cite_hits.net)
* Read Network [CIte_hits.net]
* Network -> Info -> General
```
==============================================================================
22. C:\Users\anjaz\Documents\Članki\GreenIS_maj2019\Data_WoS_29maj2019\Data_Green_ISandIT_combined\DataCorrected_6junij2019\PajekNetworksNew\Test_IS\Calculated Networks\Cite_hits.net (1931)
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
```
* Network -> Create New Network -> Transform -> Remove -> Muliple Lines -> SingleLine [Create New Network: Yes] 
* Network -> Create New Network -> Transform -> Remove -> Loops -> Muliple Lines [Create New Network: Yes] 
* Save the obtained main path
* Network -> Create Partition -> Degree ->Input
* Partition -> Info
```
==============================================================================
23. Input Degree Partition of N24 (1931)
==============================================================================
Dimension: 1931
The lowest value:    0
The highest value: 112

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1454   75.2978      1454   75.2978 CARBERRY_E(2019)58:1083
         1       220   11.3931      1674   86.6908 DINEVA_A(2019)12:en12061049
         2        91    4.7126      1765   91.4034 AL-JARRA_O(2015)2:87
         3        47    2.4340      1812   93.8374 ANTHONY_B(2018)17:347
         4        27    1.3982      1839   95.2356 DAVIDSON_E(2011):421
         5        17    0.8804      1856   96.1160 RADU_L(2016)8:su8080731
         6         7    0.3625      1863   96.4785 WATSON_R(2010)9:1
         7        12    0.6214      1875   97.0999 AININ_S(2016)50:1929
         8         8    0.4143      1883   97.5142 AKMAN_I(2015)49:477
         9         7    0.3625      1890   97.8767 GHOLAMI_R(2016)17:521
        10         4    0.2071      1894   98.0839 HILTY_L(2015)310:3
        11         5    0.2589      1899   98.3428 HUANG_A(2009)49:114
        12         1    0.0518      1900   98.3946 PITT_L(2011)20:27
        13         1    0.0518      1901   98.4464 DENG_Q(2015)7:16737
        14         5    0.2589      1906   98.7053 RYOO_S(2013)15:799
        15         3    0.1554      1909   98.8607 RUTH_S(2009)13:74
        16         2    0.1036      1911   98.9643 LOOCK_C(2013)37:1313
        17         3    0.1554      1914   99.1196 CAI_S(2013)146:491
        18         2    0.1036      1916   99.2232 SEIDEL_S(2013)37:1275
        21         2    0.1036      1918   99.3268 BENGTSSO_F(2011)20:96
        22         1    0.0518      1919   99.3786 MOLLA_A(2014)27:129
        24         1    0.0518      1920   99.4303 ENOKIDO_T(2011)58:2097
        26         2    0.1036      1922   99.5339 MOLLA_A(2012)52:92
        31         1    0.0518      1923   99.5857 NAUMANN_S(2011)1:294
        34         1    0.0518      1924   99.6375 BELOGLAZ_A(2012)24:1397
        40         1    0.0518      1925   99.6893 GHOLAMI_R(2013)50:431
        42         1    0.0518      1926   99.7411 BUTLER_T(2011)20:6
        45         2    0.1036      1928   99.8446 DAO_V(2011)20:63
        57         1    0.0518      1929   99.8964 BELOGLAZ_A(2012)28:755
        83         1    0.0518      1930   99.9482 JENKIN_T(2011)21:17
       112         1    0.0518      1931  100.0000 WATSON_R(2010)34:23
 ----------------------------------------------------------------
```
* Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [1-*]
* FIle -> Network -> Change Label [CIteB_hits]  (Cite boundary net)
* Explore cicles:
* Network -> Create Partition -> Components -> Strong [2] (we get 2 components)
* Partition -> Canonical Partition -> With Decreasing Frequencies
* Partition -> Info
```
==============================================================================
26. Canonized [Decreasing frequencies] C25 (477)
==============================================================================
Dimension: 477
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       473   99.1614       473   99.1614 DAVIDSON_E(2011):421
         1         2    0.4193       475   99.5807 USLANDER_T(2011)359:651
         2         2    0.4193       477  100.0000 DUPMEIER_C(2006)21:1528
 ----------------------------------------------------------------
```
* Operations -> Network + Partition -> Extract -> SubNetwork Induced by Union of Selected Clusters [1-*]
* Operations -> Network + Partition -> Transform -> Remove Lines -> Between Clusters
* Draw -> Network
* Select CIteB_hits Network
* Partiton -> Acyclic Network -> Transform -> Preprint Transformation
* Partiton -> Acyclic Network -> Create Weighted Network + Vector -> Traversal Weights -> Normalization of Weights -> Normalize - Flow
* Partiton -> Acyclic Network -> Create Weighted Network + Vector -> Traversal Weights -> Search Path Count (SPC)
* Partiton -> Acyclic Network -> Create (Sub)Network -> Main Paths -> Global Search -> Standard
* Run the R code to obtain titles (https://github.com/anjaz12/BibGreenIS/wiki/Rcode)
* Network -> Info -> General
```
==============================================================================
30. Standard Global Main Path of N29 (10)
==============================================================================
Number of vertices (n): 10
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              9              0
----------------------------------------------------------
Total number of lines                     9              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
```
* Network -> Save [mainPath_CiteHits_SPC.net] (saved the obtained main path)
* Result:
```
WATSON_R(2010)34:23	2010
MOLLA_A(2012)52:92	2012
RYOO_S(2013)15:799	2013
BOSE_R(2011)20:38	2011
HERNANDE_A(2018)20:49	2018
GHOLAMI_R(2016)17:521	2016
SARKIS_J(2013)15:695	2013
RUTH_S(2009)13:74	2009
RYBNYTSK_O(2018)27:68	2018
NISHANT_R(2017)18:542	2017
```

* Run the R code to obtain titles (https://github.com/anjaz12/BibGreenIS/wiki/Rcode)
```
setwd("C:/Users/anjaz/Documents/Članki/GreenIS_maj2019/Data_WoS_29maj2019/Data_Green_ISandIT_combined/DataCorrected_6junij2019/PajekNetworksNew/Test_IS/Calculated Networks")
T <- read.csv('titles.csv',sep=";",colClasses="character")
T$code <- 1
d <- description(netFile = 'mainPath_CiteHits_SPC.net', csvFile = 'titles_mainPath_CiteHits_SP.csv', T = T)
```
* Results:
```
                                                                                                                               title              journal year code
1              information_system AND ENVIRONMENTALLY SUSTAINABLE DEVELOPMENT: ENERGY INFORMATICS AND NEW DIRECTIONS FOR THE IS COMMUNITY            MIS QUART 2010    1
2                                                            ORGANIZATIONAL GREEN MOTIVATIONS FOR information_technology: EMPIRICAL STUDY J COMPUT INFORM SYST 2012    1
3                                       Green practices-IS alignment and environmental performance: The mediating effects of coordination    INFORM SYST FRONT 2013    1
4   Integrative framework for assessing firms' potential to undertake green_iT initiatives via virtualization - A theoretical perspective J STRATEGIC INF SYST 2011    1
5                                                                   Exploring the Factors to green_IT Adoption of SMEs in the Philippines  J CASES INF TECHNOL 2018    1
6                                                      information_system Solutions for Environmental Sustainability: How Can We Do More?     J ASSOC INF SYST 2016    1
7                                 green_information_system & technologies - this generation and beyond: Introduction to the special issue    INFORM SYST FRONT 2013    1
8                                                                                          green_IT - More Than a Three Percent Solution? IEEE INTERNET COMPUT 2009    1
9                                                                                        Decision support for optimizing waste management         J DECIS SYST 2018    1
10                                                                      Do Shareholders Value Green information_technology Announcements?     J ASSOC INF SYST 2017    1
```


# Main Path (with Cite.net)
* Run the same procedure as above
* Save the obtained main path
* Run the R code to obtain titles (https://github.com/anjaz12/BibGreenIS/wiki/Rcode)
```
setwd("C:/Users/anjaz/Documents/Članki/GreenIS_maj2019/Data_WoS_29maj2019/Data_Green_ISandIT_combined/DataCorrected_6junij2019/PajekNetworksNew/Test_IS/Calculated Networks")
T <- read.csv('titles.csv',sep=";",colClasses="character")
T$code <- 1
d <- description(netFile = 'mainPath_SPC.net', csvFile = 'titles_Cite_mainPath.csv', T = T)
```
```
...
41                                                                                                                                <NA>                 <NA> 2001 <NA>
42                                                                                                                                <NA>                 <NA> 1989 <NA>
43                                                 A new global biome reconstruction and data-model comparison for the Middle Pliocene GLOBAL ECOL BIOGEOGR 2008    1
44                                                                  Pliocene three-dimensional global ocean temperature reconstruction            CLIM PAST 2009    1
45                                           Greatly Expanded Tropical Warm Pool and Weakened Hadley Circulation in the Early Pliocene              SCIENCE 2009    1
46                                                                               Sensitivity of Pliocene ice sheets to orbital forcing PALAEOGEOGR PALAEOCL 2011    1
47                                   Large-scale features of Pliocene climate: results from the Pliocene Model Intercomparison Project            CLIM PAST 2013    1
48                                                         Sensitivity of the Greenland Ice Sheet to Pliocene sea surface temperatures         STRATIGRAPHY 2010    1
49                                       Sea surface temperatures of the mid-Piacenzian Warm Period: A comparison of PRISM3 and HadCM3 PALAEOGEOGR PALAEOCL 2011    1
50                        Pliocene Model Intercomparison Project (PlioMIP): experimental design and boundary conditions (Experiment 1)     GEOSCI MODEL DEV 2010    1
51                                          Quantifying Uncertainty in Model Predictions for the Pliocene (Plio-QUMP): Initial results PALAEOGEOGR PALAEOCL 2011    1
52                                                         Pre-industrial and mid-Pliocene simulations with NorESM-L: AGCM simulations     GEOSCI MODEL DEV 2012    1
53                                                                        On the causes of mid-Pliocene warmth and polar amplification EARTH PLANET SC LETT 2012    1
54                                                    Pliocene climate variability: Northern Annular Mode in models and tree-ring data PALAEOGEOGR PALAEOCL 2011    1
55                                                 Modelling Greenland ice sheet inception and sustainability during the Late Pliocene EARTH PLANET SC LETT 2015    1
56                  Using results from the PlioMIP ensemble to investigate the Greenland Ice Sheet during the mid-Pliocene Warm Period            CLIM PAST 2015    1
57                                                       Evaluating the dominant components of warming in Pliocene climate simulations            CLIM PAST 2014    1
58                                                 Integrating geological archives and climate models for the mid-Pliocene warm period           NAT COMMUN 2016    1
59                                                                    Mid-Pliocene East Asian monsoon climate simulated in the PlioMIP            CLIM PAST 2013    1
60                                                                       The PRISM4 (mid-Piacenzian) paleoenvironmental reconstruction            CLIM PAST 2016    1
61                             Simulations of the mid-Pliocene Warm Period using two versions of the NASA/GISS ModelE2-R Coupled Model     GEOSCI MODEL DEV 2013    1
62                                        Sensitivity of Pliocene climate simulations in MRI-CGCM2.3 to respective boundary conditions            CLIM PAST 2016    1
63  Regional and global climate for the mid-Pliocene using the University of Toronto version of CCSM4 and PlioMIP2 boundary conditions            CLIM PAST 2017    1
64             The late Pliocene palaeoenvironments and palaeoclimates of the western Iberian Atlantic margin from the Rio Maior flora PALAEOGEOGR PALAEOCL 2018    1
65                                   Large-scale features of Pliocene climate: results from the Pliocene Model Intercomparison Project            CLIM PAST 2013    1
```
* The obtained main path is from biology!!!! Not OK