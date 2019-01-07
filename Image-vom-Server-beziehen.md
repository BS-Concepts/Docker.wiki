Zuerst muss das Image vom Server (unter NAVonDocker) auf dem Rechner abgelegt und das
Dockerimage geladen werden. 

Hinweis: Das Dockerimage ist in Form einer .tar-Datei hinterlegt.

`docker load -i <Imagepfad>`

***

docker Container in einem Image abspeichern und dieses als .tar exportieren

`docker save -o <Speicherpfad> <Imagename>`
