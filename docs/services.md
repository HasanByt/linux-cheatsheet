# Services mit systemctl

Services sind Hintergrundprogramme wie Backends, Datenbanken oder Watcher.

```bash
systemctl start <service>       # starten
systemctl stop <service>        # stoppen
systemctl restart <service>     # neu starten
systemctl status <service>      # Status prüfen
systemctl enable <service>      # Autostart aktivieren
systemctl disable <service>     # Autostart deaktivieren
systemctl daemon-reload         # Service-Dateien neu laden
```

## Logs

```bash
journalctl -u <service> -f
journalctl -u <service> -n 100
journalctl -u <service> --since today
```

!!! tip "Nach Änderungen"
    Wenn du eine `.service` Datei geändert hast:

```bash
systemctl daemon-reload
systemctl restart <service>
systemctl status <service>
```
