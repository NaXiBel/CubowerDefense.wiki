
# Description détaillée du projet

L'objectif du projet est d'utiliser les notions de programmation objet, et de mettre en valeur les interactions entre les classes. Afin de satisfaire ces contraintes, le genre du Tower Defense est extrêmement pertinent étant donné que les interactions entre les entités sont nombreuses et autonomes. Les vagues successives d'ennemis doivent atteindre un point d'arrivée, et les tours placées par l'utilisateur doivent les en empêcher. Le joueur a des interactions simples, et peut observer les conséquences de chacune de ses actions sur l'environnement de jeu (placement d'une tourelle, amélioration).

## Mécanismes de jeu

Le jeu se déroulera sur une grille nxn, comportant à minima une case de départ et une case d'arrivée. Les ennemis apparaîtront sur cette première case, et suivront un chemin prédéfini pour atteindre leur objectif. Les tourelles auront pour unique tâche de les en empêcher. Elles seront placées par le joueur, qui aura le choix entre plusieurs catégories. L'utilisation de chaque catégorie de tour aura un avantage et un inconvénient sur un type d'ennemi.  
 
Le nombre de points de vie du joueur est décrémenté à chaque fois qu'un ennemi atteint la case finale. Une fois tombés à zéro, la partie est terminée. La partie n'a à priori pas d'autre fin que l'échec du joueur, les vagues augmentant en difficulté au fur et à mesure. 

## Exigences fonctionnelles

Les interactions entre les différentes classes constituent le point fondamental à faire transparaître. L'environnement de jeu devra être évolutif, ce qui sous-entend que les interactions entre les différentes entités peuvent s'effectuer en toute indépendance vis à vis de l'utilisateur. 

## Exigences non fonctionnelles

A cette fin, nous utiliserons les concepts de la programmation orientée objet : 
* **L'héritage et le polymorphisme** : caractérisé par la présence de plusieurs types de tours, et d'ennemis
* **Les patrons de conception (_design patterns_)** : permettant au programme d'être évolutif et maintenable

De même, nous utiliserons le langage C# qui est orienté objet.

## Interface

Nous utiliserons le moteur de jeu **Unity** qui fournit une bibliothèque 3D, nous permettant de rendre visuelles les interactions entre classes. 

## Prestations complémentaires

En fonction de l'avancée du projet, nous envisagerons de diversifier les différentes entités (map, tours et ennemis). 


# Contraintes

## Temporelles

Le rendu se fera **mi-février 2018**. 

## Humaines

Le projet sera mené en binôme. 

## Techniques

La création d'un jeu sous Unity et en C# constitue une première expérience en la matière.

# Gestion de projet

## Méthode Agile


Nous fonctionnerons en plusieurs sprints de quinze jours à l'issue desquels nous présenterons un incrément du produit, potentiellement livrable.









