* ### kmean(String nodeSet, String numberOfCentroid, String numberOfInteration, String distanceMeasure)

**nodeSet :**

the name of the group of nodes to be created

**numberOfCentroid :**

the number of desired clusters

**numberOfInteration :**

the number of optimal iterations (usually 100)

**distanceMeasure :**

* "euclidean"
* "manhattan"
* "cosine"
* "bray_curtis"

In the procedure mapped data from mapNodes procedure mapNodeList is used to perform kmean clustering and then passed through kmeanAssign to perform averageSilhouetteCoefficient calculations. 

Correction to be made is that for the two calculations (kmean and silhouette coefficient) different input data: kmean needs X matrix data and silhouette coefficient original data.
