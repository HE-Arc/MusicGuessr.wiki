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



# REST routes (Laravel resources)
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
## Obtention des champs recherché
IMPLEMENTE: NON
| GET              	| /song_field_quantity/            	|
|------------------	|-----------------------------------------------------	|
| Description      	| Cette route permet de connaître la quantité de champ à deviner. |
| Type du résultat 	| JSON                                                	|
| Contrôleur       	| ?                                   	|
| Vue              	|                                                     	|
| Paramètres       	| ?               	|

{<\br>
track_name_letters_nb: 12, <\br>
artist_genres_nb: 4, <\br>
}

## Obtention des musiques dont le nom commence par une string donnée
IMPLEMENTE: OUI
| GET              	| /song_beginning_with/{search_string}            	|
|------------------	|-----------------------------------------------------	|
| Description      	| Obtient les musiques commençant par le string donné 	|
| Type du résultat 	| JSON                                                	|
| Contrôleur       	| RequestController                                   	|
| Vue              	|                                                     	|
| Paramètres       	| Directement dans l'URL: search_string               	|

### Exemple de réponse
[{  
"id":536,  
"spotify_id":"7G6l2FtQyRhQgYgut2I6i8",  
"year":2005,  
"track_name":"As Good As I Once Was",  
"track_popularity":73,  
"album_id":395,  
"artist_id":302,  
"duration_ms":227840,  
"loudness":-4.46,  
"danceability":0.68,  
"energy":0.87,  
"key":5,  
tempo":119.08,  
"acousticness":0.27,  
"speechiness":0.04,  
"artist_name":"Toby Keith",  
"album_name":"Honkytonk University",  
"artist_genres":[  
    {"genre_id":9,  
     "genre_name":"contemporary country"},  
    {"genre_id":10,  
     "genre_name":"country"},  
    {"genre_id":12,  
     "genre_name":"country road"},  
    {"genre_id":205,  
     "genre_name":"classic oklahoma country"}]
},
...]  



## Obtention du tableau de comparaison de musique
IMPLEMENTE: OUI
| GET              	| /comparison_with_answer_song            	|
|------------------	|-----------------------------------------------------	|
| Description      	| Obtient les musiques commençant par le string donné 	|
| Type du résultat 	| JSON                                                	|
| Contrôleur       	| RequestController                                   	|
| Vue              	|                                                     	|
| Paramètres       	| Directement dans l'URL: search_string               	|

### Exemple de réponse

{<br/>
"isSame":false,<br/>
"artist":null,<br/>
"album":null,<br/>
"year":-1,<br/>
"duration_ms":-1,<br/>
"loudness":1,<br/>
"danceability":-1,<br/>
"energy":1,<br/>
"key":-1,<br/>
"tempo":1,<br/>
"acousticness":-1,<br/>
"speechiness":1
}

### Explication de la réponse:
Renvoie un tableau de points communs entre les chansons
Éléments :
- isSame : booléen - vrai si les chansons sont identiques
- artiste : int|null - identifiant de l'artiste si les chansons ont le même artiste, null sinon
- album : int|null - identifiant de l'album si les chansons ont le même album, null sinon
- year: int - 0 en cas de même année, 1 si la réponse est plus récente, -1 si la réponse est plus ancienne
- duration_ms: int - 0 en cas de même durée, 1 si la réponse est plus longue, -1 si la réponse est plus courte
- loudness : int - 0 en cas de même volume sonore, 1 si la réponse est plus fort, -1 si la réponse est plus silencieux
- danceability: int - 0 en cas de même niveau de danseabilité, 1 si la réponse est plus dansable, -1 si la réponse est moins dansable.
- energy: int - 0 en cas de même énergie, 1 si la réponse est plus énergétique, -1 si la réponse est moins énergétique.
- key: int - 0 en cas de même tonalité, 1 si la réponse est dans une tonalité plus élevée, -1 si la réponse est dans une tonalité plus basse.
- tempo : int - 0 en cas de même tempo, 1 si la réponse est plus rapide, -1 si la réponse est plus lente.
- acousticness: int - 0 en cas de même acoustique, 1 si la réponse est plus acoustique, -1 si la réponse est moins acoustique.
- speechiness: int - 0 en cas de même expressivité, 1 si la réponse est plus expressive, -1 si la réponse est moins expressive.

