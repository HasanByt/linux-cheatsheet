# Linux Cheat Sheet

<div class="grid cards" markdown>

- :material-folder: **Grundlagen**  
  Dateien, Ordner, Rechte und Suche.

- :material-server: **System**  
  Prozesse, Services und Systeminformationen.

- :material-lan: **Netzwerk**  
  Ports, SSH, Curl und API-Tests.

- :material-docker: **Container**  
  Docker und Docker Compose.

- :material-bug: **Debugging**  
  Standard-Workflow bei Fehlern.

</div>

!!! tip "Grundregel"
    Wenn etwas nicht funktioniert: zuerst Logs prüfen, dann Ports, dann Services.

```bash
systemctl status <service>
docker logs -f <container>
ss -tulpen
```
