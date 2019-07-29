## Original networks:
* WA
* WJ
* WK
* Cite

## Combined long and short names of vertices: 
* WK_combinedVertices

## Reduced network 
Networks reduced to hits and citing articles (without terminal, only references) [Procedure how the networks were obtained](https://github.com/anjaz12/BibGreenIS/wiki/NetsR)
* WA_r
* WJ_r
* WK_combinedVertices_r
* Cite_r

## Reduced network to hits 
[Procedure how the networks were obtained](https://github.com/anjaz12/BibGreenIS/wiki/NetsHits)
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
## Simplified networks

* WK_combinedVertice_hits_Simplified (reduced multiple lines and valued lines in WK_combinedVertice_hits.net) [Procedure how the network was obtained](https://github.com/anjaz12/BibGreenIS/wiki/KKnet)

## Normalized networks

* nWK_combinedVertice_hits (normalized network of WK_combinedVertice_hits_Simplified) [Procedure how the network was obtained](https://github.com/anjaz12/BibGreenIS/wiki/KKnet)

## Transformed networks to 1-mode

* KKc_hits (clean network of Keywords without loops) [Procedure how the network was obtained](https://github.com/anjaz12/BibGreenIS/wiki/KKnet)
* nKKc_hits (Normalized clean network of Keywords without loops) [Procedure how the network was obtained](https://github.com/anjaz12/BibGreenIS/wiki/KKnet)
 
## Multiplied networks 
 
* JK_hits.net = t(WJ_hits)*WK_combinedVertices_hits_Simplified
* nJK_hits.net = t(WJ_hits)*WK_combinedVertices_hits_Simplified ('normalized' network obtained by multiplication of t(normalized WJ_hits)*(normalized WK_combinedVertices_hits_Simplified)

## Networks obtained when analysing keywords inside journals
* LECT_NOTES_COMPUT_SC_keywords.net  (2-mode network of keywords inside LECT NOTES COMPUT SC
 journal) [Procedure how the network was obtained](https://github.com/anjaz12/BibGreenIS/wiki/KeywordsJournalsHits)
