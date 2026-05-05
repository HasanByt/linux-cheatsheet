# Prozesse

Prozesse sind laufende Programme.

```bash
ps aux              # alle Prozesse anzeigen
ps aux | grep java  # Java-Prozesse suchen
top                 # Live-Prozessanzeige
htop                # bessere Übersicht, falls installiert
kill <PID>          # Prozess beenden
kill -9 <PID>       # Prozess hart beenden
pgrep name          # Prozess-ID suchen
pkill name          # Prozess nach Name beenden
```

!!! warning
    `kill -9` nur verwenden, wenn ein Prozess nicht normal beendet werden kann.
