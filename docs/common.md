# Häufig genutzt

Diese Befehle passen besonders zu deinem typischen Workflow.

```bash
docker ps
docker logs -f <container>
docker logs <container> 2>&1 | grep -Ei "error|exception"
systemctl status <service>
systemctl restart <service>
journalctl -u <service> -f
ss -tulpen
ss -tulpen | grep java
ps aux | grep java
tail -f logfile.log
grep -Ei "error|exception" logfile.log
rsync -a source target
curl -u user:pass -T file.csv <url>
```

## Schneller Check

```bash
docker ps && ss -tulpen
```
