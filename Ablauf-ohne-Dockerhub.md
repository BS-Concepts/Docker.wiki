Nach Abschluss der Vorbereitungen müssen die Images vom Server (BSCNAS\NAVonDocker) auf dem Rechner abgelegt werden. (Zum Beispiel im Verzeichnis c:\Images)

Hierbei handelt es sich um folgende Images:

![](https://github.com/BS-Concepts/Docker/blob/master/images%20als%20tar.png)

Diese müssen dann über den Befehl 

`docker load -i c:\images\businesscentral-onprem-1312594000-ltsc2016.tar`

und

`docker load -i c:\images\Dynamics-nav-generic-1803.tar`

in Docker geladen werden.

Für das Beispiel nehmen wir das ["Business Central"-Image](https://hub.docker.com/r/microsoft/bconprem) als OnPremise Version und spezifizieren dieses durch das Tag
`:13.1.25940.0`

**Hinweis:**
Sollte das Image nicht lokal vorhanden sein, so wird dieses automatisch aus aus dem angegebenen [Repository auf Docker Hub](https://hub.docker.com/r/microsoft/bconprem) heruntergeladen.

Der NavContainerHelper-Aufruf in der PowerShell-Konsole kann dann wie folgt aussehen:

Für den Fall, dass Images nicht von Docker-Hub runtergeladen werden sollen wurden die im nachfolgenden Befehl verwendeten Images auf dem Datenserver (BSCNAS) im Ordner "NAVonDocker" abgelegt.
Zum Laden dieser Images in Docker [hier mehr](https://github.com/BS-Concepts/Docker/wiki/Image-vom-Server-beziehen).

`new-navcontainer -accept_eula -containerName BCConAditi -UseBestContainerOS -includeCSide -doNotExportObjectsToText -shortcuts Desktop -imageName mcr.microsoft.com/businesscentral/onprem:13.1.25940.0`

Dieser führt nun einige Schritte durch:

Zu Beginn wird der Windowsbenutzername und das Passwort abgefragt, welche dann als Benutzer und Passwort für den Container übernommen werden.
![](https://github.com/BS-Concepts/Docker/blob/master/Anmeldeaufforderung.png)

**Schritt 1:**
Ausgabe der Versionsnummer des Hosts, des Docker Clients und des Docker Servers.
![](https://github.com/BS-Concepts/Docker/blob/master/Ablauf%201.png)

**Schritt 2:**
Die Verfügbarkeit des im Parameter "imageName" angegebenen Images überprüfen und falls dieses noch nicht lokal vorhanden ist dieses aus dem entsprechenden Repository auf DockerHub beziehen.

![](https://github.com/BS-Concepts/Docker/blob/master/Ablauf%202.png)

**Schritt 3:**
Überprüfen ob schon ein Container mit dem durch den Parameter "containerName" festgelegtem Namen existiert, falls ja wird dieser jetzt enfernt.
(Es gibt hierfür keine extra Abfrage)
![](https://github.com/BS-Concepts/Docker/blob/master/Ablauf%203.png)

**Schritt 4:**
Durch den Parameter "UseBestContainerOS" sucht die Funktion ein Betreibssystem für den Container, das am Besten mit dem Betriebsystem des Hosts harmoniert. Wenn ein Image mit solch einem Betriebsystem gefunden wurde wird nun dieses verwendet.
![](https://github.com/BS-Concepts/Docker/blob/master/Ablauf%204.png)

**Schritt 5:**
Erstellen des Containers und Installation der benötigten Komponenten.
![](https://github.com/BS-Concepts/Docker/blob/master/Ablauf%205.png)

**Schritt 6:**
Starten des lokalen SQL-Servers und des Internet Information Servers.
![](https://github.com/BS-Concepts/Docker/blob/master/Ablauf%206.png)

**Schritt 7:**
Kopieren der Dateien in den Container.

![](https://github.com/BS-Concepts/Docker/blob/master/Ablauf%207.png)

**Schritt 8:**
Einrichtung der Anwendung aufgrund der in den Skripten hinterlegten Informationen.
![](https://github.com/BS-Concepts/Docker/blob/master/Ablauf%208.png)

**Schritt 9:**
Ausgabe der Verbindungsdaten zum Container
![](https://github.com/BS-Concepts/Docker/blob/master/Ablauf%209.png)

**Schritt 10:**
Erstellen der mit dem Parameter "shortcuts" geforderten Verknüpfungen auf dem Desktop

![](https://github.com/BS-Concepts/Docker/blob/master/Ablauf%2010.png)

# Ergebnis:
Nun ist der Container erstellt und wir können mit ihm Arbeiten.
So können wir mit den auf dem Desktop erstellten Shortcuts

![](https://github.com/BS-Concepts/Docker/blob/master/Container-Shortcuts.png)

auf den Windows- oder Web-Client zugreifen, eine Eingabekonsole innerhalb des Containers öffnen oder die CSide-Entwicklungsumgebung öffnen.

Mit den in Schritt 9 ausgegebenen Daten ist eine Verbindung mit dem SQL-Server sowie mit VS-Code möglich.

![](https://github.com/BS-Concepts/Docker/blob/master/Ablauf%209.png)

**Zugriff auf den SQL-Server**
Hierfür muss in dem Feld Servername der DNS Name des Containers angegeben werden.

![](https://github.com/BS-Concepts/Docker/blob/master/SQL-Server.png)

**Zugriff mit VS-Code zum Erstellen eigener Extensions**
Hierfür muss nur die launch.json-Datei des AL-Projektes mit den entsprechenden Daten aus Schritt 9 bearbeitet werden. Hier müssen bei "server" und "serverInstance" die Daten aus den Zeilen "Dev. Server" und "Dev. ServerInstance" aus Schritt 9 angegeben werden.

![](https://github.com/BS-Concepts/Docker/blob/master/launch.json-Datei.png)

Auch die Datei (.vsix) für die AL-Languageextension in VS-Code wird mitgeliefert.