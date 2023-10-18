# Routes Standard
## Page principale

| GET              	| /          	|
|------------------	|------------	|
| Description      	| Affiche la page principale (La page de jeu   	|
| Type du résultat 	| HTML/CSS   	|
| Contrôleur       	|            	|
| Vue              	| game.index 	|
| Paramètres       	|            	|
| Réussite         	|            	|
| Echec            	|            	|


- GET /login : Page de connexion (Retourne la vue user.login)
- POST /validate_login : Route de validation de connexion (Fonction login de UserController)

# Routes resources (CRUD laravel)
- GET /song_requests/create : Page de création d'une proposition de musique (Retourne la vue request.create)
- POST /song_requests : Route de validation de création d'une requête

# Routes AJAX