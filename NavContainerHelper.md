Dies ist ein PowerShell-Modul welches die Arbeit mit den NAV-Containern vereinfacht.

Die Installation dieses Moduls geschieht über den Befehl

`install-module navcontainerhelper -force`
aus der [PowerShell Gallery](https://www.powershellgallery.com/packages/navcontainerhelper/0.4.2.6).

Für die Ausführung des Moduls müssen wir die PowerShell-Konsole als Administrator ausführen und falls nicht schon geschehen die PowerShell-Ausführungsrichtlinien anpassen und den NuGet Provider installieren.

***

### PowerShell-Ausführungsrichtlinien
Die Ausführungsrichtlinien werden durch den Befehl `set-executionpolicy remotesigned` angepasst.
Weitere Informationen hierzu unter folgendem [Link](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-6)

### NuGet Provider
Der NuGet Provider wird durch den Befehl `Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force` installiert.

Weitere Informationen hierzu unter folgendem [Link](https://docs.microsoft.com/en-us/powershell/module/packagemanagement/install-packageprovider?view=powershell-6)
***
Es bietet eine Reihe an hilfreichen Funktionen, die mit dem Befehl

`write-navcontainerhelperwelcometext` in der PowerShell-Konsole abgerufen werden können.
![](https://github.com/BS-Concepts/Docker/blob/master/ContainerHelper%201.png)
![](https://github.com/BS-Concepts/Docker/blob/master/ContainerHelper%202.png)
Die Funktionen und ihre möglichen Parameter kann man auch im entsprechenden [GitHub-Repository](https://github.com/Microsoft/navcontainerhelper) finden.