# Docker

Docker betreibt Anwendungen isoliert in Containern.

```bash
docker ps                         # laufende Container
docker ps -a                      # alle Container
docker logs -f <container>        # Live-Logs
docker logs -t <container>        # Logs mit Zeitstempel
docker restart <container>        # neu starten
docker stop <container>           # stoppen
docker start <container>          # starten
docker inspect <container>        # Details anzeigen
```

## Fehler filtern

```bash
docker logs <container> 2>&1 | grep -Ei "error|exception|failed"
```

## Volumes prüfen

```bash
docker inspect <container> | grep -A 20 Mounts
```
