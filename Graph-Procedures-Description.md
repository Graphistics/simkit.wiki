* ### createGraphFromCsv(String data_path,String distance_measure,String graph_type,String parameter,String remove_column)

* ### createGraphFromNodes(String label,String distance_measure,String graph_type,String parameter ,String remove_column)


**distanceMeasure :**

* "euclidean"
* "manhattan"
* "canberra"
* "cosine"
* "jaccard"
* "bray_curtis"

**graphType:** 

* "full"
* "eps"
* "knn"
* "mknn"


**parameter:** 
       

       - sigma value, an Integer, used for fully connected graph calculation (specify inside string "" in neo4j, will be later converted) - integer
       - k nearest neighbor value, an integer used knn, mutual knn graph (specify inside string "" in neo4j, will be later converted) - integer
       - epsilon value, a double, used for epsilon graph calculation - double 
       - remove_column, a string of columns to be separated as coma-separated values, eg: "points,class"

**label:** - the label is the name of the group of nodes already present inside neo4J 