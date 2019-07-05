# Original networks:
* WA
* WJ
* WK
* Cite

# Combine long and short names of vertices
* WK_combinedVertices

# Reduced network to hits
* WA_hits
* WJ_hits
* WK_combinedVertices_hits
* Cite_hits

```
	                        # nodes mode1	# nodes mode2	# nodes (sum)	        # arcs 
WK_combinedVertices_hits 	1931	        4026	        1329542			27046
WJ_hits	                      
WA_hits 	                
```
# Simplified networks
* WK_combinedVertice_hits_Simplified (reduced multiple lines and valued lines in WK_combinedVertice_hits.net)   

# Transformed networks to 1-mode
* KKc (clean network of Keywords without loops) [[Procedure how the network was obtained.](https://github.com/anjaz12/BibGreenIS/wiki/KKnet)]
 
# Multiplied networks  
* JK_hits.net = t(WJ_hits)*WK_combinedVertices_hits_Simplified
* nJK_hits.net = t(WJ_hits)*WK_combinedVertices_hits_Simplified ('normalized' network obtained by multiplication of t(normalized WJ_hits)*(normalized WK_combinedVertices_hits_Simplified)
