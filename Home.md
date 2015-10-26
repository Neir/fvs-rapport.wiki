Ce wiki est une explication de l'implementation de l'algorithme Bafna-Berman-Fujito codé en Java, paru dans _[V. Bafna, P. Berman, and T. Fujito. A_
_2-approximation algorithm for the undirected feedback vertex set problem. SIAM Journal of Discrete Mathematics, 12(3) :289-297, 1999]_([disponible ici](https://github.com/Neir/fvs-rapport/blob/master/vfs_bafna.pdf)).
Cette algorithme fourni une solution très satisfaisante au problème Feedback Vertex Set (fvs) dans un graph non orienté se basant sur la recherche de cycles semi-disjoints.

## Utilitaires
Dans cette partie, nous nous intéressons à la classe [Evaluation.java](https://github.com/mkulish/UPMC-AAGA-FVS/blob/master/src/algorithms/Evaluation.java) qui regroupe différentes méthodes de base pour l'évaluation de l'algorithme.

    ArrayList<Point> neighbor(Point p, ArrayList<Point> vertices)

Pour nos tests, on prend en entrée un ensemble de points `vertices` et non directement un graph. On considére qu'il y a un arc entre deux points lorsqu'ils sont relativements proches l'un de l'autre (à une distance inférieure à 100 pixels). Cette fonction sert à lister les points voisins du `Point p` (i.e. qui sont reliés à `p` par un arc).

    boolean isValide(ArrayList<Point> origPoints, ArrayList<Point> fvs)

Cette méthode sert à vérifier que notre ensemble de points à supprimer `fvs` vérifie bien une solution valide dans l'ensemble de points `origPoints` du graph de test, c'est à dire que les points restants (`origPoints` - `fvs`) ne forment pas de cycle entre eux. On peut aussi utiliser cette méthode pour trouver des cycles sur des sous-ensemble de points du graph.

## Graph

    class Graph extends HashMap<Point, ArrayList<Point>>

On utilise un objet [Graph.java](https://github.com/mkulish/UPMC-AAGA-FVS/blob/master/src/algorithms/Graph.java) pour représenter notre nuage de points. Le graph est une hashMap contenant une liste de ces points ainsi que la liste des voisins de chacun de ces points.

Cette classe réalise un certain nombre d'opérations primaires sur un graph : 
- `boolean delet(Point point)` qui supprime `point` du graph;
- `int degre(Point p)` qui compte le nombre de voisin du point `p`.

Les autres méthodes sont directements liés à l'implementation de l'algorithme Bafna-Berman-Fujito.

    ArrayList<Point> findSemidisjointCycle()

Cette méthode renvoie la liste des points appartenant à un cycle semi-disjoint ou null si le graph ne contient aucun cycle semi-disjoint.

    int countException(List<Point> points)

Cette méthode compte le nombre de points du graph ayant un degrés suppérieur à 2.

    void cleanup()

cleanup ne garde que les points du graph ayant au moins 2 voisins et supprime les autres.

## Bafna-Berman-Fujito

Les fonctions suivantes sont implémentées dans la classe [DefaultTeam.java](https://github.com/mkulish/UPMC-AAGA-FVS/blob/master/src/algorithms/DefaultTeam.java)

	public ArrayList<Point> compute(ArrayList<Point> points){
		ArrayList<Point> F=new ArrayList<>();
		HashMap<Point, Double> w=new HashMap<>();
		Stack<Point> stack=new Stack<>();
		
		//Initialisation des poids a 1
		for(Point p:points){
			w.put(p, 1.0);
		}
		
		Evaluation eval= new Evaluation();
		//Construction du graphe en fonction de l'évalution eval
		Graph g=new Graph(points,eval);

		g.cleanup();

		while(!g.keySet().isEmpty()){
			
			ArrayList<Point> C=g.findSemidisjointCycle();
			ArrayList<Point> V=new ArrayList<>(g.keySet());
			
			if(C!=null){//Application dans le cas d'un cycle semidisjoint
				Double l=minW(C, w, g,0);

				for(Point u:C){
					w.put(u, w.get(u)-l);
				}
				
			}else{//Application dans le cas où il n'y à pas de cycle semidisjoint
				Double l=minW(new ArrayList<>(g.keySet()), w, g, 1);
				
				for(Point u:V){
					w.put(u, w.get(u)-l*(g.degre(u)-1.0));
				}
			}
			
			//On enlève tout les points de poids un
			for(Point u:V){
				if(w.get(u)<=0.0){
					g.delect(u);
					F.add(u);
					stack.push(u);
				}
			}
			g.cleanup();
		}
		
		//On rafine la liste des points enlevés
		while(!stack.isEmpty()){
			Point u=stack.pop();
			F.remove(u);
			if(!eval.isValide(points, F))
				F.add(u);
		}

		return F;
	}

La fonction compute est le coeur de l'implémentation de l'algorithme Bafna-Berman-Fujito, elle exploite toutes les méthodes décrites précédemment et renvoie une solution au problème Feedback Vertex Set.
Elle prend en paramètre la liste des points à traiter. On commence par construire un graph à partir de ces points et on initialise leur poids à 1.0.
On utilise la fonction `cleanup()` sur le graph g pour ne garder que les points ayant plusieurs voisins. Ensuite, tant que g contient encore des points, on recherche si il existe un cycle semi-disjoint dans g et on pondère chaque point en fonction du résultat.
On liste les points qui ont un poids inférieur ou égal à 0 en vu de les supprimer.
Pour finir, on supprime un à un les points révélés par l'algorithme jusqu'à ce que l'on obtienne une solution valide (lorsque l'on s'est débarrassé de tous les cycles), certains points à supprimer seront donc concervés.


	 public ArrayList<Point> calculFVS(ArrayList<Point> points) {
		ArrayList<Point> Fmin=null;
		ArrayList<Point> Fcourant;
		int min=Integer.MAX_VALUE;
		
		for(int i=0;i<points.size() || min>78;i++){
			Collections.shuffle(points);
			Fcourant=compute(points);
			if(Fcourant.size()<min){
				min=Fcourant.size();
				Fmin=Fcourant;
			}
			
		}
		return Fmin;
	}

On relance l'algorithme de calcule du fvs sur une liste de points mélangés afin d'observer d'autres solutions possibles et de récupérer la meilleure.