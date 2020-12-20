Welcome to the project GraphD wiki!
editor: stav rada

## about the project
In this project first i created a weighted directed graph and second i used it to create a Pokemon game⚡,
for that i used some algorithm to streamline the game.

## about pokemon game
This is a game that has Pokemon on the graph and the agents have to eat them and get points.
and in this project we had to get the highest scores possible we can. 

## what is weighted directed graph
weighted directed graph this is graph that when there is meaning in the direction of a directed edge,
and there are weights to the nodes and edges.

## The first part of project
in this part i created the graph, in the classes: 
- DWGraph_DS : The functions are graphed with vertices(nodes),arcs(edges) and sub classes like:
node data, edge data,edge location.
the functions are: get node,get edge,add node,remove node,connect and more..

- DWGraph_Algo : in this class i used the algorithmes: dfs (depth first search),tarajans (strongly connected components)
for the functions : Is connected,Shortest path.
there are more functions like: copy,init,save,load.

## The second part in this project is "Pokemon Challenge" game
in this part i implemented the game with the classes:
- arena : this class represents arena with agents moving on the graph and grabs pokemons that avoid from them.
- MyFrame : This class represents a very simple GUI class to present a game on a graph.
- EX2: In this class we run the program i.e. run the game.

### Now let's see some items from the game : 
- the pokemon 

![alt text](https://github.com/StavRada/GraphD/blob/master/data/pok.jpg)

- the agents 👾 who chase the Pokemons

![alt text](https://github.com/StavRada/GraphD/blob/master/data/agent.png)

- the path in level 11 from 24 levels

![alt text](https://github.com/StavRada/GraphD/blob/master/data/Game.png)

### algorithm in this part
in this part we have to make the agents get the highest scores on every level in the game,
for that i made algorithms to make the fast agents go fewer steps and eat the pokemons with the high score.
the algorithm took all the agents and checked which Pokemon were closest that those agents would catch and i used the shortest path algorithm.

Let's look at a table representing the scores with a number of mooves

![alt text](https://github.com/StavRada/GraphD/blob/master/data/grade.png)


now you just need start to play 🎮 
