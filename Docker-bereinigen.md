Docker legt die Images und Container in dem Ordner `C:\ProgramData\Docker` ab.
dieser kann in der Docker Konfigurationsdatei über `data-root` geändert werden.

Der NavContainerHelper legt seine Image-Dateien und Objektquellen unter `C:\ProgramData\NavContainerHelper` ab

Um einen Container zu entfernen, muss dieser zunächst mit dem Befehl
`docker stop <container>` angehalten werden und kann dann über `docker rm <container>` entfernt werden.


Images können über den Befehl `docker rmi <Image>` entfernt werden.