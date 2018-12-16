# Respect du cahier des charges et des spécifications

Nous avons remplis la majorité des tâches de notre cahier des charges. Les fonctionnalités manquantes font partie des fonctionnalités supplémentaires du projet. Nous avions par exemple prévu d'afficher des revues sur les recettes des cocktails, afficher le cocktail du mois et bien d'autres.

Nous sommes satisfaits du résultat, dans la mesure ou le site est *responsive* et qu'il permet de faire ce pour quoi il a été crée. Nous sommes tout de même conscients du travail supplémentaire qui serait à fournir pour le terminer correctement. Voici d'ailleurs une liste exhaustive des améliorations que nous pourrions apporter.

# Améliorations
## Modification du DOM

Actuellement, nous générons du HTML en "dur" au lieu d'utiliser les méthodes appropriées. Nous pourrions appeler des méthodes comme *document.createElement("p")* au lieu d'écrire son équivalent en HTML directement.

## Comptes utilisateurs

N'importe qui peut ajouter des ingrédients ou des recettes sans devoir se connecter. Il serait donc plus judicieux de leur demander de se connecter pour pouvoir suivre leurs modifications et de leur permettre d'écrire des revues sur les recettes des autres utilisateurs typiquement. 

## Navigation

La page qui affiche les détails d'un cocktail n'a pas de boutons ou lien qui permet de continuer la navigation. L'utilisateur n'a pas d'autre choix que de revenir sur le menu principal ou de cliquer sur la flèche pour revenir en arrière. Nous aimerions rajouter de l'interaction. 

## Eloquent

Monsieur Visinand nous a suggéré d'utiliser Eloquent plutôt que DB pour nos requêtes vers la base de donnée. Nous sommes conscients que cela serait une meilleure solution, cependant le passage a Eloquent nécessite de modifier toutes les requêtes ainsi que de faire des liaisons entre les models ce qui risquait de prendre passablement de temps.

## Simplification du code

Nous avons du code redondant qui pourrait être simplifié.

## Injections et échappement

Nous avons essayé de mettre en oeuvre les pratiques d'empêchement d'injection tels que de l'échappement en Javascript pour éviter le XSS selon les conseils de M. Blanc, cependant il se peut que des éléments d'injections possibles n'aient pas été détecté dans notre Web App.