A red-black tree is similar to the AVL-tree in its self-balancing nature. Each node of the binary tree has an extra bit, and that bit is often interpreted as the color (red or black) of the node. These color bits are used to keep the tree balanced during the insertions and deletions.

![red black tree](https://user-images.githubusercontent.com/60461421/158022642-c99979f7-0bf1-491f-99a9-a94d6e37cdd7.png)

The recoloring of the nodes are done efficiently and doesn't slow down the tree itself.

Like most of the data structures, it guarantees to operate on O(log n) in most of the cases. The reordering and recoloring are also done in O(log n).

Rules:
1. Every node is either red or black.
 2. The root of the tree is always black.
 3. There can't be two adjacent red nodes. (A red parent can't have a red child or vice-versa)
 4. Every path from the root to the Null child node has the same number of black nodes.
 5. All the Null leaves are black.

Insertion:
It is very similar to the standard binary search tree where we add a node. We should also color it red. In the binary search tree a new node is added as a leaf, whereas leaves contain no information in the red-black tree, so instead, the new node replaces an existing leaf and then has two black leaves of its own added.

Removal:
It is similar to the standard binary search tree node removal. If the node to be deleted was red, just delete it as in the BST. If the node to be deleted is black, we erase its value and associate the still colored node with whatever node comes to take its place (which could be a terminal node). If we allow the empty but colored node to be counted when measuring the black-node-length of a simple path, we will have retained the original black height of the tree. Our goal is to remove this empty black node from the tree.

Beware of the removal edge cases when implementing a Red-Black Tree.