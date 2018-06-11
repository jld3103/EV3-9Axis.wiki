# A*

## Wann wird er benutzt?
Der A* Algorithmus wird verwendet sobald der Nutzer im [Raum Widget](https://github.com/jld3103/EV3-Navigator/wiki#raum-widget) ein Quadrat ausgewählt hat, zu dem der EV3 fahren soll.  
Sobald der Nutzer dies getan hat, wird dem Algorithmus die aktuelle Position mit Orientierung und die Endposition übergeben. Wenn der Algorithmus den Pfad berechnet hat konvertiert dieser ihn in einzelne Befehle, die der EV3 versteht.

## Hindernisunterbrechung
Sollte der EV3 ein [Hindernis erkennen](https://github.com/jld3103/EV3-Navigator/wiki/Ausführen-eines-Pfads#erkennen-eines-hindernisses), so berechnet der A* Algorithmus den Pfad (mit dem neu eingetragenen Hindernis) von der aktuellen Position aus bis zum gewählten Endpunkt.

## Unmöglicher Pfad
Sollte der A* Algorithmus erkennen, dass der Pfad nicht ausführbar ist, weil das Ziel ein Hindernis oder von Hindernissen umgeben ist, so wird eine Warnung ausgegeben, dass der Pfad nicht möglich ist.

## Hindernis am Rand des erkannten Raumes
Sobald der EV3 ein Hindernis erkennt, dass für ihn am Rand des erkannten Raumes liegt, wird auf dem Widget eine Reihe/Spalte von leeren Quadraten an der Seite des Hindernis, das am Rande des erkannten Raumes ist, hinzugefügt.

## Speicherung des erkannten Raumes
Wenn das Programm geschlossen wird, speichert es den erkannten Raum, um sich beim nächsten Mal besser/schneller im Raum zurechtzufinden. Diese Speicherung kann überschrieben werden, falls ein neuer Raum benutzt wird oder der Nutzer bemerkt, dass die Hindernisse ungenau platziert wurden.