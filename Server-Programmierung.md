# 2021-06-23

## Linux in Windows

- https://docs.microsoft.com/de-de/windows/wsl/install-win10
- Installiere die WSL-Erweiterung von Visual Studio Code (und neustart). 
- Man öffnet ein "Linux-Terminal" mit dem Befehl `Ubuntu`.

### Befehle

- In einem Ordner zu gehen:
  - `cd Pfad`
    - Pfad: `Ordner/Ordner`, `../Ordner`, usw.
- Special Pfaden:
  - `~` - Benutzerverzeichnis
  - `.` - aktuelle Verzeichnis 
- Zu sehen, was es für Dateien in einem Ordner gibt:
  - `ls [Pfad]` - `[...]` bedeutet "optional", man kann es auch ohne Pfad nutzen.
  - `ls -F [Pfad]` - zeigt die Typen, z.B. `foo/` bei Ordnern, `bar*` bei ausführbar Dateien.
- Einen Ordner zu erstellen:
  - `mkdir Pfad`
- Alle Dateien und Ordnern in einem besonderer Ordner aufzulisten:
  - `find Pfad`
    - Oft benutzt als `find .`
- Ein Datei zu lesen:
  - `less Datei`
    - Um das Less-Programm zu beenden: tippe `q`
    - Um etwas zu finden: tippe `/`, dann ein sogenannte "regular-expression", dann Enter.

## HTTP Server

- Computer haben IP-Addressen