* ### createGraph(String dataPath,String distanceMeasure,Boolean IndexColumn,String graphType,Double epsilon,Integer sigma,Integer knn_neighbour)

* ### createGraphFromNodes(String label,String distanceMeasure,String graphType,Double epsilon,Integer sigma,Integer knn_neighbour)


**distanceMeasure :**

"euclideanDistance"
"manhattanDistance"
"canberraDistance"
"cosineSimilarity"
"jaccardCoefficient"
"brayCurtisDistance"

**graphType :** 

"ConnectedGraph"
"EpsilonGraph"
"knnGraph"
"MutualKnnGraph"

**IndexColumn:** true / false 

* true  - if u have index column and if it is the first coulumn
* false - else otherwise


**epsilon:** - epsilon value , a double , used for epsilon graph calculation

**sigma:** - sigma value , an Integer, used for fully connected graph calculation

**knn_neighbour:** - k nearest neighbour value , an integer used knn , mutual knn graph

**label:** - label is the name of the group of nodes already present inside neo4J 