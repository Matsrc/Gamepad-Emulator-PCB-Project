# Digital logikk

Fire retningsknapper gir fire LED-utganger. Motstridende retninger opphever hverandre. Diagonaler oppover er tillatt, mens aktiv ned-utgang blokkerer sideveis bevegelse i vårt design.

## Sannhetstabell

U = opp, D = ned, L = venstre, R = høyre. 1 betyr aktiv, 0 betyr inaktiv.

| m | U | D | L | R | YU | YD | YL | YR |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |
| 2 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 4 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 5 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 0 |
| 6 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 |
| 7 | 0 | 1 | 1 | 1 | 0 | 1 | 0 | 0 |
| 8 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| 9 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 |
| 10 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| 11 | 1 | 0 | 1 | 1 | 1 | 0 | 0 | 0 |
| 12 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 13 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 1 |
| 14 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 |
| 15 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |

[Last ned sannhetstabellen (CSV)](sannhetstabell.csv)

## Karnaugh-diagrammer

![Fire Karnaugh-diagrammer med markerte grupper](karnaugh-diagrammer.svg)

## Boolske funksjoner

| Utgang | Minimalt SOP-uttrykk | Faktorisert uttrykk |
|---|---|---|
| Opp | `UD'` | `UD'` |
| Ned | `U'D` | `U'D` |
| Venstre | `ULR' + D'LR'` | `LR'(U + D')` |
| Høyre | `UL'R + D'L'R` | `L'R(U + D')` |

Apostrof betyr NOT, sammenstilte variabler betyr AND, og + betyr OR.

## NAND-realisering

Logikken ble realisert med 14 aktive NAND-porter fordelt på fire 74HC00-brikker. Felles signaler gjenbrukes for å redusere antall porter. En etterfølgende programmatisk kontroll av logikkmodellen ga forventede utganger for alle 16 inngangskombinasjoner (ikke nye fysiske målinger).

[Se originalt KiCad-kretsskjema (PDF)](../kretsskjema.pdf)

*Etterfølgende faglig gjennomgang av gruppeprosjektet, digitalisert med AI-assistanse.*
