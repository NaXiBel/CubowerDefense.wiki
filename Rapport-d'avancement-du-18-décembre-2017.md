# Contenu final du sprint 1

Nous avons finalement étendu notre sprint au mouvement des ennemis, et à leur méthode de génération sur la map. 

|  Tâche n° | Description | Avancement  | Testé |
|---|---|---|---|
| 1  | Création de la Map  | 100%  | Oui(*) |
| 2  | Affichage d'un ennemi sur la Map  | 100%  | Oui |
| 3  | Cheminement de l'ennemi jusqu'au point d'arrivée | 100%  | Oui(**) | 
| 4  | Génération de plusieurs ennemis | 50% | Oui |
| 5  | Génération de plusieurs vagues distinctes | 20% | Non |

(*) La map ne faisant pas l'objet de collision, seul le bon affichage de la map nous a importé
(**) Un ennemi _i_ part bien du point d'entrée et arrive bien au point final. Sa destruction en atteste. 

Quelques précisions sur les tâches réalisées : 

**Tâche n°1** : la map est finalement statique, et crée depuis Unity (à la main). 

**Tâche n°2** : les ennemis ont une forme 3D basique de boule.

**Tâche n°3** : les ennemis se déplacent de point de passage en point de passage

**Tâche n°4** : plusieurs ennemis sont générés sur la map de façon successive. Une fois générés, ils se suivent le long du chemin. 

**Tâche n°5** : pour l'instant, une seule vague est à l'oeuvre. Elle envoie le même type d'ennemis à l'infini, et détecte la disparition d'un ennemi. 

![](https://image.noelshack.com/fichiers/2017/50/7/1513525818-dem-1-convertimage.png)
![](https://image.noelshack.com/fichiers/2017/50/7/1513525818-dem-2-convertimage.png)
![](https://image.noelshack.com/fichiers/2017/50/7/1513525818-dem-3-convertimage.png)

# Bilan

**Avancement : ** L'objectif de initial de notre sprint a été atteint. La map a été entièrement créée. Ainsi, nous avons pu terminer le déplacement des ennemis, ainsi qu'une partie de leur génération.

**Difficultés: ** L'utilisation basique d'Unity nous empêcherait d'utiliser pleinement le polymorphisme, notamment à cause de l'héritage obligatoire de _Monobehaviour_ pour toute classe utilisant les méthodes _Start()_, _Update()_ et _Instantiate()_ de Unity. Dans le cas actuel, il est impossible d'utiliser l'opérateur **new** pour créer des objets _Enemy_. Ces méthodes ne concernant que l'affichage, nous utiliserons le pattern MVC (Model View Controller). 

# Contenu prévisionnel du sprint 2

|  Tâche n° | Description | Estimation (en j) | 
|---|---|---|
| 1  | Implémenter le modèle MVC pour _Enemy_ | 0,5  |
| 2  | Implémenter la gestion de plusieurs vagues successives  | 0,25  | 
| 3  | Implémenter l'Observateur pour _WaveSpawner_ | 0,25  | 
| 4  | Commencer l'ajout de plusieurs types d'ennemis| 0,5 | 
| 5  | Implémenter la rotation de la tourelle| 0,5 |
