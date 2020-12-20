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
