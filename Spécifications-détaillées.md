# Introduction

Ce document présente un à un les objectifs et les détails aussi bien que possible.

# Objectifs principaux

## Valider l’entrée du joueur

Afin d'éviter que l'utilisateur entre une musique ne faisant pas partie de la base de données de l'application, un système de validation sera mis en place. Concrètement, lorsque l'utilisateur va commencer d'écrire son titre, une liste déroulante va s'ouvrir avec les musiques qui "matcheront" le titre. Cela permet à l'utilisateur d'entrer uniquement des musiques recensées, mais également de sélectionner la bonne musique, si deux musiques ont le même titre mais des artistes différents.

## Comparer le titre proposé avec la musique du jour pour identifier les points communs

Une fois l'input de l'utilisateur validé, l'application se chargera d'analyser la proposition avec la musique à trouver afin d'en déduire les points en communs. Voici une liste des quelques critères de comparaison que nous pourrions mettre en place (liste non exhaustive):
- Titre de la musique
- Artiste
- Année de sortie
- Album
- Genre de l'artiste
- Temps de la musique

## Afficher au joueur les points communs entre les deux titres

Une fois les points communs identifiés, trouver un moyen visuel et intuitif pour indiquer à l'utilisateur les points en commun entre le titre proposé et le titre à deviner.

## Tant que la musique n’a pas été découverte, demander au joueur d’en proposer une nouvelle

Si l'utilisateur fait une tentative en vain, indiquer à l'utilisateur de refaire une proposition. Par exemple avec un effet visuel sur le champ de recherche, et redonner automatiquement le focus sur ce champ.

## Proposer d’écouter la musique du jour à l'utilisateur en cas de réussite

Lorsque l'utilisateur trouve la musique, ce dernier aura la possibilité d'écouter un extrait de cette musique. Cela prendra soit la forme d'une pop-up, soit d'une nouvelle page dédiée.

## Recommencer le jeu avec une musique aléatoire

Afin de prolonger le temps d'engagement de l'utilisateur, l'application proposerait de deviner une nouvelle musique. Ainsi, l'utilisateur quittera l'application lorsqu'il se sera lassé de deviner des musiques.

## Formulaire permettant à l’utilisateur de faire une proposition de musique

Afin de respecter la consigne "1 page pour enregistrer de nouvelles données", nous aurions une page dans l'application avec un formulaire permettant à tout un chacun de faire une proposition d'ajout de musique. Ce formulaire introduirait les données dans une table dédiée (requested_songs par ex.).

# Objectifs secondaires

## Inscription d’un nouvel utilisateur

Permettre à un utilisateur de l'application de s'enregistrer.

## Connexion au compte utilisateur

Permettre à un utilisateur de se connecter à son compte.

## Ajouter des statistiques de l’utilisateur

Pour le MVP (Minimum Viable Product), un système de gestion d'utilisateur n'est pas nécessaire. Cependant, si nous ne prenons pas cela en compte dès le début du projet, l'amélioration de l'application pourrait être fastidieuse par la suite. Nous préférons donc mettre en place ce système dès le début afin d'avoir de solides bases pour, au besoin, développer ce côté de l'application. Par conséquent, pour justifier un minimum cet ajout d'utilisateur, nous afficherions quelques statistiques du joueur comme par exemple la moyenne des coups d’essai, meilleur combo,…

## Afficher les propositions précédentes

Afin que l'utilisateur ne propose pas plusieurs fois la même musique, l'application afficherait ces précédentes tentatives.

## Aider l’utilisateur s'il ne trouve pas la réponse, sous forme d’indices ou de lettres

Nous sommes bien conscients que deviner une musique pourrait s'avérer très fastidieux. Pour aider le joueur, un système d'aide serait mis en place sous la forme d'indices ou de lettres révélées.

## Avoir une excellente expérience utilisateur

Nous souhaitons avant tout que l'utilisateur aie une bonne expérience en devinant les musiques. C'est pour cela que nous voulons mettre au centre de nos idées, l'expérience utilisateur.

# Objectifs tertiaires

Ces objectifs présents sont là à titre indicatif. Ils n'ont pas été prévus dans le développement de base de l'application. Dans le cas où nous voudrions améliorer le projet, ou simplement ajouter des fonctionnalités si le temps nous le permet, cela peut nous donner des voies de réflexion.

## Éviter de reproposer à l’utilisateur 2x la même musique

Mettre en place un historique pour éviter qu'un utilisateur aie 2x la même musique en l'espace de peu de temps.

## Offrir des récompenses et des badges aux meilleurs utilisateurs

Dans un esprit de "serious games", mettre en place un système de badge pourrait fidéliser les joueurs et ainsi les aider à élargir leur culture musicale.

## Système de ranking entre joueurs

Dans la même idée que l'objectif précédent, mettre en place un système de ranking motiverait les joueurs à se dépasser.
