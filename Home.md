 the project OOP_EX2 is an exercise in java OOP. 
the project dabbles in directed weighted graph and their representation in code
. but the main focus of the project is, the java application of Ex2. 
the program is a game in which a group of "agents" are trying to catch as many "
Pokémon", which all those elements are scattered on the graph we built.
 the aim of this project is to find an algorithm in which the agents could catch
 as many Pokémon as possible in a defined time frame, 
while making minimal movements (which are represented
 as calls to the games server). the project is also utilizing GUI to present the game
 to the user, in addition to printing the result in the command line
 if the user runs the application on it.

# Ex2 Structure
the application is made of a collection of pre build libraries, 
which are responsible of connecting the game to it's server and uploading 
the users scores. in addition the the libraries also provide frameworks for 
many of the GUI elements the game components of agents and Pokémon 
objects. in addition the rest of the code is responsible for the algorithm and 
is the objective of the project.

# Algorithmic
# Agents
Each agent is at the beginning of the game on the side of a Pokemon so that
 he can eat a Pokemon on his first move, thus raising a final score (saving moves).
Each agent uses the shortest path algorithm to find the shortest path to
 the Pokemon: Each agent searches for the Pokemon that wants to eat through
 the shortest path function, and so goes to eat the Pokemon
 with the shortest (closest) path, thus saving moves.
Each agent is an object in itself.

# moveAgants
Go through the agents and send each agent of the shortestpath function
 that returns the shortest and most worthwhile route (returns the route as a list),
 then the agent starts moving step by step through the list until he reaches the
 Pokemon destination (reaching the Pokemon destination means he ate the 
Pokemon Seth ), Then repeat the same iteration to direct the agent on which
 route to go and which Pokemon to eat now so that we also keep every small
 (smallest) amount of movement.

# path
Decides which Pokemon the agent should eat through the shortestpath 
function (DWGraph_Algo) which passes it in the shortest way.

# Ex2 class
although its mainly a utility class to launch the game, in the initialization of the game, the class searches where to place the agents far apart and right next to a Pokémon to reduce movement distance.

with the current algorithms the score of the game are:
* level 0: moves 298 / grade 162
* level 1 :moves 594 / grade 585
* level 2: moves 297 / grade 274
* level 3: moves 594 / grade 600
* level 4: moves 297 / grade 323
* level 5: moves 595 / grade 721
* level 6: moves 298 / grade 79
* level 7: moves 595 / grade 387
* level 8: moves 297 / grade 85
* level 9: moves 595 / grade 510
* level 10: moves 297 / grade 159
* level 11: moves 590 / grade 2008
* level 12: moves 298 / grade 79
* level 13: moves 594 / grade 327
* level 14: moves 297 / grade 120
* level 15: moves 594 / grade 400
* level 16: moves 297 / grade 302
* level 17: moves 591 / grade 860
* level 18: moves 298 / grade 40
* level 19: moves 594 / grade 230
* level 20: moves 297 / grade 200
* level 21: moves 592 / grade 200
* level 22: moves 296 / grade 250
* level 23: moves 590 / grade 601

# GUI components
# GFrame
a GFrame class that draws the game element, they could be presented to the user
. as shown in the image the graph is represented by the blue nodes and their
 edges on which the agents (red orbs) are moving on and the Pokémon 
(yellow and green orbs). there is a count down (minutes : seconds) to the end
 of the game, the current game level and scores of each individual agent and
 combined score. the frame is feed information by the Ex2 class and adjust the
 image accordingly. the frame window is also resizable. the frame utilizes a 
conversion algorithm to have the graph to always fit inside the frame .

# loginToGame
allows the user to choose their level by a popup menu [0,23].
 in addition of login to the game server to upload their score. if the user
 doesn't want to login the free play option allows that. after the user choose 
their option, the panel closes automatically and the game starts. in case of
 launching the game from the command line with the wanted parameters
 [id] [level] the panel will not pop up and instead the game will start.

# api
# GeoLocation/Point3D
are the implementations of the geo_location interface and interacts almost
 exactly the same. both represent a point in 3D space, and able to calculate
 distance between two geo_location objects.

# Node Data
Represents the vertices of the graph. Contains a unique ID 
that acts as its value, a location in a three-dimensional space. In addition
 to weight, information, tag for algorithmic purposes.

# EdgeData
a simple representation of an edge. is a nested private 
class of DWGraph_DS class. contains a weight, source node id and
 destination node id. the edge also contains a tag and info variables.
 all the internal variables of the edge are accessible and can be changed
 to the user's need

# DWGraph_DS
Representation of a deliberate weighted graph. 
Consists of two  hashtables, the first for the node is identified
 through Integer, the second consists of a hashtable within a
hashtable that represents the edge that connects the nodes.

# DWGraph_Algo
A class full of functions to manipulate and gather information
 from graphic objects. The class contains: an internal graph that is the one
 that works on it, and a custom comparator that compares nodes by their weight.
The department has two algorithms:
bfs - use to check if a graph is linked, go through bfs at each node in the graph
 and with the help of the colors check if the graph is linked
 (go through all the nodes in the graph color the nodes related to
 related nodes and that means this node is related to our graph) continue
 until the end of the nodes In the graph then a junction that is not found
 and not connected to the graph is not passed over and is not painted.
Then in isCinnected go through all the nodes of the graph if there is one 
unpainted node return false because it means we could not get to that node 
because it is not in the graph.

# save/load/json2String 
functions to save and load graphs in and
 from Json files, in addition to creating new graphs from Json string formats
. the save function do not requires paths, unless the user wants to save the the
 file in a specific folder. the Json format the class reads is of a two Json array:
{"Edges":["src":int,"w":double,"dest":int],"Nodes":["pos":GeoLocation.toString,
"id":int]}

# copy
to copy an existing graph and returning a copy in the form 
of a new graph object. the function copies all the nodes and then connects 
them accordingly to the graph's edges.

# The shortest Path / Dist function
Calculates the shortest path and distance
 from the src node to the dest node. The Dist function uses Dijkstra: The
 Dijkstra algorithm, created by Dadsstra Dixstra [1], solves the problem of
 finding the easiest route from a point in a graph to a target in a weighted 
graph. Because using this algorithm, at the same time, the fast paths to all
 the points on the graph can be found, this problem is sometimes called
 finding the easiest paths from a point.

# tests
the api graph components have tests classes to check their functionality.

# Util folder
the folder contains various pre built "Range" class that calculate the size
 and ratio of an 2D object in changing widths and heights. mainly used
 for the GUI components to adjust the graph in case the user resizes the
game's window. this way graph is not a static image on the game's UI.

# Libs
the libraries provided to communicate with game server.

# Links
[BFS algorithm](https://en.wikipedia.org/wiki/Breadth-first_search)
[Dijkstra algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)
