* ### createGraph(String dataPath,String distanceMeasure,Boolean IndexColumn,String graphType,Double epsilon,String sigma,String knn_neighbour)

* ### createGraphFromNodes(String label,String distanceMeasure,String graphType,Double epsilon,String sigma,String knn_neighbour)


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

* true  - if you have index column and if it is the first column
* false - else otherwise


**epsilon:** - epsilon value, a double, used for epsilon graph calculation

**sigma:** - sigma value, an Integer, used for fully connected graph calculation (specify inside string "" in neo4j, will be later converted)

**knn_neighbour:** - k nearest neighbor value, an integer used knn, mutual knn graph ((specify inside string "" in neo4j, will be later converted))

**label:** - the label is the name of the group of nodes already present inside neo4J 