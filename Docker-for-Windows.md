Docker wird für die Arbeit mit Container verwendet und hat seinen Ursprung im Linuxbereich. Das Programm ist auf der [Docker-Webseite](https://hub.docker.com/editions/community/docker-ce-desktop-windows) zu bekommen.
Zum Herunterladen muss man sich zunächst auf der Seite anmelden.

Hinweis:
Für die Nutzung von Containern unter Windows 10 Pro muss HyperV aktiviert sein (Dies bietet Docker während der Installation an zu tun. Hierfür muss der Rechner neugestartet werden und wenn Hyper-V aktiviert ist, kann Virtual-Box nicht mehr verwendet werden). Zum Abschluss der Installation muss man sich einmal bei Windows abmelden.
Docker bietet dies während der Installation an.
Weitere Infos in den [Docker Docs](https://docs.docker.com/docker-for-windows/troubleshoot/#virtualization)

Nach der Installation ist noch zu kontrollieren ob Docker auf Windows oder Linux Container eingestellt ist und dieses auf Windows-Container umzustellen, da diese für dieses Projekt verwendet werden.

Dies geschieht durch Rechtsklick des Dockersymbols in der Taskleiste und Auswahl von "switch to Windows containers…"
![](https://github.com/BS-Concepts/Docker/blob/master/Docker%20switch.png)