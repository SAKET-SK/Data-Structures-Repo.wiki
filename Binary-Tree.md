Unlike linear data structures (Arrays, Linked Lists, Stacks, and Queues), Binary trees are hierarchical. 
They consist of interconnected nodes. The topmost node is called the root. For a given node, the nodes that are directly under are called its children. 
The tree is called binary because each node can have at most two children. 
The node directly above another node is called its parent. 
The tree which is a child of a node is called subtree. 
Elements with no children are called leaves. 
The maximum number of nodes from root to leaf is called the height.

Check out the image below for a visual representation of these terms:

![binary tree](https://user-images.githubusercontent.com/60461421/158022232-503387d9-634b-475b-b464-eb5d02b34dc8.png)

Types:

There are various types of binary trees, each having characteristics suitable for its purpose.

Full Binary Tree
A binary tree is considered full if every node has 0 or 2 children.

Complete Binary Tree
A binary tree is considered complete if all levels are completely filled except possibly the last level and the last level has all nodes as far left as possible.

Perfect Binary Tree
A binary tree is considered perfect if all internal nodes have two children and all leaves are at the same level

Advantages:
- Trees reflect structural relationships in the data, and are used to represent hierarchies.
- Trees provide efficient insertion and searching.
- Trees are very flexible, allowing  subtrees to be moved around with minimum effort.

One of the most common applications of the binary tree is the Binary Search Tree (BST), which is used in many search applications.

C++ Implementation of Binary Tree:

```
#include <iostream>
using namespace std;

class Node {
    public:
        int data;
        Node *left;
        Node *right;
        Node(int data) {
            this->data = data;
            this->left = NULL;
            this->right = NULL;
        }
};

void print(Node *root, int space=0, int t=0) {
    int COUNT = 3;
  
    if(root == NULL)
        return;
    space += COUNT;
      
    print(root->right, space, 1);
      
    for(int i = COUNT; i < space; i++) {
        cout << " ";
    }
    if(t == 1) { // Right node
        cout << "/ " << root->data << endl;
    }
    else if (t == 2) { // Left node
        cout << "\\ " << root->data << endl;
    }
    else { // Root node
        cout << root->data << endl;
    }
    
    print(root->left, space, 2);
}

int main() {
    Node *root = new Node(1);
    root->left = new Node(2);
    root->right = new Node(3);
    root->left->left = new Node(4);
    root->left->right = new Node(5);
    root->right->left = new Node(6);
    root->right->right = new Node(7);
      
    print(root);
      
    return 0;
}
```

Java implementation of Binary Tree:

```
import java.util.Random;
class BinaryTree {
 
    class Node {
        int data;
        Node left, right;
 
        public Node(int item) {
            data = item;
            left = right = null;
        }
    }

    Node root;
 
    BinaryTree() { 
        root = null; 
    }
 
    void insert(int data) {
       root = recInsert(root, data);
    }
     
    Node recInsert(Node root, int data) {
        Random rn = new Random();
        int rand = rn.nextInt() % 2;
        if (root == null) {
            root = new Node(data);
            return root;
        }
        if (rand == 0)
            root.left = recInsert(root.left, data);
        else
            root.right = recInsert(root.right, data);

        return root;
    }

    void print(Node root, int space, int t) {
      int COUNT = 3;

      if(root == null)
        return;

      space += COUNT;

      print(root.right, space, 1);

      for(int i = COUNT; i < space; i++) {
        System.out.print(" ");
      }
      if(t == 1) {
        System.out.println("/ " + root.data);
      }
      else if (t == 2) {
        System.out.println("\\ " + root.data);
      }else{
          System.out.println(root.data);
       }

       print(root.left, space, 2);
     }

    public static void main(String[] args) {
      BinaryTree t = new BinaryTree();

      t.insert(5);
      t.insert(3);
      t.insert(8);
      t.insert(1);
      t.insert(4);
      t.insert(7);
      t.insert(9);
      t.insert(0);
      t.insert(2);
      t.insert(6);
      t.insert(10);

      t.print(t.root, 0, 0);
    }
}
```

Python implementation of Binary Tree:

```
class Node:
    def _init_(self, data):
        self.data = data
        self.left = None
        self.right = None
    
def print_tree(root, space=0, t=0):
    COUNT = 3

    if root is None:
        return
    
    space += COUNT

    print_tree(root.right, space, 1)

    for x in range(COUNT, space):
        print(" ",end = "")
      
    if t == 1 : # Right node
        print("/ ", root.data)  
    elif t == 2 : # Left node
        print("\ ", root.data)
    else: # Root node
        print(root.data)
      
    #Process left child
    print_tree(root.left, space, 2)


root = Node(1)
root.left = Node(2)
root.right = Node(3)
root.left.left = Node(4)
root.left.right = Node(5)
root.right.left = Node(6)
root.right.right = Node(7)

print_tree(root)
```
