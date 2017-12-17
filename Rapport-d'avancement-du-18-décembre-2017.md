# Contenu final du sprint 1

Nous avons finalement étendu notre sprint au mouvement des ennemis, et à leur méthode de génération sur la map. 

|  Tâche n° | Description | Avancement  | 
|---|---|---|
| 1  | Création de la Map  | 100%  |
| 2  | Affichage d'un ennemi sur la Map  | 100%  | 
| 3  | Cheminement de l'ennemi jusqu'au point d'arrivée | 100%  | 
| 4  | Génération de plusieurs ennemis | 50% | 
| 5  | Génération de plusieurs vagues distinctes | 20% |

Quelques précisions sur les tâches réalisées : 

**Tâche n°1** : la map est finalement statique, et crée depuis Unity (à la main). 

**Tâche n°2** : les ennemis ont une forme 3D basique de boule.

**Tâche n°3** : les ennemis se déplacent de point de passage en point de passage

**Tâche n°4** : plusieurs ennemis sont générés sur la map de façon successive. Une fois générés, ils se suivent le long du chemin. 

**Tâche n°5** : pour l'instant, une seule vague est à l'oeuvre. Elle envoie le même type d'ennemis à l'infini, et détecte la disparition d'un ennemi. 

![](https://image.noelshack.com/fichiers/2017/50/7/1513525818-dem-1-convertimage.png)
![](https://image.noelshack.com/fichiers/2017/50/7/1513525818-dem-2-convertimage.png)
![](https://image.noelshack.com/fichiers/2017/50/7/1513525818-dem-3-convertimage.png)


# Cahier de conception sprint 1

## Map

La Map est réalisée à l'aide de Unity. Elle se décompose en 128 cases (représentées par des cubes de dimension xyz(4,1,4). 
Elle présente un point d'entrée, et un point d"arrivée.

## Ennemi

Le type d'ennemi basique fabriqué pour les besoins de ce premier sprint est une boule rouge. Elle est stockée en tant que _Prefab_ dans un fichier ressource pour pouvoir être généré dynamiquement

## Mouvement de l'ennemi

### Cas d'utilisation

![](https://image.noelshack.com/fichiers/2017/50/7/1513526673-enemymove.png)

**Début** : à l’instanciation d’un ennemi sur la carte depuis le point d’entrée.

**Fin** : jusqu’à ce qu’il atteigne le dernier Waypoint ou soit détruit.

**Interactions** :

* _Enemy_ va tout d’abord trouver le prochain Waypoint
* Puis _Enemy_ s’y dirigera en ligne droite.
* Les précédentes actions sont répétées jusqu’à ce qu’il n’y ait plus de Waypoint à atteindre ou que l’_Enemy_ soit détruit.
 



### Séquence

![](https://image.noelshack.com/fichiers/2017/50/7/1513526673-enemymoveseq.png)

### Classes

![](https://image.noelshack.com/fichiers/2017/50/7/1513526673-waypointsuml.png)


## Génération des ennemis

### Cas d'utilisation

![](https://image.noelshack.com/fichiers/2017/50/7/1513526881-wavespawner.png)

**Début**: au lancement du jeu, puis un certain nombre de secondes après la fin de la précédente vague (countdown).

**Fin** : après que le dernier ennemi ait été instancié sur la map.

**Interactions**:

* _WaveSpawner_ paramètre chacune des _Wave_ avec une liste associative de types d’ennemis à instancier et leur nombre selon un algorithme .
* _Wave_ instancie chacun des ennemis (_Enemy_) sur la carte en se conformant au paramétrage de _WaveSpawner_


### Séquence

![](https://image.noelshack.com/fichiers/2017/50/7/1513526881-seq-wavespawner.png)

### Classes

![](https://image.noelshack.com/fichiers/2017/50/7/1513526881-waveuml2.png)

