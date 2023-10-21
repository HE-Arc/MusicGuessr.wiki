# Routes Standard
## Page principale
IMPLEMENTE: OUI
| GET              	| /          	|
|------------------	|------------	|
| Description      	| Affiche la page principale (La page de jeu)  	|
| Type du résultat 	| HTML/CSS   	|
| Contrôleur       	|      -      	|
| Vue              	| game.index 	|

## Connexion
IMPLEMENTE: NON
| GET              	| /login                             	|
|------------------	|------------------------------------	|
| Description      	| Affiche le formulaire de connexion 	|
| Type du résultat 	| HTML/CSS                           	|
| Contrôleur       	| LoginController                    	|
| Vue              	| login.index                        	|

IMPLEMENTE: NON
| POST             	| /validate_login                       	|
|------------------	|---------------------------------------	|
| Description      	| Valide la connexion de l'utilisateur  	|
| Type du résultat 	| Redirection                           	|
| Contrôleur       	| LoginController                       	|
| Paramètres       	| username : string ; passsword: string 	|
| Réussite              | Redirection vers /          |
| Echec                 | Redirection vers /login



# Routes resources (CRUD laravel)
## Users
IMPLEMENTE: NON
| GET              	| /users/create                       	|
|------------------	|-------------------------------------	|
| Description      	| Affiche le formulaire d'inscription 	|
| Type du résultat 	| HTML/CSS                            	|
| Contrôleur       	| UserController                      	|
| Vue              	| user.create                         	|

IMPLEMENTE: NON
| POST             	| /users/                                          	|
|------------------	|--------------------------------------------------	|
| Description      	| Affiche le formulaire d'inscription              	|
| Type du résultat 	| Redirection                                      	|
| Contrôleur       	| UserController                                   	|
| Paramètres       	| username: string ; password : string 	|
| Réussite         	| Redirection vers /                     	        |
| Echec            	| Redirection vers /users/create                        |


## Song Requests
IMPLEMENTE: OUI
| GET              	| /song_requests/create                           	|
|------------------	|-------------------------------------------------	|
| Description      	| Affiche le formulaire de proposition de musique 	|
| Type du résultat 	| HTML                                            	|
| Contrôleur       	| RequestController                               	|
| Vue              	| request.create                                  	|
| Paramètres       	|                                                 	|
| Réussite         	|                                                 	|
| Echec            	|                                                 	|

IMPLEMENTE: OUI
| POST             	| /song_requests                          	|
|------------------	|-----------------------------------------	|
| Description      	| Valide le formulaire de proposition     	|
| Type du résultat 	| Redirection                             	|
| Contrôleur       	| RequestController                       	|
| Vue              	|                                         	|
| Paramètres       	| song_name: string ; artist_name: string 	|
| Réussite         	| Redirection /                           	|
| Echec            	| Redirection /song_requests/create       	|

# Routes AJAX
## Obtention des musiques dont le nom commence par une string donnée
IMPLEMENTE: OUI
| GET              	| /get_song_beginning_with/{search_string}            	|
|------------------	|-----------------------------------------------------	|
| Description      	| Obtient les musiques commençant par le string donné 	|
| Type du résultat 	| JSON                                                	|
| Contrôleur       	| RequestController                                   	|
| Vue              	|                                                     	|
| Paramètres       	| Directement dans l'URL: search_string               	|
| Réussite         	| #TODO                                               	|
| Echec            	| #TODO                                               	|

## Obtention du tableau de comparaison de musique
IMPLEMENTE: OUI
| GET              	| /song_beginning_with/{search_string}            	|
|------------------	|-----------------------------------------------------	|
| Description      	| Obtient les musiques commençant par le string donné 	|
| Type du résultat 	| JSON                                                	|
| Contrôleur       	| RequestController                                   	|
| Vue              	|                                                     	|
| Paramètres       	| Directement dans l'URL: search_string               	|
| Réponse exemple       | [
{
"id":51,<br />
"spotify_id":"4cKGldbhGJniI8BrB3K6tb",<br />
"year":2000,"track_name":"Everything You Want",<br />
"track_popularity":65,"album_id":46,"artist_id":44,"duration_ms":257067,"loudness":-6.39,"danceability":0.64,"energy":0.76,"key":3,"tempo":93.9,"acousticness":0.05,"speechiness":0.03}, ...]                                              	|
| Echec            	| [] (tableau vide)|