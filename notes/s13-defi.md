# Session 13 - Défi

/api/posts/3 affiche tags avec des noms : oui / non
oui
/api/posts ne contient aucun body, /api/posts/3 en contient un : oui /non
oui
Aucune LazyLoadingViolationException : oui / non
oui

Pourquoi ne pas envoyer body dans la liste, et qui en profite ?
Une liste sans body est plus légère et plus rapide à charger, pour le client comme pour le serveur. Le contenu complet n'arrive qu'à l'ouverture d'un article.
Un brouillon renvoie 403. Quel avantage aurait un 404 pour un brouillon ?
Avec un 404, impossible de deviner qu'un brouillon existe à cet identifiant, alors qu'un 403 le révèle. Le site reprend la même décision que l'API (403, session 12) : PostPolicy centralise la règle et la fait respecter à la fois sur le site et sur l'API