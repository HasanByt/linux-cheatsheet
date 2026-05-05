# Suchen und Logs

Logs sind die wichtigste Quelle für Fehleranalyse.

```bash
tail -f logfile.log                  # Live-Logs verfolgen
tail -n 100 logfile.log              # letzte 100 Zeilen anzeigen
head logfile.log                     # erste Zeilen anzeigen
grep "text" file.txt                 # Text suchen
grep -Ei "error|exception" log.log   # Fehler suchen
```

## Dateien suchen

```bash
find / -name file.txt
find . -type f -name "*.log"
locate file.txt
```

!!! tip "Praxis"
    Bei Serverproblemen fast immer zuerst nach `error`, `exception`, `failed` oder `denied` suchen.
