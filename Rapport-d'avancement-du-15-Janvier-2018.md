# Contenu final du sprint 2

Nous avons finalement étendu notre sprint au mouvement des ennemis, et à leur méthode de génération sur la map. 

|  Tâche n° | Description | Avancement | Testé |
|---|---|---|---|
| 1  | Implémenter le modèle MVC pour _Enemy_ | 100% | Oui(*) |
| 2  | Implémenter la gestion de plusieurs vagues successives  | 99%  | Oui(**) |
| 3  | Implémenter le MVC pour _Turret_| 100% | Oui |
| 4  | Implémenter la rotation de la tourelle| 100% | Oui(***) |
| 5  | Implémenter la construction et le positionnement de la tourelle par l'utilisateur| 100% | Oui |

(*) L'implémentation MVC de l'ennemi fait tout ce qu'un ennemi sans implémentation du MVC faisait auparavant;

(**) Il manque la destruction des vagues;

(***) Un tourelle cible bien l'ennemi le plus proche jusqu'à ce qu'il sorte de sa range;

Quelques précisions sur le sprint en général : 

Nous n'avons pas jugé nécessaire d'implémenter un observateur entre WaveSpawner et Wave : c'est une relation 1-1. Le fait que WaveSpawner a accès naturellement à la vague (elle la crée) fait qu'elle peut facilement l'observer (ce qui n'est pas le cas de la relation vague - ennemis). 

De plus, nous avons repoussé la création de plusieurs types d'ennemis car cette tâche est plus spécifique et ne participe pas pour l'instant à la construction du "squelette" du jeu. 

Quelques précisions sur les tâches réalisées : 

**Tâche n°1** : Pour les ennemis, seule la classe modèle est abstraite car la gestion des données est le seul comportement différenciant les différents types d'ennemis (points de vie, vitesse, façon de se prendre des dégâts en fonction du type de tir subit). Les parties contrôleur (intelligence du déplacement par exemple), et vue (affichage et intégration au moteur de jeu 3D) ne varient pas. 

**Tâche n°2** : à présent, les vagues sont différenciées. Lorsqu'une vague n'a plus d'ennemis, alors une autre commence. Un oubli de notre part fait que les objets vagues ne sont pas détruits, mais cela sera corrigé au projet sprint. 

**Tâche n°3** : Mêmes remarques que pour la tache n°1 (jusqu'à présent, la situation est susceptible de changer aux prochains sprints)

**Tâche n°4** : La tourelle prend à chaque fois l'ennemi le plus proche à sa portée, et le suit (en pivotant) jusqu'à ce qu'il soit hors de portée. 

Il reste également à faire en sorte à ce que le contrôleur se déconnecte de sa cible une fois celle-ci morte.

**Tâche n°5** : L'utilisateur peut dès à présent construire une tourelle en cliquant sur une case de la map libre (c.a.d ne comportant pas de tourelle). Nous avons pris des modèles 3D libres de droit pour les tourelles en attendant d'en créer sur Blender par nous-mêmes. 

![](https://image.noelshack.com/fichiers/2018/02/7/1515966863-sprint2-1.png)
![](https://image.noelshack.com/fichiers/2018/02/7/1515966862-sprint2-3.png)
![](https://image.noelshack.com/fichiers/2018/02/7/1515966862-sprint2-4.png)
![](https://image.noelshack.com/fichiers/2018/02/7/1515966862-sprint2-5.png)

# Bilan

**Avancement :** L'objectif de initial de notre sprint a été atteint. De plus, nous avons pris l'initiative d'implémenter la construction par l'utilisateur de la tourelle. 

**Difficultés:** Nous nous demandons à quel point nous devons séparer notre code en MVC: notre réponse temporaire est qu'il n'est pas utile pour l'instant de le faire pour une classe si celle-ci ne remplit qu'un ou deux rôle. Par exemple, une Vague (qui n'est pas MVC) ne se charge que de générer les ennemis que le WaveSpawner lui a transmis, alors qu'un ennemi (qui est MVC) doit actualiser ses données, décider où aller (et quand le faire), s'afficher, et mourir quand certaines conditions sont remplies. 

# Contenu prévisionnel du sprint 3

|  Tâche n° | Description | Estimation (en j) | 
|---|---|---|
| 1  | Implémenter le tir des tourelles | 0,5  |
| 2  | Diversifier les ennemis  | 0,1  | 
| 3  | Implémenter la gestion de la génération d'ennemis (la rendre variée)  | 0,25  | 
| 4  | Implémenter la gestion des points de vie de l'ennemi| 0,25 | 
| 5  | Faire une classe statique GameManager (qui regroupera les données générales du jeu)| 0,2 |
| 6  | Implémenter les points de vie utilisateur| 0,2 |
