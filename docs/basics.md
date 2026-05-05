# Dateien und Ordner

## Navigation

```bash
ls                  # Dateien anzeigen
ls -la              # Details inkl. versteckte Dateien
pwd                 # aktuellen Pfad anzeigen
cd /pfad            # Verzeichnis wechseln
cd ..               # eine Ebene zurück
```

## Dateien und Ordner verwalten

```bash
mkdir ordner        # Ordner erstellen
touch file.txt      # Datei erstellen
cp quelle ziel      # kopieren
mv quelle ziel      # verschieben oder umbenennen
rm file.txt         # Datei löschen
rm -r ordner        # Ordner rekursiv löschen
```

!!! warning "Vorsicht"
    `rm -r` löscht rekursiv. Immer prüfen, ob der Pfad korrekt ist.
