Ce wiki est une explication de l'implementation de l'algorithme Bafna-Berman-Fujito , paru dans _[V. Bafna, P. Berman, and T. Fujito. A_
_2-approximation algorithm for the undirected feedback vertex set problem. SIAM Journal of Discrete Mathematics, 12(3) :289-297, 1999]_(disponible [ici](https://github.com/Neir/fvs-rapport/blob/master/vfs_bafna.pdf))


## Introduction


Résumé de l'algo, choix d'implémentation, langage java, différentes classes

## Utilitaires
Dans cette partie, nous nous intéressons à la classe [Evaluation.java](https://github.com/mkulish/UPMC-AAGA-FVS/blob/master/src/algorithms/Evaluation.java) qui regroupe différentes méthodes de base pour l'évaluation de l'algorithme.

    ArrayList<Point> neighbor(Point p, ArrayList<Point> vertices)

Pour nos tests, on travail sur un ensemble de points `vertices` et non directement un graph. On considére qu'il y a un arc entre deux points lorsqu'ils sont relativements proches l'un de l'autre (à une distance inférieure à 100 pixels). Cette fonction sert à lister les points voisins du `Point p` (i.e. qui sont reliés à `p` par un arc).

    boolean isValide(ArrayList<Point> origPoints, ArrayList<Point> fvs)

Cette méthode sert à vérifier que notre ensemble de points à supprimer `fvs` vérifie bien une solution valide dans l'ensemble de points `origPoints` du graph de test, c'est à dire que les points restants (`origPoints` - `fvs`) ne forment pas de cycle entre eux. On peut aussi utiliser cette méthode pour trouver des cycles sur des sous-ensemble de points du graph.

## Graph

    class Graph extends HashMap<Point, ArrayList<Point>>

On utilise un objet graph pour représenter notre nuage de points. Le graph est une hashMap contenant une liste de ces points ainsi que la liste des voisins de chacun de ces points.

Cette classe réalise un certain nombre d'opérations primaires sur un graph : 
- `boolean delet(Point point)` qui supprime `point` du graph;
- `int degre(Point p)` qui compte le nombre de voisin du point `p`.

Les autres méthodes sont directements liés à l'implementation de l'algorithme Bafna-Berman-Fujito.

    ArrayList<Point> findSemidisjointCycle()



## Bafna-Berman-Fujito

