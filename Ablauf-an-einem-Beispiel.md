Für das Beispiel nehmen wir das ["Business Central"-Image](https://hub.docker.com/r/microsoft/bconprem) als OnPremise Version und spezifizieren dieses durch das Tag
`:13.1.25940.0`

Der NavContainerHelper-Aufruf in der PowerShell-Konsole kann dann wie folgt aussehen:

`new-navcontainer -accept_eula -containerName BCConAditi -UseBestContainerOS -includeCSide -doNotExportObjectsToText -shortcuts Desktop -imageName mcr.microsoft.com/businesscentral/onprem:13.1.25940.0`

Nach Eingabe dieses Befehles wird der Container erstellt. Sollte das Image nicht lokal vorhanden sein, so wird dieses automatisch aus aus dem angegebenen [Repository auf Docker Hub](https://hub.docker.com/r/microsoft/bconprem) heruntergeladen.