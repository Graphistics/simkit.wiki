# Initial Neo4j setup

Our Aim is To enable user-defined graph procedures for spectral clustering of graph data models in Neo4j. We extend this from the already available Decision Tree Plugin (DTP). The initial steps to set up the DTP plugin in Neo4j Desktop are explained below.

###  Generation of the jar file. 

Clone the DTP repository to the local system.([DTP-Plugin](https://github.com/clumsyspeedboat/Decision-Tree-Neo4j))

With Maven installed, a jar file can be generated with the command `mvn clean install` in the terminal of the IDE used(Intellij, Eclipse).

Changes to be made before generating, the jar file:

* change the password inside the methods which enable the plugin to connect to Neo4j. This password should be a minimum of 8 characters long.

![jar_generation](https://github.com/abhivanth/java-practice/blob/main/images/DTP_Jar_generation.PNG)

Password change in all required methods

![password_change](https://github.com/abhivanth/java-practice/blob/main/images/password_change.PNG)

###  Neo4j Desktop Install and Setup

Download the neo4j Desktop from its website ([Neo4j Desktop](https://neo4j.com/download/)) and install it.

step to follow after installing to set a local DBMS:

*  Open the Neo4j Desktop application and click 'Add', under the pop-down menu click 'Local DBMS'.
*  A create menu will be opened, with the options of the database name, password, and version.
*  Version number should be '4.3.2', set a password of your choice(same as the one used inside of the methods of the plugin) and click "Create".
*  Click on the "3" dots in the newly created local Dbms and click "Open folder".
*  Open the "Plugins" folder and add the generated Jar file(DTP).
*  Open the "Import" folder and add all Data-related files(Testing set, Training set, etc...).

![localDbms](https://github.com/abhivanth/java-practice/blob/main/images/neo4jVersion.PNG)

![dbmsFolders](https://github.com/abhivanth/java-practice/blob/main/images/DbmsFolders.PNG)





