# Session 14 - Défi

Connexion enregistre le jeton toute seule : oui / non
non
Créer un article répond 201 sans copier le jeton : oui / non
non
Le fichier exporté ne contient aucun jeton : oui / non
non

Le dépôt est public. Que risquez-vous si le fichier exporté contient un jeton, et comment l'annuler ?
Quiconque lit ce jeton peut se faire passer pour vous, et il reste valable indéfiniment tant qu'il n'est pas révoqué. On le révoque via /api/logout avec ce même jeton, ou en supprimant sa ligne dans personal_access_tokens
Pourquoi les écritures de l'API passent-elles par les Form Requests et PostPolicy plutôt que par des règles écrites dans Api\PostController ?
Une seule règle, deux accès : modifier la Policy change le comportement du site et de l'API en même temps, sans risque d'incohérence. À reformuler avec vos propres mots dans le README final.