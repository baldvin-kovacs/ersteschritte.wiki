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
- Ein Datei einfach auszudrucken:
  -  `cat Datei`
- Die ausgabe von einem programm als eingabe für ein anderen zu nutzen:
  - `find Pfad | less`

### Dateien zu erstellen

- Geh in einem Ordner (mit `cd`, dann prüf es mit `ls`).
- Mach `code .` - das started Visual Studio Code in WSL mode, mit diesem Ordner als aktuelle Ordner.

## HTTP Server - das Konzept

- Computer haben IP-Adressen. Programmen anbieten Dienste durch "Sockets". Sockets haben Port-Nummern.
  Folglich lautet die Adresse eines Dienstes wie `192.168.0.1:3656`
  - Domain-Namen wie `www.wikipedia.org` werden vom `DNS` (Domain Name Server) in die IP-Addresse
    übersetzt. Probiere:
    - `dig www.wikipedia.org`
- Experiment mit "Netcat":
  - Installieren:
    - `sudo apt-get update`
    - `sudo apt-get search netcat`
    - `sudo apt-get install netcat`
    - `dpkg -l *netcat*`
  - Listen-Modus:
    - `nc -l -p 7657` - der Port 7657 ist zufällig, obwohl er größer als 1024 und kleiner als
      65535 seind muss.
      - Nutz `Ctrl-C` für es zu stoppen. `Ctrl-\` wenn es nicht reagiert zum `Ctrl-C`. Wenn du
        ein Programm mit `Ctrl-S` pausiert hast, dann musst du das mit `Ctrl-Q` unpausieren um
        es stoppen zu können.
  - Send-Modus:
    - `nc locahost 7657` - tippe etwas, ein paar Zeilen
      - beende die input mit `Ctrl-D` - das ist im Allgemeinen das Sonderzeichen "Ende der Eingabe".

## Übungen

### Mit einem Webserver sprechen

- Nutz ein Webserver, dass ziemlich lang wartet. Zum Beispiel, `www.index.hu`.
- Die standard HTTP port ist 80.
- Start `nc` mit die parametern `www.index.hu` und `80`.
- Gib die HTTP Anfrage ein:
```
GET / HTTP/1.1 [Enter]
Host: www.index.hu [Enter]
[Enter]
```

### Ein Datei mit ein HTTP-Anfrage erstellen

- Nutz Visual Studio Code: `code .`
- Erstell ein Datei, mit dem obigen Inhalt.

### Nutz diese Datei als Eingabe für Netcat

- Nutz `cat` mit die neue Datei als Parameter.
- Nutz den `|` Operator, um den Output von dem `cat` in `nc` zu schicken.
- Nutz `nc` mit Parametern `www.index.hu` und `80`.

  