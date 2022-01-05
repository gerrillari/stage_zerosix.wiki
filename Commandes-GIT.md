## REBASE

1. Se positionner dans la branche cible : webmapping
2. `git rebase origin/preprod `et sûrement un conflit apparaîtra 
régler le conflit + sauvegarde + stage change
3. `git rebase --continue` pour passer au prochain conflit
régler le conflit + sauvegarde + stage change
4. si pas de conflit apparaît : `git rebase --skip` et il remontrera le prochain conflit
5. Lorsque tous les conflits sont reglés, car on verra une liste avec les noms des derniers commits : `git push --force`

EXEMPLE de code :

* **(zerosix) tamara@tamara-OptiPlex-5250-AIO:~/zerosix$ `git rebase origin/preprod`**
Rembobinage préalable de head pour pouvoir rejouer votre travail par-dessus...
Application de  add webmap env
Utilisation de l'information de l'index pour reconstruire un arbre de base...
M       new_frontend/src/business/routes/index.ts
M       new_frontend/src/manager/locales/es.configuration.js
Retour à un patch de la base et fusion à 3 points...
Fusion automatique de new_frontend/src/manager/locales/es.configuration.js
Fusion automatique de new_frontend/src/business/routes/index.ts
CONFLIT (contenu) : Conflit de fusion dans new_frontend/src/business/routes/index.ts
error: Échec d'intégration des modifications.
le patch a échoué à 0001 add webmap env
astuce: Utilisez 'git am --show-current-patch' pour visualiser le patch en échec
Resolve all conflicts manually, mark them as resolved with
"git add/rm <conflicted_files>", then run "git rebase --continue".
You can instead skip this commit: run "git rebase --skip".
To abort and get back to the state before "git rebase", run "git rebase --abort".

* **(zerosix) tamara@tamara-OptiPlex-5250-AIO:~/zerosix$ `git rebase --continue`**
Application de  data buyinggroup map done
Application de  add all filters map
Application de  init test reduce
Application de  init boucle for avec reduce
Application de  data filter to map with reduce + includes
Application de  test init plusieurs conditions
Application de  test filter salesrep + buyinggroup
Application de  reduce+includes DONE
Application de  1/2 bases bouton cancelFilters
Application de  relancer filtres avec la bonne data DONE
Application de  bouton annuler + limit stores none + clean code
Utilisation de l'information de l'index pour reconstruire un arbre de base...
M       new_frontend/src/business/App/components/displayMap/index.ts
M       zs_graphql/stores/query.py
Retour à un patch de la base et fusion à 3 points...
Fusion automatique de zs_graphql/stores/query.py
Fusion automatique de new_frontend/src/business/App/components/displayMap/index.ts
CONFLIT (contenu) : Conflit de fusion dans new_frontend/src/business/App/components/displayMap/index.ts
error: Échec d'intégration des modifications.
le patch a échoué à 0037 bouton annuler + limit stores none + clean code
astuce: Utilisez 'git am --show-current-patch' pour visualiser le patch en échec
Resolve all conflicts manually, mark them as resolved with
"git add/rm <conflicted_files>", then run "git rebase --continue".
You can instead skip this commit: run "git rebase --skip".
To abort and get back to the state before "git rebase", run "git rebase --abort".

* **(zerosix) tamara@tamara-OptiPlex-5250-AIO:~/zerosix$ `git rebase --skip`**
Application de  test init map by StatsCard
Utilisation de l'information de l'index pour reconstruire un arbre de base...
M       new_frontend/src/common/components/StatsCard/index.ts
M       new_frontend/src/common/components/StatsCard/template.html
M       new_frontend/yarn.lock
Retour à un patch de la base et fusion à 3 points...
Fusion automatique de new_frontend/yarn.lock
CONFLIT (contenu) : Conflit de fusion dans new_frontend/yarn.lock
Fusion automatique de new_frontend/src/common/components/StatsCard/template.html
Fusion automatique de new_frontend/src/common/components/StatsCard/index.ts
error: Échec d'intégration des modifications.
le patch a échoué à 0005 test init map by StatsCard
astuce: Utilisez 'git am --show-current-patch' pour visualiser le patch en échec
Resolve all conflicts manually, mark them as resolved with
"git add/rm <conflicted_files>", then run "git rebase --continue".
You can instead skip this commit: run "git rebase --skip".
To abort and get back to the state before "git rebase", run "git rebase --abort".

* **(zerosix) tamara@tamara-OptiPlex-5250-AIO:~/zerosix$ `git rebase --continue`**
Application de  bouton annuler + limit stores none + clean code
Application de  header html + css buttons
Application de  icones header droite

* **(zerosix) tamara@tamara-OptiPlex-5250-AIO:~/zerosix$ `git push --force`**
Énumération des objets: 518, fait.
Décompte des objets: 100% (518/518), fait.
Compression par delta en utilisant jusqu'à 4 fils d'exécution
Compression des objets: 100% (489/489), fait.
Écriture des objets: 100% (490/490), 59.59 Kio | 5.42 Mio/s, fait.
Total 490 (delta 338), réutilisés 1 (delta 0)
remote: Resolving deltas: 100% (338/338), completed with 21 local objects.
To github.com:zerosix-com/zerosix.git
 +97b573b5d...9553e5c2e webmapping -> webmapping (forced update)