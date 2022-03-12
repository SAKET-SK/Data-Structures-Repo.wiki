Graphs are used to represent many real-life applications like networks, transportation paths of a city, and social networks such as Facebook where each person represents a single node. Graphs are useful in many applications of computer science as well.

A graph is a set of connected nodes where each node is called a Vertex and the connection between two of them is called an Edge. We define a Graph as a data structure that consists of finite vertices and edges.

There are two types of graphs, undirected (A) and directed (B):

![graph](https://user-images.githubusercontent.com/60461421/158021665-07864e4d-33d6-4a4c-a889-f6e01bb09ceb.png)

Image A is an example of an undirected graph. Here, the edges do not have directions, meaning that if the vertex 2 is connected to 3, then 3 is connected to 2.
Undirected graphs usually are drawn with straight lines between the vertices (no arrows).
Example: On Facebook, if user A is a friend of user B, that automatically means that user B is a friend of user A.
Image B is an example of a directed graph. Here, each edge has a defined direction, which is usually represented with arrows. Having 2 connected to 3 does not necessarily mean that 3 is connected to 2.
Example: On Twitter, if user A follows user B, then user B does not necessarily follow user A back.

Two of the most commonly used implementations of graphs are:
1. Adjacency Matrix
2. Adjacency List
Check out the implementations below!

Graph (Adjacency Matrix) implementation in C++:
```
#include <iostream>
using namespace std;

class AdjacencyMatrix {
    private:
        int n;
        int **adj;

    public:
        AdjacencyMatrix(int n) {
            this->n = n;
            adj = new int*[n];
            for (int k = 0; k < n; k++) {
                adj[k] = new int[n];
                for(int j = 0; j < n; j++) {
                    adj[k][j] = 0;
                }
            }
        }
        //Add a new edge to the Graph
        void addEdge(int orig, int dest) {
            if( orig > n || dest > n || orig < 1 || dest < 1) {   
                cout << "Trying to add an invalid edge";
                cout << "(" << orig << ", " << dest << ")\n";
            }
            else {
                adj[orig - 1][dest - 1] = 1;
            }
        }
          
        //remove an edge
        void removeEdge(int orig, int dest) {
            if( orig > n || dest > n || orig < 1 || dest < 1) {   
                cout << "Trying to remove an invalid edge";
                cout << "(" << orig << ", " << dest << ")\n";
            }
            else {
                adj[orig - 1][dest - 1] = 0;
            }
        }
          
        //Print the graph
        void display() {
            for(int i = 0; i < n; i++) {
                for(int j = 0; j < n; j++)
                    cout << adj[i][j] <<"  ";
                cout << endl;
            }
        }
};

int main() {
    AdjacencyMatrix M(5);
    M.addEdge(2, 5);
    M.addEdge(1, 5);
    M.addEdge(5, 1);
    M.addEdge(3, 3);
    M.removeEdge(1, 5);
      
    M.display();
      
    return 0;
}
``` 

Graph (Adjacency Matrix) Implementation in Java:
```
class AdjacencyMatrix {
    static class Graph {
        int V;
        int[][] adjMatrix;

        Graph(int V) {
            this.V = V;
            adjMatrix = new int[V][V];
        }
        void addEdge(int src, int dest) {
            adjMatrix[src-1][dest-1] = 1;
        }
        void removeEdge(int src, int dest) {
            adjMatrix[src-1][dest-1] = 0;
        }
        void print() {
            for(int j = 0; j < V; j++) {
                for(int k = 0; k < V; k++)
                    System.out.print(adjMatrix[j][k]+" ");
                System.out.println();
            }
        }
    }
    public static void main(String[] args) {
    
        Graph G = new Graph(5);

        G.addEdge(1, 2);
        G.addEdge(1, 5);
        G.addEdge(2, 3);
        G.addEdge(2, 4);
        G.addEdge(2, 5);
        G.addEdge(3, 4);
        G.addEdge(4, 5);
    
        G.print();
  }
}
```

Graph (Adjacency Matrix) implementation Python:
```
class Graph():
    def _init_(self, size):
        self.adj = []
        for i in range(1,size+1):
            self.adj.append([0 for i in range(size)])
        self.size = size

    def add_edge(self, orig, dest):
        if orig > self.size or dest > self.size or orig < 0 or dest < 0:
            print("Trying to add an invalid Edge!(%d,%d)" % (orig, dest))
        else:
            self.adj[orig-1][dest-1] = 1
            self.adj[dest-1][orig-1] = 1

    def remove_edge(self, orig, dest):
        if orig > self.size or dest > self.size or orig < 0 or dest < 0:
            print("Trying to remove an invalid Edge!(%d,%d)" % (orig, dest))
        else:
            self.adj[orig-1][dest-1] = 0
            self.adj[dest-1][orig-1] = 0
        
    def display(self):
        for row in self.adj:
            print()
            for val in row:
                print('{:4}'.format(val),end="")
         

#a sample Graph        
G = Graph(7)
G.add_edge(5, 5)
G.add_edge(1, 5)
G.add_edge(5, 1)
G.add_edge(3, 3)
G.add_edge(7, 3)

G.display()
```