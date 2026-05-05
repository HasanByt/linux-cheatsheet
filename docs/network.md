# Netzwerk und Ports

```bash
ping google.com              # Verbindung testen
ip a                         # IP-Adressen anzeigen
ss -tulpen                   # offene Ports anzeigen
ss -tulpen | grep 8080       # bestimmten Port suchen
ssh user@server              # SSH Verbindung
scp file user@server:/pfad   # Datei kopieren
```

## Typische Port-Prüfung

```bash
ss -tulpen | grep java
ss -tulpen | grep 8080
```

!!! tip
    Wenn eine API nicht erreichbar ist: zuerst prüfen, ob der Port wirklich offen ist.
