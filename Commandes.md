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

### MEP

On peut lancer le make-build-all-dev au lieu du watch pour accéder au serveur : lorsqu'une MEP a été faite on rebase et on fait le build

On veut faire une pr de notre travail, avant : 
1. Dans la branche preprod on fait un `git pull` (ça va fetch tout aussi)
2. Dans notre branche de travail on rebase preprod : `git rebase origin/preprod`
3. Si des choses à réssoudre, on regarde et accepte et on relance : `git rebase --continue` (ou bien `git rebase --skip` si ça bloque)
4. On compile : `python3 manage.py compilemessages --settings=mob.settings.dev`
5. On force le push vers notre branche dans origin : `git push --force`

Pour vérifier nos changements, dans le terminal : `make build-all-dev` et dans vs code : `make runserver`


### Nom branches

types : update, optimise, fix, feature, clean 

exemple pour les trad espagnol : update - AAAAMM - ce qui a été fait -> `update - 202201 - trades`


### Nom commit

[backend] 
exemple pour les trad espagnol, modif po : [répertoire] - ce qui a été fait -> `[locale] - update mo file`

(new_frontend & webapp)
exemple pour les trad espagnol, modif po : (répertoire) - ce qui a été fait -> `(locale) - update js file`




