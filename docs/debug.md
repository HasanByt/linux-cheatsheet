# Debug Workflow

Dieser Ablauf ist für die meisten Serverprobleme sinnvoll.

## Standard-Ablauf

```bash
systemctl status <service>
docker logs -f <container>
ss -tulpen
grep -Ei "error|exception|failed|denied" logfile.log
```

## Entscheidungshilfe

| Problem | Befehl |
| --- | --- |
| Service läuft nicht | `systemctl status <service>` |
| Container Fehler | `docker logs -f <container>` |
| API nicht erreichbar | `ss -tulpen` |
| Datei nicht lesbar | `ls -la` |
| Rechteproblem | `chmod` / `chown` |
| Prozess hängt | `ps aux` / `kill` |

!!! success "Merksatz"
    Nicht raten. Logs lesen.
