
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

La méthode Agile nous parait adaptée, car elle permet une implémentation directe à partir d'une première ébauche de la partie conception. Cette approche est par ailleurs plus facilement applicable sur une petite équipe: la nôtre étant composée de deux personnes.

Elle consiste pour chaque groupe de fonctionnalités à : 

1. Faire une ébauche de la partie conception
2. Commencer à coder
3. Avoir un échange avec le client 
4. Affiner le produit en conséquence dans le cycle suivant ("_**goto 1**_")

L'implémentation se fera par cycles au cours desquels nous affinerons les diagrammes de conception de chaque partie fonctionnelle du projet. Nous fonctionnerons en plusieurs sprints de **quinze jours** à l'issue desquels nous présenterons un incrément du produit, potentiellement livrable. Ensuite en fonction des retours, nous tiendrons compte des remarques pour le cycle suivant. 

## Objectifs des sprints 

Les différentes étapes sont susceptibles d'être légèrement modifiées au cours du projet, notamment en fonction du temps et de notre avancée.

| **Étapes clés**  | **Descriptif**  | **Date de début**  |  **Date de fin** |   
|:---:|:---:|:---:|:---:|
| 1  | Génération de la Map | 2/12/2017  | 17/12/2017  | 
| 2  | Ennemis et vagues d'ennemis  | 18/12/2017   | 1/01/2018   | 
| 3  | Tours et interactions avec les ennemis  |  2/01/2018 | 16/01/2018 |
| 4  | GUI, shop, gestion points de vie et argent | 17/01/2018 | 31/01/2018|  
| 5  | Enrichissement des mécaniques de jeu | 1/02/2018 | 15/02/2018 |

## Analyse des risques

| **No**  | **Descriptif**  | **Evaluation**  | 
|:---:|:---:|:---:|
| 1  | Le projet n'est pas complet ou ne fonctionne pas | Critique  |
| 2  | Les fonctionnalités implémentées ne correspondent pas à celles attendues | Moyen | 
| 3  | Les délais ne sont pas respectés |  Moyen |
| 4  | Le livrable ne fonctionne pas sur le matériel de démonstration | Faible | 


# Annexes

Cette partie présente nos premières ébauches en matière de conception.

## Diagramme de classe

![Diagramme de classes](https://image.noelshack.com/fichiers/2017/49/1/1512397563-diag-class.jpg)

Ce diagramme sera l'objet de nos premiers sprints. Même s'il représente l'idée globale que nous nous faisons de la structure du programme concernant les interactions entre les différents objets, il sera très probablement amené à évoluer au cours des différents sprints. 

## Diagramme de cas d'utilisation

![Diagramme de cas d'utilisation](https://image.noelshack.com/fichiers/2017/49/1/1512399624-usecasediagram1.jpg)

Il illustre les interactions principales de l'utilisateur avec le jeu. Le joueur aura des interactions limitées, jouant un rôle de "superviseur". Il pourra gérer les tours (les acheter, les supprimer ou bien les faire évoluer) à l'aide d'une boutique simple. Il aura également la possibilité de stopper le jeu, puis de le reprendre après. 

# Livrables

## Code source

Une archive zip sera transmise contenant l'ensemble des fichiers du projet (ou l'ensemble des fichiers du répertoire dédié au projet de Unity). Le code source sera également accessible sur Github, et régulièrement mis à jour en fonction de notre avancement. Le code sera également documenté. 

## Exécutable

L'exécutable du projet sera également fourni, et contiendra le ".exe", ainsi que les différentes ressources nécessaires à son exécution (.dll etc ...). 

## Documents annexes

Un certain nombre de documents seront livrés : 

* Le document d'analyse que voici
* Les rapports d'avancement du 18/12/2017 et 15/01/2018
* Les documents de conception 
* Les documents finaux à rendre pour mi-février

A l'issue de chaque sprint les documents d'analyse seront complétés avec les diagrammes UML correspondant à la partie que nous aurons implémentée.

## Achèvement d'un sprint

Un "**Produit Minimum Viable**" (ou incrément de produit) sera présenté à la fin de chaque sprint. Celui sera capable de représenter les interactions entre plusieurs classes à l'aide des notions de programmation orientée objet (héritage, polymorphisme ...), et sera perfectionné au fil des sprints suivants. 
