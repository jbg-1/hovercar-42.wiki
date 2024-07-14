Welcome to the hovercar-42 wiki!

### ToDos:
- [x] Tunnel Gravity implementieren
- [x] Camera im Looping mitdrehen?
- [ ] Items fertig implementieren
- [ ] Items auf HUD mit Animation und erst nach Abschluss der Animation verwendbar
- [x] HUD Color basierend auf IDs
- [ ] TurnBackText wieder einbauen
- [ ] TimerText nach unten verschieben (überschneidet Lenkrad)
- [ ] Neues Lenkrad Img einbinden
- [ ] EndOfGameUI schön machen (Robin macht evtl. Models/Images)
- [x] Ziellinie auf Minimap hervorheben
- [x] Bouncen von den Banden erhöhen (Fester Value + Velocity gering verrechnen?)
- [x] Mehrere Deathbarriers einbauen
- [ ] Asteroiden Obstacle umsetzen
- [x] Wenn man ganz viel Lust hat: Partikel...

- WebApp mit MQTT 
  - Hostcube auswählen: Ip auslesen und mit MQTT an alle Cubes schicken und darüber Hosten (Host-Button Funktionalität wiederverwenden)
  - Clientcubes auswählen: Verbinden sich über die IP mit dem Host (einfach Client Button Funktionalität)
  - Spiel Starten Button in WebApp, sobald alle gewünschten Cubes connected sind 
  - => SpawnCars() wird ausgeführt und überarbeitet, sodass zunächst isDriving false, dann beginnt Timer nachdem für alle isDriving = true gesetzt wird (evtl. Anfangsanimation/Kamerafahrt einbauen, bevor der Timer startet)
  - Restart Button in WebApp, der nach einem abgeschlossenen Rennen die Szene neustartet (einfach eine entsprechende Methode called)








