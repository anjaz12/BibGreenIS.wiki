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


