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
 



### Descriptions des scénarios

![](https://image.noelshack.com/fichiers/2017/50/7/1513532258-enemymoveseq.png)

L'objet de la classe _Enemy_ va appeler la méthode _GetNextWaypoint()_ et récupérer le prochain point de passage auprès de la classe Waypoints. Il s'agit d'un objet de type _Transform_ qui regroupe les informations de position et de rotation de l'objet. A partir de la position du prochain Waypoint, l'objet _Enemy_ va effectuer une translation de 1 * speed chaque seconde en direction de ce dernier. 


![](https://image.noelshack.com/fichiers/2017/50/7/1513533008-waypointsuml.png)

La map étant statique, la classe _Waypoints_ (statique elle aussi) contient un tableau regroupant les points de passages du chemin. L'index du tableau correspond à l'ordre de passage des ennemis : la vague cherchera tout d'abord à atteindre le point d'index 0, puis celui d'index 1, etc ... Du point de vue de Unity, _Waypoints_ est liée à au GameObject Waypoints qui a pour enfants les différents points de passages. 


## Génération des ennemis

### Cas d'utilisation

![](https://image.noelshack.com/fichiers/2017/50/7/1513526881-wavespawner.png)

**Début**: au lancement du jeu, puis un certain nombre de secondes après la fin de la précédente vague (countdown).

**Fin** : après que le dernier ennemi ait été instancié sur la map.

**Interactions**:

* _WaveSpawner_ paramètre chacune des _Wave_ avec une liste associative de types d’ennemis à instancier et leur nombre selon un algorithme .
* _Wave_ instancie chacun des ennemis (_Enemy_) sur la carte en se conformant au paramétrage de _WaveSpawner_


### Description des scénarios

![](https://image.noelshack.com/fichiers/2017/50/7/1513533433-seq-wavespawner.png)

La classe statique _WaveSpawner_ va créer une _Wave_ en paramétrant son contenu (type d'ennemis - pour l'instant il n'y en a qu'un -, et l'effectif de chaque). En fonction du contenu paramétré, l'objet _Wave_ crée à son tour les différents ennemis. Les ennemis de la vague vont alors faire leur chemin sur la map, et une fois arrivés au dernier point de passage en avertisse leur vague d'appartenance avant de se détruire. Nous avons implémenté ceci à l'aide du pattern Observateur. 

Pour l'instant, le pattern ne concerne que _Wave_ et _Enemy_. Nous prévoyons de l'étendre à _WaveSpawner_ pour qu'elle puisse cadencer les successions de vagues, puis de l'étendre aux fonctionnalités faisant l'objet de sprints ultérieurs. 


![](https://image.noelshack.com/fichiers/2017/50/7/1513534554-waveuml2.png)

# Deuxième Sprint

Il commencera le **18 décembre 2017** pour s'étendre jusqu'au **1er janvier 2018**. 

Son objectif sera de pallier aux lacunes que nous avons sur le premier sprint en matière de programmation orientée objet : le fonctionnement "basique" d'Unity ne nous permet pas d'utiliser le polymorphisme comme nous le devrions normalement. Le fait que la majorité des classes, dont _Enemy_ soient rattachées à un GameObject et héritent d'une classe Unity appelée _MonoBehaviour_ (qui permet d'appeler les fonctions _Update()_, _Start()_, _Awake()_ et _Instantiate()_) empêche l'utilisation de l'opérateur _**new**_.

Cette particularité nous posera un sérieux problème lors de l'implémentation des classes IWaveSelector ayant pour rôle de renvoyer le contenu de chaque vague. L'idéal serait de pouvoir faire la chose suivante : 

````
Enemy e1 = new NormalEnemy();
Enemy e2 = new HeavyEnemy();
waveComponents.Add(e1, 10);
waveComponents.Add(e2,20);
````

Implémenter un modèle MVC serait une solution à ce problème : ainsi seule la classe Vue de _Enemy_ hériterait de _MonoBehaviour_. Ce serait une bonne solution car les fonctions _Update()_, _Awake()_, _Start()_ et _Initialise()_ ne sont utiles qu'à des fins d'affichage. De plus, cela augmenterait la lisibilité. 

Une fois cette première tâche réalisée, nous nous pencherons sur les tourelles, leur rotation et leur tir. 

Voici le récapitulatif du deuxième sprint

|  Tâche n° | Description | Estimation (en j) | 
|---|---|---|
| 1  | Implémenter le modèle MVC pour _Enemy_ | 0,5  |
| 2  | Implémenter la gestion de plusieurs vagues successives  | 0,25  | 
| 3  | Implémenter l'Observateur pour _WaveSpawner_ | 0,25  | 
| 4  | Implémenter la rotation de tourelle| 0,5 | 
| 5  | Implémenter le tir | 0,5 |
