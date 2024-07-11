## Aufgabenstellung
Die Aufgabenstellung hat vorgegeben, dass eine Anwednung für die bereits vorhandene Hardware des Cubes entwickelt werden sollte. Die Cubes sind mehrere auf Beinhöhe-Große Würfel mit einem 1:1 Bildschirm, die man mittels Bewegungsinteraktion wie schieben oder rotieren bedienen kann. Wünschenswert war eine Interaktive Anwendung wie zum Beispiel ein Videospiel, welches man am besten mit mehreren Spieler:innen zusammen spielen kann, da der Cube nicht ausschließlich, aber gerne von jüngeren Menschen verwendet wird. Um passende Ideen zu finden, wurde eine lange Ideenfindungssession durchgeführt, wo man auch auf die Stärke des Cubes eingehen sollte. Am Ende zwei Ideen ausgewählt, ein kooperatives Segelspiel und ein kompetetives Rennspiel. Unsere Gruppe hat sich daraufhin zusammengefunden, dass kompetetive Rennenspiel zu entwickeln, welches fortan "Hovercar42" getauft wurde.
## Ziel des Spiels
Das Ziel von Hovercar 42 ist es ein Wettrennen zu gewinnen. Dabei tritt man gegen mehrere Mitspieler:innen auf einer Rennstrecke gegeneinander an. Wer als erstes mit seinem Hovercar durch das Ziel fährt, gewinnt das Rennen.

## Scenen
Die wichtigste Szene in Hovercar ist wohl die Rennansicht, hier sieht man sein Hovercar aus einer dritten Personen Perspektive, eine Karte der Rennstrecke und im Verlauf des Spiels, den Abschnitt der Strecke auf der man sich befindet.
Über eine Web-Applikation kann Hovercar42 gestartet werden. Auf dieser Web-Applikation können auch Einstellungen bezüglich des Spiels vorgenommen werden, wie zum Beispiel die Geschwindigkeit des Spiels.

### Das Rennen
Hovercar42 bietet die Möglichkeit spannende Wettrennen gegen andere Mitspieler:innen zu führen. Bis zu neun Spieler:innen können gegeneinander auf einer Rennstrecke antreten und ihr können unter Beweis stellen. Dabei treten sie in drei Runden gegeneinander an.

Technische Umsetzung: Muss noch verschoben werden
* bestimmte Anzahl an Checkpoints (Hitboxen) auf der Map verteilt
* Müssen in bestimmter Reihenfolge aktiviert werden um als Runde zu zählen

### Steuerung
Der Cube, mit dem das Hovercar in Hovercar42 gesteuert wird, ermöglicht es mittels verschiedener Bewegungen, Aktionen auszuführen:
* Durch das Rotieren des Cubes kann das Kart gelenkt werden, dieses verlangsamt jedoch das Kart, also sollte dies nur bei Kurven oder Kurskorrektur getan werden.
* Das Kart beschleunigt automatisch, dass heißt die Spieler:in muss den Cube dafür nicht bewegen. Die Beschleunigung findet bis zur Maximalgeschwindigkeit des Hovercars statt.
* Einsetzen von Items durch impulsartiges nach vorne Schieben des Cubes (ausprobieren)

### Spiel Overlay
Hovercar42 besitzt ein Overlay mit folgenden Informationen:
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

## Design
Die Designs die in Hovercar42 verwendet werden sind zum größtenteil selbst erstellt. Inspirationen für Streckendesign, Itemdesign und Kartdesign stammen aus bekannten Sci-Fi Filmen oder Videospielen wie Mario Kart. Erstellt wurden die Objekte mittels Blender. Der Umgang mit Blender war bereits bei einigen Vorhanden, bei einigen musste durch Hilfestellung und Recherche nachgeholfen werden. Die Strecke ist eine Eigenkreation die im Team zusammen ausgedacht und auch skizziert wurde, dabei wurden auch die Features und Besonderheiten der Strecke zusammen ausgearbeitet und festgehalten. Die Ideen für die Items stammen aus Mario Kart und wurden natürlich für das individuelle Sci-Fi Setting angepasst, entsprechend wurden die Items auch nach diesem Vorbild entworfen. 