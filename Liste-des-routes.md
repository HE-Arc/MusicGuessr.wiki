# Routes Standard
## Page principale

| GET              	| /          	|
|------------------	|------------	|
| Description      	| Affiche la page principale (La page de jeu)  	|
| Type du résultat 	| HTML/CSS   	|
| Contrôleur       	|      -      	|
| Vue              	| game.index 	|

## Connexion
| GET              	| /login                             	|
|------------------	|------------------------------------	|
| Description      	| Affiche le formulaire de connexion 	|
| Type du résultat 	| HTML/CSS                           	|
| Contrôleur       	| LoginController                    	|
| Vue              	| login.index                        	|

| POST             	| /validate_login                       	|
|------------------	|---------------------------------------	|
| Description      	| Valide la connexion de l'utilisateur  	|
| Type du résultat 	| Redirection                           	|
| Contrôleur       	| LoginController                       	|
| Vue              	|                                       	|
| Paramètres       	| username : string p a s sword: string 	|
| Réussite         	|                                       	|
| Echec            	|                                       	|

# Routes resources (CRUD laravel)
- GET /song_requests/create : Page de création d'une proposition de musique (Retourne la vue request.create)
- POST /song_requests : Route de validation de création d'une requête

# Routes AJAX