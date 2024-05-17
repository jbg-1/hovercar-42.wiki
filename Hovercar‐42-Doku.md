## Ziel des Spiels
In einem Wettrennen mit Hoverkarts gegen andere Spieler gewinnen. Gewonnen hat wer als erstes das Ziel erreicht.

## Scenen
* Das Rennen
* Level Auswahl (Web App)
* Einstellungsmöglichkeiten (Geschwindigkeiten (Leicht Mittel Schwer))

### Das Rennen
* bis zu 9 Spieler
* 3 Runden

Technische Umsetzung: Muss noch verschoben werden
* bestimmte Anzahl an Checkpoints (Hitboxen) auf der Map verteilt
* Müssen in bestimmter Reihenfolge aktiviert werden um als Runde zu zählen

### Steuerung
* Durch Rotieren der Cubes kann das Kart gelenkt werden. (Verlangsamt das Kart)
* Kart beschleunigt automatisch bis max. Geschwindigkeit
* Bremsen durch impulsartiges nach hintenziehen des Cubes (ausprobieren)
* Einsetzen von Items durch impulsartiges nach vorne Schieben des Cubes (ausprobieren)

### Spiel Overlay
* Anzeige der aktuellen Platzierung des Spielers
* Geschwindigkeit
* Map
* Aktuelles Item
* Aktuelle Runde

### Map Features
* Speedbooster (plötzliches schnelles Beschleunigen)
* Sprünge/Shortcuts 
* Von der Map fallen -> zum letzten CP zurücksetzen
* Wind/Magnet, limitiert Steuerung oder addForce in bestimmte Richtung
* Sich bewegende Hindernisse (Asteroidenfeld)
* Verschiedene Bodenmaterialitäten, welche die Geschwindigkeit beeinflussen.
* Hindernisse die nach erstem Kontakt zerbrechen
* Sprungfelder (wie Sprung-Pilze in Mario Kart)
* Gravitation ändern (Looping, an Wänden fahren, an Decke fahren, etc.)

### Items
Sind auf der Strecke auffindbar und können vom Spieler eingesetzt werden um das Rennen zu beeinflussen.
* Plätze tauschen: 
Mechanic: 2 zufällige Spieler tauschen ihre Würel. Die Karts sind noch an der gleichen Stelle, jedoch müssen sie von einem anderen Cube gesteuert werden.
Anzeige: PopUp für die Spieler die getauscht wurden.

* Einfrieren:
Mechanic: 