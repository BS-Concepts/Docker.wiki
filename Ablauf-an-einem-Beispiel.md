Für das Beispiel nehmen wir das ["Business Central"-Image](https://hub.docker.com/r/microsoft/bconprem) als OnPremise Version in der deutschen Ausgabe und spezifizieren dieses durch das Tag
`:13.1.25940.0-de`

**Hinweis:**
Sollte das Image nicht lokal vorhanden sein, so wird dieses automatisch aus aus dem angegebenen [Repository auf Docker Hub](https://hub.docker.com/r/microsoft/bconprem) heruntergeladen.

Der NavContainerHelper-Aufruf in der PowerShell-Konsole kann dann wie folgt aussehen:

Für den Fall, dass Images nicht von Docker-Hub runtergeladen werden sollen wurden die im nachfolgenden Befehl verwendeten Images auf dem Datenserver (BSCNAS) im Ordner "NAVonDocker" abgelegt.
Zum Laden dieser Images in Docker [hier mehr](https://github.com/BS-Concepts/Docker/wiki/Image-vom-Server-beziehen).

`new-navcontainer -accept_eula -containerName BCConAditi -UseBestContainerOS -includeCSide -doNotExportObjectsToText -shortcuts Desktop -imageName mcr.microsoft.com/businesscentral/onprem:13.1.25940.0-de`

Dieser führt nun einige Schritte durch:

Zu Beginn wird der Windowsbenutzername und das Passwort abgefragt, welche dann als Benutzer und Passwort für den Container übernommen werden.

![](https://github.com/BS-Concepts/Docker/blob/master/Anmeldeaufforderung.png)

**Schritt 1:**
Ausgabe der Versionsnummer des Hosts, des Docker Clients und des Docker Servers.

![](https://github.com/BS-Concepts/Docker/blob/master/Bilder/Ablauf_Schritt1.png)

**Schritt 2:**
Die Verfügbarkeit des im Parameter "imageName" angegebenen Images überprüfen und falls dieses noch nicht lokal vorhanden ist dieses aus dem entsprechenden Repository auf DockerHub beziehen.

![](https://github.com/BS-Concepts/Docker/blob/master/Bilder/Ablauf_Schritt2.png)

**Schritt 3:**
Überprüfen ob schon ein Container mit dem durch den Parameter "containerName" festgelegtem Namen existiert, falls ja wird dieser jetzt enfernt.
(Es gibt hierfür keine extra Abfrage)

![](https://github.com/BS-Concepts/Docker/blob/master/Bilder/Ablauf_Schritt3.png)

**Schritt 4:**
Durch den Parameter "UseBestContainerOS" sucht die Funktion ein Betreibssystem für den Container, das am Besten mit dem Betriebsystem des Hosts harmoniert. Wenn ein Image mit so einem Betriebsystem gefunden wurde wird nun dieses verwendet.

![](https://github.com/BS-Concepts/Docker/blob/master/Ablauf%204.png)

**Schritt 5:**
Erstellen des Containers und Installation der benötigten Komponenten.

![](https://github.com/BS-Concepts/Docker/blob/master/Bilder/Ablauf_Schritt5.png)

**Schritt 6:**
Starten des lokalen SQL-Servers und des Internet Information Servers.

![](https://github.com/BS-Concepts/Docker/blob/master/Bilder/Ablauf_Schritt6.png)

**Schritt 7:**
Kopieren der Dateien in den Container.

![](https://github.com/BS-Concepts/Docker/blob/master/Bilder/Ablauf_Schritt7.png)

**Schritt 8:**
Einrichtung der Anwendung aufgrund der in den Skripten hinterlegten Informationen.

![](https://github.com/BS-Concepts/Docker/blob/master/Bilder/Ablauf_Schritt8.png)

**Schritt 9:**
Ausgabe der Verbindungsdaten zum Container

![](https://github.com/BS-Concepts/Docker/blob/master/Bilder/Ablauf_Schritt9.png)

**Schritt 10:**
Erstellen der mit dem Parameter "shortcuts" geforderten Verknüpfungen auf dem Desktop

![](https://github.com/BS-Concepts/Docker/blob/master/Bilder/Ablauf_Schritt10.png)

# Ergebnis:
Nun ist der Container erstellt und wir können mit ihm Arbeiten.
So können wir mit den auf dem Desktop erstellten Shortcuts

![](https://github.com/BS-Concepts/Docker/blob/master/Container-Shortcuts.png)

auf den Windows- oder Web-Client zugreifen, eine Eingabekonsole innerhalb des Containers öffnen oder die CSide-Entwicklungsumgebung öffnen.

Mit den in Schritt 9 ausgegebenen Daten ist eine Verbindung mit dem SQL-Server sowie mit VS-Code möglich.

![](https://github.com/BS-Concepts/Docker/blob/master/Bilder/Ablauf_Schritt9.png)

**Zugriff auf den SQL-Server**
Hierfür muss in dem Feld Servername der DNS Name des Containers angegeben werden.

![](https://github.com/BS-Concepts/Docker/blob/master/SQL-Server.png)

**Zugriff mit VS-Code zum Erstellen eigener Extensions**
Hierfür muss nur die launch.json-Datei des AL-Projektes mit den entsprechenden Daten aus Schritt 9 bearbeitet werden. Hier müssen bei "server" und "serverInstance" die Daten aus den Zeilen "Dev. Server" und "Dev. ServerInstance" aus Schritt 9 angegeben werden.

![](https://github.com/BS-Concepts/Docker/blob/master/launch.json-Datei.png)

Auch die Datei (.vsix) für die AL-Languageextension in VS-Code wird mitgeliefert.