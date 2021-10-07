## Installation Django

### Dans kali : 

`$ docker pull django` DEPRECATED

Au lieu utiliser python `$ docker pull python`

`$ docker run -dti --name python38 -p 5000:80 python:3.8-slim-buster`

### Dans VSCode : 

Installer l'extension Python [Pas à pas](https://code.visualstudio.com/docs/python/python-tutorial)
* Installer python dans le pc : v3.8
* Installer python dans VS Code : v3.8

Installer Django dans VS Code [Pas à pas](https://code.visualstudio.com/docs/python/tutorial-django)

### Bugs

Si la bdd ne veut pas s'ouvrir -> dans les options de VSCode changer "sqlite.logLevel":"DEBUG" 

### Commandes utiles

* Lancer un server : `$ python manage.py runserver` et si port particulier, rajouter le n° à la fin

