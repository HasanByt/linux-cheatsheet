# Curl und APIs

`curl` wird verwendet, um APIs zu testen oder Dateien hochzuladen.

```bash
curl <url>                         # GET Request
curl -X GET <url>                  # expliziter GET Request
curl -X POST <url>                 # POST Request
curl -H "Content-Type: application/json" -d '{}' <url>
curl -u user:pass -T file.csv <url>
```

## Beispiel: Fehler genauer anzeigen

```bash
curl -v <url>
```

!!! tip
    `-v` zeigt Verbindungsdetails und ist sehr hilfreich beim Debugging.
