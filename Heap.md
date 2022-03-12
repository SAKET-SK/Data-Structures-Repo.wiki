A heap is a special case of a binary tree data structure where the root node key is compared with its children and arranged accordingly. The key at the root node is greater than or equal to its children if the heap is a max heap, and is less than or equal to its children if the heap is a min heap.

![Heap](https://user-images.githubusercontent.com/60461421/158023298-579ab18e-44f4-4340-865c-931fbf28607a.png)

The following steps describe the algorithm of inserting an element into the min heap.
1. Create a new node at the end of the heap.
2. Assign the new value to the node.
3. Compare the value of this new node with its parent. If the value of the parent is greater than the child value, then swap them.
4. Repeat the step 3 until the heap property holds. 

Deleting an element is done as follows:
1. Remove the root node. 
2. Move the last element of the heap to the root. 
3. Compare the value of this moved node with its children. If the value is less than the child node, then swap them.
4. Repeat the step 3 until the heap property holds.

This operation involves moving the element down from the root position until either it ends up in a position where the order property is satisfied or it hits a leaf node.