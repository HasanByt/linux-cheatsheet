# Rechte und Besitzer

Linux nutzt Rechte für Lesen, Schreiben und Ausführen.

```bash
chmod 755 file          # Rechte setzen
chmod +x script.sh      # Datei ausführbar machen
chown user:group file   # Besitzer und Gruppe ändern
chgrp group file        # Gruppe ändern
```

## Typische Rechte

| Wert | Bedeutung |
| --- | --- |
| 7 | lesen, schreiben, ausführen |
| 5 | lesen, ausführen |
| 4 | nur lesen |
| 0 | keine Rechte |

!!! example "Typischer Fall"
    Bei `Permission denied` zuerst Rechte und Besitzer prüfen.

```bash
ls -la
chmod +x script.sh
```
