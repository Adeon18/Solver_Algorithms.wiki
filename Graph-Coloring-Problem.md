### Problem description
Given an undirected graph and a number of colors, determines if the graph can be colored with at most m colors. No two adjacent vertices of the graph can be colored with the same color.  

###  Input 
Adjacency matrix: 
0 1 1 1<br />
1 0 1 1<br />
1 1 0 1<br />
1 1 1 0<br />

###  Output for number of colors = 4:
Solution exists and here are the assigned colours:
Vertex(number:0, color:1)
Vertex(number:1, color:2)
Vertex(number:2, color:3)
Vertex(number:3, color:4)
Congratulations!

###  Output for number of colors = 3:
It is not possible to colour given graph in this number of colours.

## Relization: 
 read_file function   - Reads matrix from file and converts it into graph.
### class Graph:
### Methods: 
__init__                  - Initializes class.
is_safe                   - Checks if it is ok to set the given colour to the given vertex.
graph_color_recursive     - Recursive function to colorize the graph by backtracking.
graph_color_final         - Shows result of the colonizing.

### class Vertex:
### Methods:
__init__                  - Initializes class.
__hash__                  - Supports hashing.
__str__                   - Returns information about vertex in string.



