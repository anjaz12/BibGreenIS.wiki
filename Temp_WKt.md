[[How to|Temp_how]]   
[[Files preparation|Temp_Files]]    
[[Using Biblioshiny R package|Temp_biblioshiny]]    

# Adding time to WK network

In the directory we need to provide `WK.net` and `Year.clu`. WK network should be simplified: line values = 1.         
(!) Be sure that these are **saved without BOM**, **do not have [] characters** (replace them with empty space), and **saved in `.net` and `.clu` formats**.

(!)   
New files are (without phrases)    
`WK_hits+.net`    
`Year_red.clu`
(!)    

At first look at `How to` part.   
The commands are stored in the file MakeTimeWK.py. Choose File -- Open -- choose `MakeTimeWK.py`

```
cdir = 'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Green IT/WK/Charts'
ddir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Green IT/WK"
wdir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Green IT/WK"
gdir = 'C:/Nets'
import sys, os, re, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from TQ import *
from Nets import Network as N
net = ddir+"/WKhs1.net"
clu = ddir+"/YearR1.clu"
t1 = datetime.datetime.now(); print("started: ",t1.ctime(),"\n")
WKc = N.twoMode2netJSON(clu,net,'WKcum.json',instant=False)
t2 = datetime.datetime.now(); print("\nconverted to cumulative TN: ",t2.ctime(),"\ntime used: ", t2-t1)
WKi = N.twoMode2netJSON(clu,net,'WKins.json',instant=True)
t3 = datetime.datetime.now(); print("\nconverted to instantaneous TN: ",t3.ctime(),"\ntime used: ", t3-t2)
```

```
>>> 
== RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Green IT\WK\MakeTimeWK.py ==
started:  Thu Jul 18 12:22:19 2019 

converted to cumulative TN:  Thu Jul 18 12:22:23 2019 
time used:  0:00:03.579381

converted to instantaneous TN:  Thu Jul 18 12:22:27 2019 
time used:  0:00:03.652695
>>> 
```
New processing: 
```
== RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Green IT\WK\MakeTimeWK.py ==
started:  Tue Jul 30 23:01:29 2019 


converted to cumulative TN:  Tue Jul 30 23:01:40 2019 
time used:  0:00:11.584511

converted to instantaneous TN:  Tue Jul 30 23:01:53 2019 
time used:  0:00:12.851014
```
We got files `WKins.json` and `WKcum.json`

