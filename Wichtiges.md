Hier gibt es wichtige Hinweise, die beachtet werden müssen, damit die NAV-Container mit Docker erstellt werden können.

# Windows-Features
Damit Docker Windows-Container erstellen kann müssen in den Windows-Features "Container" und "Hyper-V" aktiviert sein. Das aktivieren von Hyper-V erfordert einen Neustart des Rechners.


# PowerShell
Windows PowerShell sollte stets als Administrator ausgeführt werden.

# execution-policy
Zum Ausführen des NavContainerHelpers muss die execution-policy in PowerShell auf "remotesigned" gesetzt werden.

# Image-Größe
Die Docker-Images für NAV sind bis zu 18 Gb groß. Dies muss beim herunterladen beachtet werden.