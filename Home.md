Ce wiki est une explication de l'implementation de l'algorithme Bafna-Berman-Fujito , paru dans _[V. Bafna, P. Berman, and T. Fujito. A_
_2-approximation algorithm for the undirected feedback vertex set problem. SIAM Journal of Discrete Mathematics, 12(3) :289-297, 1999]_(disponible [ici](https://github.com/Neir/fvs-rapport/blob/master/vfs_bafna.pdf))

## Introduction :
Résumé de nos choix d'implémentation, langage java, différentes classes

## Utilitaires :
Dans cette partie, nous nous intéressons à la classe [Evaluation.java](https://github.com/mkulish/UPMC-AAGA-FVS/blob/master/src/algorithms/Evaluation.java) qui regroupe différentes méthodes de base pour l'évaluation de l'algorithme.

    boolean isValide(ArrayList<Point> origPoints, ArrayList<Point> fvs)    
