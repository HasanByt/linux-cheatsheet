# Docker Compose

Docker Compose startet mehrere Container gemeinsam.

```bash
docker compose up -d          # starten im Hintergrund
docker compose down           # stoppen und entfernen
docker compose logs -f        # Logs verfolgen
docker compose ps             # Status anzeigen
docker compose restart        # neu starten
```

!!! tip
    Nach Änderungen an `docker-compose.yml` meistens:

```bash
docker compose down
docker compose up -d
docker compose logs -f
```
