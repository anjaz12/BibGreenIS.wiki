[[How to|Temp_how]]   
[[Files preparation|Temp_Files]]    
[[Using Biblioshiny R package|Temp_biblioshiny]]    

# Adding time to WK network

In the directory we need to provide `WK.net` and `Year.clu`. WK network should be simplified: line values = 1.         
(!) Be sure that these are **saved without BOM**, **do not have [] characters** (replace them with empty space), and **saved in `.net` and `.clu` formats**.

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
We got files `WKins.json` and `WKcum.json`

# Analysis of WKins and WKcum 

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




