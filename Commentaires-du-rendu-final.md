# Respect du cahier des charges et des spécifications

Nous avons remplis la majorité des tâches de notre cahier des charges. Les fonctionnalités manquantes font partie des fonctionnalités supplémentaires du projet. Nous avions par exemple prévu d'afficher des revues sur les recettes des cocktails, afficher le cocktail du mois, etc... 

# Améliorations
## Modification du DOM

Actuellement, nous générons du HTML en "dur" au lieu d'utiliser les méthodes appropriées. Nous pourrions appeler des méthodes comme *document.createElement("p")* au lieu d'écrire son équivalent en HTML directement.

## Comptes utilisateurs

N'importe qui peut ajouter des ingrédients ou des recettes sans devoir se connecter. Il serait donc plus judicieux de leur demander de se connecter pour pouvoir suivre leurs modifications et de leur permettre d'écrire des revues sur les recettes des autres utilisateurs typiquement. 

## Navigation

La page qui affiche les détails d'un cocktail n'a pas de boutons ou lien qui permet de continuer la navigation. L'utilisateur n'a pas d'autre choix que de revenir sur le menu principal ou de cliquer sur la flèche pour revenir en arrière. Nous aimerions rajouter de l'interaction. 

## Eloquent

Monsieur Visinand nous a fréquemment suggéré d'utiliser Eloquent plutôt que DB pour nos requêtes vers la DB. Nous sommes conscients que cela serait une meilleure solution.

## Simplification du code

Nous avons du code redondant qui pourrait être simplifié.

## Injections et échappement

Nous n'avons pas fait assez de tests pour certifier que de l'injection dans notre Web App n'est pas possible.