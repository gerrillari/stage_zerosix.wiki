### Traductions Fr vers ES

**Lorsqu'on veut mettre à jour le Django.po:**
* Commande pour mettre à jour le .po : `python3 manage.py makemessages -l it -l es --ignore=adv --ignore=clients/templates --settings=mob.settings.dev`

**Lorsqu'on modifie le fichier Django.po:**
* Install gettext lorsqu'on a une erreur si on lance le compile:` sudo apt-get install gettext`
* Changement django.po afin de recréer fichier avec les trads: `python manage.py compilemessages --settings=mob.settings.dev`
* Commande pour compiler le .po en .mo : `python3 manage.py compilemessages --settings=mob.settings.dev`
* Commande pour build les i18n : `make build-i18n`


### Problèmes

* Problème front : `make clean-front`
* Problème migration : `make migrate`
* Problème packages: `make build-all-dev` , `make introspect-graphql` , `make build-graphql `




