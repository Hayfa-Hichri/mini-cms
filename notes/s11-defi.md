# Session 11 - Défi

/mes-articles ne montre que mes articles, brouillons compris : oui / non
oui
Un visiteur qui ouvre /mes-articles arrive sur /connexion : oui / non
oui
Le cookie remember_web_ apparaît quand la case est cochée : oui / non
oui
Les deux nouveaux tests passent et php artisan test est vert : oui / non
oui

Pourquoi partir de $request->user()->posts() plutôt que de Post::where('user_id', $request->user()->id) ?
Avec $request->user()->posts(), le filtre vient de la session, pas de ce que l'utilisateur envoie. Il est donc impossible de le falsifier.
Pourquoi la case remember ne doit-elle pas être dans le tableau passé à Auth::attempt() ?
Chaque clé du tableau (hors mot de passe) devient une condition SQL. remember n'étant pas une colonne de users, la requête plante avec no such column: remember.
