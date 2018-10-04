# Arc'ocktail - Cahier des charges

## Introduction
Le principe de cette application est de proposer à l'utilisateur une liste de cocktails faisable au moyen d'alcool qu'il a à disposition. Il peut choisir parmi une liste d'alcool pré-défini. L'application ira chercher quels sont les cocktails compatible.

## Frameworks et ressources

* Laravel 5.7 / Php 7.1 
* Easy PHP / Wamp
* Serveur de déploiement (à définir)
* Github

## Inspiration

Le site www.cocktails-faciles.fr possède des fonctionnalités similaires à ce que nous désirons implémenter. 

![](https://i.imgur.com/HLDKQbR.png)

## Remplissage de la base de donnée
Puisque le site devra posséder un assez grand nombre de cocktails, il est judicieux d'implémenter une simple interface de création de cocktails / ingrédients pour l'administrateur.

## Liste d'ingrédients

L'utilisateur à accès à une base d'ingrédients tels que des alcools ou des jus de fruits divers. Il pourra sélectionner les ingrédients qu'il à a sa disposition afin de concevoir ses cocktails. 

* Tableau d'ingrédients avec pour chacun une image et un nom
* Informations (% alcool par exemple)
* Bouton de recherche pour combiner la selection totale

## Propositions de cocktails

Une fois la liste d'ingrédients terminée, le programme va essayer de combiner les ingrédients fournis afin d'afficher à l'utilisateur les cocktails qu'il peut concevoir avec ce qu'il a à disposition. Le résultat sera égalemment affiché dans un tableau.

* Tableau de cocktails avec pour chacun une image et un nom * Recette et détails accessibles en cliquant sur le cocktail
* Tableau trié selon le pourcentage de satisfaction de la liste d'ingrédients (100% des ingrédients avant 80% par exemple)
* Certain cocktails proposeront une alternative si jamais il ne manque que certains ingrédients à l'utilisateur (Remplacer le Coca Cola par du Pepsi par exemple)

## Cocktail du moment

Des propositions de cocktails populaires seront affichées à l'accueil du site.

## Volumes et quantités

Toutes les quantités utiliseront le système international. Elles seront surtout affichées en centilitres. 




