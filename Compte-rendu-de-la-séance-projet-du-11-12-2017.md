# Réunion du Lundi 12 Décembre 2017

**Créneau** :  10h00 - 13h30

**Objet** : Planification du sprint n°1

**Participants** : Amélie Lupo, Stéphane Nativel

## Résumé de la séance

* **Définition des détails de la map** : quelle taille, quelle forme ? 
* **Réflexion sur la méthode de création de la map** : propre à Unity ou au code ?
* **Réflexion sur le contenu du sprint** : trop maigre pour obtenir un réel incrément de produit ?

## Détail de la séance

Le but de cette première séance de projet fut de planifier le déroulement du premier sprint, à savoir la **création de la map de jeu**. Au cours de notre échange, nous nous sommes mis d'accord sur plusieurs points, et avons fixé des priorités: 

1. **La carte devra être statique**. L'ajout de nouvelles maps ou la génération pseudo-aléatoire d'un chemin pourra éventuellement faire l'objet du dernier sprint, les fonctionnalités citées dans le document d'analyse restant prioritaires. 
2. **La carte sera divisée en cases** : des cases "noeuds" et des cases "chemin". Les premières seront destinées à accueillir les tourelles, et seront donc sensibles au "click" de l'utilisateur. Les secondes seront survolées par les ennemis, et ne pourront pas accueillir de tourelles. 
3. **La taille de la carte** devra être au minimum de 16x16 (soit 128 cases), mais pas plus de 18*18 (324 cases) pour des questions de performances. 

Notre premier travail sera donc de dessiner la map sur Unity, ou de la générer statiquement et d'en faire une classe à part entière. Cette deuxième possibilité semble plus adaptée dans le cas où plusieurs maps seraient proposées. 

La création de la map induira : 

* **Créer les noeuds** : chaque noeud prendra la forme d'un cube (4,1,4) dans un repère (x,y,z). 
* **Créer le chemin** : les virages du chemin auront un angle de 90°, nous utiliserons des rectangles de couleur différente des noeuds. Les points de passage des vagues d'ennemis seront présents à chaque virage.

Nous avons également débattu sur le contenu de ce sprint: la map n'est pas suffisante à elle seule pour constituer un incrément de produit (et comme ce n'est pas le cas, la méthode Agile ne serait pas entièrement respectée). Il est donc possible que nous commencions à implémenter les vagues d'ennemis avant le début du prochain sprint. 

## Planification pour la prochaine séance

1. Création de la map en tant que classe

**Prochaine réunion** : Mercredi 13 Décembre 2017 de 14h00 à 16h00 avec pour objet "**Point sur la map et réflexion sur la fusion des deux premiers sprints si possible**".