# Analysis of WKins and WKcum 
## Indegree in WKins
```
>>> net = wdir+"/WKins.json"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Green IT/WK/WKins.json'
>>> WKi = N.loadNetJSON(net)
>>> K = list(WKi.nodesMode(2))
>>> len(K)
4026
>>> wInDeg = [ [a,WKi._nodes[a][3]['lab'],WKi.TQnetInSum(a)] for a in K ]
>>> Tot = [(e[0], TQ.total(e[2])) for e in wInDeg ]
>>> for i in range(20): print (i, Tot[i][1],WKi._nodes[Tot[i][0]][3]['lab']) ## you get the list of first 20 nodes and their values 

## to have the values sorted: 
>>> def takeSecond(elem): return elem[1]
>>> Tot.sort(key=takeSecond, reverse=True)
>>> for i in range(20): print (i, Tot[i][1],WKi._nodes[Tot[i][0]][3]['lab'])

0 651 energy
1 486 green_computing
2 420 green
3 378 management
4 371 environmental
5 351 #green_it
6 313 datum
7 298 cloud
8 297 compute
9 291 model
10 267 power
11 266 information
12 248 sustainability
13 245 base
14 241 efficiency
15 217 performance
16 209 consumption
17 208 information_system
18 195 technology
19 184 sustainable

## how to produce a picture 
>>> def picture(i,c="red"):
    tq = wInDeg[i][2]; tit = wInDeg[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)
>>> ki = { WKi._nodes[a][3]['lab']:i for i,a in enumerate (K)}
>>> ki['energy']
52
>>> tq = wInDeg[52][2]
>>> TQ.TqSummary(tq)
(1970, 2020, 0, 105)
>>> TQmax = 110; Tmin = 1970; Tmax = 2020; w = 800; h = 500
>>> picture(ki['energy'],c="red")
```
## Distributions and Proportions 
```
## Keywords on Green IT per year
>>> K[0]
>>> S = []
>>> for e in WKi.links(): S = TQ.sum(S,WKi.getLink(e,'tq'))
>>> S
>>> TQ.TqSummary(S)
(1970, 2020, 3, 3347)
>>> TQmax = 3500; Tmin = 1970; Tmax = 2020; w = 600; h = 180
>>> tit = 'Keywords on Green IT per year'
>>> N.TQshow(S,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='green')

## Different keywords on Green IT per year
>>> K[0]
1932
>>> L = [ [j-1932,WKi._nodes[j][3]['lab'], WKi.TQnetInSum(j)] for j in K]
>>> L[0]
>>> Lb = [ TQ.binary(t[2]) for t in L ]
>>> Y = []
>>> for t in Lb: Y = TQ.sum(Y,t)
>>> Y
>>> TQ.TqSummary(Y)
(1970, 2020, 3, 1136)
>>> TQmax = 1150; Tmin = 1970; Tmax = 2020; w = 600; h = 180
>>> tit = 'Different keywords on Green IT per year'
>>> N.TQshow(Y,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='green')

## Proportion 

>>> TQ.maxmin() ## look at it 
>>> TQ.report()
semiring =  maxmin
add   =  max
mult  =  min
sZero =  -inf
sOne  =  inf
sN    =  []
sE    =  [(1, inf, inf)]
rPF   =  2 
>>> n = len(K)
>>> Lm = []
>>> for t in range(n): Lm = TQ.sum(Lm,L[t][2])
>>> Lm
[(1970, 1971, 1), (1971, 1974, 0), (1974, 1975, 1), (1975, 1977, 0), (1977, 1979, 1), (1979, 1982, 0), (1982, 1985, 1), (1985, 1989, 0), (1989, 1990, 5), (1990, 1991, 2), (1991, 1992, 5), (1992, 1993, 6), (1993, 1994, 5), (1994, 1995, 4), (1995, 1996, 7), (1996, 1997, 6), (1997, 1998, 8), (1998, 1999, 10), (1999, 2000, 6), (2000, 2001, 3), (2001, 2002, 14), (2002, 2003, 5), (2003, 2004, 11), (2004, 2005, 9), (2005, 2007, 7), (2007, 2008, 6), (2008, 2009, 11), (2009, 2010, 17), (2010, 2011, 20), (2011, 2012, 37), (2012, 2013, 45), (2013, 2014, 72), (2014, 2015, 92), (2015, 2016, 105), (2016, 2017, 97), (2017, 2018, 80), (2018, 2019, 71), (2019, 2020, 18)]

>>> TQ.combinatorial()
>>> TQ.report()
semiring =  combinatorial
add   =  add
mult  =  mul
sZero =  0
sOne  =  1
sN    =  []
sE    =  [(1, inf, 1)]
rPF   =  2 
>>> Lmn = TQ.prodConst(Lm,0.01)
>>> Lmn
[(1970, 1971, 0.01), (1971, 1974, 0.0), (1974, 1975, 0.01), (1975, 1977, 0.0), (1977, 1979, 0.01), (1979, 1982, 0.0), (1982, 1985, 0.01), (1985, 1989, 0.0), (1989, 1990, 0.05), (1990, 1991, 0.02), (1991, 1992, 0.05), (1992, 1993, 0.06), (1993, 1994, 0.05), (1994, 1995, 0.04), (1995, 1996, 0.07), (1996, 1997, 0.06), (1997, 1998, 0.08), (1998, 1999, 0.1), (1999, 2000, 0.06), (2000, 2001, 0.03), (2001, 2002, 0.14), (2002, 2003, 0.05), (2003, 2004, 0.11), (2004, 2005, 0.09), (2005, 2007, 0.07), (2007, 2008, 0.06), (2008, 2009, 0.11), (2009, 2010, 0.17), (2010, 2011, 0.2), (2011, 2012, 0.37), (2012, 2013, 0.45), (2013, 2014, 0.72), (2014, 2015, 0.92), (2015, 2016, 1.05), (2016, 2017, 0.97), (2017, 2018, 0.8), (2018, 2019, 0.71), (2019, 2020, 0.18)]
>>> Lmn = TQ.cutGT(Lmn,0)
>>> Lmn
[(1970, 1971, 0.01), (1974, 1975, 0.01), (1977, 1979, 0.01), (1982, 1985, 0.01), (1989, 1990, 0.05), (1990, 1991, 0.02), (1991, 1992, 0.05), (1992, 1993, 0.06), (1993, 1994, 0.05), (1994, 1995, 0.04), (1995, 1996, 0.07), (1996, 1997, 0.06), (1997, 1998, 0.08), (1998, 1999, 0.1), (1999, 2000, 0.06), (2000, 2001, 0.03), (2001, 2002, 0.14), (2002, 2003, 0.05), (2003, 2004, 0.11), (2004, 2005, 0.09), (2005, 2007, 0.07), (2007, 2008, 0.06), (2008, 2009, 0.11), (2009, 2010, 0.17), (2010, 2011, 0.2), (2011, 2012, 0.37), (2012, 2013, 0.45), (2013, 2014, 0.72), (2014, 2015, 0.92), (2015, 2016, 1.05), (2016, 2017, 0.97), (2017, 2018, 0.8), (2018, 2019, 0.71), (2019, 2020, 0.18)]
>>> LP = [ TQ.proportion(L[t][2],Lmn) for t in range(n)]
>>> LP[0]
[(1970, 1971, 0.0), (1974, 1975, 0.0), (1977, 1979, 0.0), (1982, 1985, 0.0), (1989, 2008, 0.0), (2008, 2009, 54.54545454545455), (2009, 2010, 82.35294117647058), (2010, 2012, 100.0), (2012, 2013, 86.66666666666667), (2013, 2014, 69.44444444444444), (2014, 2015, 44.565217391304344), (2015, 2016, 45.714285714285715), (2016, 2017, 29.896907216494846), (2017, 2018, 50.0), (2018, 2019, 36.61971830985916), (2019, 2020, 5.555555555555555)]
>>> ki = { WKi._nodes[j][3]['lab']:i for i,j in enumerate (K)}

>>> ki['energy']
52
>>> LP[52]
[(1970, 1971, 0.0), (1974, 1975, 0.0), (1977, 1979, 0.0), (1982, 1985, 0.0), (1989, 1996, 0.0), (1996, 1997, 16.666666666666668), (1997, 2003, 0.0), (2003, 2004, 18.181818181818183), (2004, 2008, 0.0), (2008, 2009, 27.272727272727273), (2009, 2010, 88.23529411764706), (2010, 2011, 100.0), (2011, 2012, 81.08108108108108), (2012, 2020, 100.0)]
>>> TQ.TqSummary(LP[52])
(1970, 2020, 0.0, 100.0)
>>> TQmax = 100; Tmin = 1970; Tmax = 2020; w = 600; h = 180
>>> def picture(i,c="green"):
    tq = LP[i]; tit = L[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)   
>>> picture(ki['energy'],c="green")
>>> picture(ki['green_computing'],c="green")
>>> picture(ki['green'],c="green")
>>> picture(ki['management'],c="green")
>>> picture(ki['environmental'],c="green")
>>> picture(ki['#green_it'],c="green")
>>> picture(ki['datum'],c="green")
>>> picture(ki['cloud'],c="green")
>>> picture(ki['compute'],c="green")
>>> picture(ki['#green_ict'],c="green")
>>> picture(ki['information_system'],c="green")
>>> picture(ki['#green_information_system'],c="green")
```





