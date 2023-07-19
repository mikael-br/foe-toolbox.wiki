Für die Fehlersuche ist es notwendig die Entwicklertools des Browsers zu öffnen.

Die Entwicklertools finden sch im Chrome-Menü unter `Weitere Tools -> Entwicklertools`.

Siehe auch: [[https://foe-helper.com/docs/de/workarounds/]]

### 1. Fenster öffnen sich nicht, viele Fehler in den Konsole der Entwicklertools

Wenn da eine Reihe von Fehler kommen und z.B. die Stadtansicht nicht geöffnet wird, sind die internen Datenbanken, welche die Toolbox nutzt um die Einstellungen und Statistiken zu spreichern inkompatibel zu der neuen Version.

Dazu in den Entwicklertools auf "Applications" gehen und unter IndexDB alle FoE-Helfer und FoE-Toolbox Einträge löschen.

Das löscht leider auch die bisherigen Einstellungen und gesammelten Statistiken, ist aber die Einzige Möglichkeit...

[[images/fehler/IndexedDB.png]]

Danach FoE neu laden und es sollte alles funktionieren.
