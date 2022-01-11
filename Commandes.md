* Commande pour mettre à jour le .po : python3 manage.py makemessages -l it -l es --ignore=adv --ignore=clients/templates --settings=mob.settings.dev

* Commande pour compiler le .po en .mo : python3 manage.py compilemessages --settings=mob.settings.dev

* Commande pour build les i18n : make build-i18n




* Problème migration : `make migrate`
* Problème packages: make build-all-dev , make introspect-graphql , make build-graphql, 



* Install gettext : sudo apt-get install gettext
* Changement django.po afin de recréer fichier avec les trads: python manage.py compilemessages --settings=mob.settings.dev
