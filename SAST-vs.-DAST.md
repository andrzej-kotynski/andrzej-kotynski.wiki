SAST and DAST Differences:
-
| DAST | SAST         |
|-----------------------------------------------|----------------------------|
|performed after application deployment | performed before application deployment|
|used at the later stages of Software Development Cycle (SDLC) |used early in the Software Development Cycle (SDLC)|
|does not analyse and does not require access to the source code |scans actual source code|
|lower number of false positives |bigger number of false positives|
|higher number of false negatives |lower number of false negatives|
|covers front-end, configuration and an environment |front-end, configuration and environment are not in the scope of SAST|


*It's important to note that both SAST and DAST compliment each other, it's best utilize both approaches.*