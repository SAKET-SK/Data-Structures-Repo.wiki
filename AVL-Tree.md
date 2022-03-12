AVL tree (named after inventors Adelson-Velsky and Landis) is a self-balanced binary search tree. A binary tree is said to be balanced, if the difference between the heights of left and right subtrees of every node in the tree is either -1, 0 or +1. In an AVL tree, every node maintains an extra information known as the balance factor. 

The balance factor of a node is the difference between the heights of left and right subtrees of that node. We calculate the balance factor of a node as follows:

Balance factor = heightOfLeftSubtree - heightOfRightSubtree

A node N: 
 - with BalanceFactor(N) < 0 is called "left-heavy" 
 - with BalanceFactor(N) > 0 is called "right-heavy" 
 - with BalanceFactor(N) = 0 is sometimes simply called "balanced"

AVL Tree Rotations:

In AVL tree, after performing every operation like insertion and deletion we need to check the balance factor of every node in the tree. If every node satisfies the balance factor condition then we finish the operation otherwise we must make it balanced.   

Rotation operations are used to make a tree balanced. It is the process of moving the nodes to either left or right to make tree balanced.
There are four rotations and they are classified into two types.

![AVL Rotations](https://user-images.githubusercontent.com/60461421/158023012-dcf7eadd-4594-4ac1-9c9e-5f35dd17bde4.png)

Single Left Rotation (LL Rotation)
In LL Rotation, every node moves one position to left from the current position. To understand LL Rotation, let us consider the following insertion operation in AVL Tree...

![LL Rotation](https://user-images.githubusercontent.com/60461421/158023066-1c71120e-6525-4c2a-9b70-a8082475a512.png)

Single Right Rotation (RR Rotation)
In RR Rotation, every node moves one position to right from the current position. To understand RR Rotation, let us consider the following insertion operation in AVL Tree...

![RR Rotation](https://user-images.githubusercontent.com/60461421/158023090-e046617b-c6ef-441c-b911-533eb5b76bec.png)

Left Right Rotation (LR Rotation)
The LR Rotation is a sequence of single left rotation followed by a single right rotation. In LR Rotation, at first, every node moves one position to the left and one position to right from the current position. To understand LR Rotation, let us consider the following insertion operation in AVL Tree...

![LR Rotation](https://user-images.githubusercontent.com/60461421/158023107-6a771e7e-6249-4d7b-ac8a-592c4f78631b.png)


Right Left Rotation (RL Rotation)
The RL Rotation is sequence of single right rotation followed by single left rotation. In RL Rotation, at first every node moves one position to right and one position to left from the current position. To understand RL Rotation, let us consider the following insertion operation in AVL Tree...

![RL Rotation](https://user-images.githubusercontent.com/60461421/158023132-0f86cb76-d7a2-49c1-bfb7-624e485b5a41.png)

