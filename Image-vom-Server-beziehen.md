Zuerst muss das Image vom Server (unter NAVonDocker) auf dem Rechner abgelegt und das
Dockerimage geladen werden. 

Hinweis: Das Dockerimage ist in Form einer .tar-Datei hinterlegt.

`docker load -i <Imagepfad>`

Für das Beispiel werden die Images
`businesscentral-onprem-1312594000-ltsc2016.tar`
und
`Dynamics-nav-generic-1803.tar`
benötigt

***

Image abspeichern und dieses als .tar exportieren

`docker save -o <Speicherpfad> <Imagename>`
