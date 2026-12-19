# Crashzone · Updates

Fertige Programmversionen von Crashzone (Planspiel für Führung im Rettungsdienst). Kein Quellcode.

Die Anwendung lädt Updates selbst (Startbildschirm „Nach Updates suchen“). Sie liest `crashzone-version.json` und lädt nur die Pakete, deren Prüfsumme (SHA-256) sich geändert hat:

| Paket | Inhalt |
|---|---|
| `crashzone-engine-…zip` | exe-Dateien (Godot 4.8, ändern sich selten) |
| `crashzone-programm-…zip` | Programm (.pck), LIESMICH, Server-Start |
| `crashzone-modelle-…zip` | Ordner `modelle/` |
| `crashzone-ton-…zip` | Ordner `ton/` |

Adresse für die Anwendung: `https://raw.githubusercontent.com/rescord112/crashzone-updates/main`

Alle Rechte vorbehalten. Lizenzen von Drittinhalten in `LIZENZEN.md` im Programmpaket.
