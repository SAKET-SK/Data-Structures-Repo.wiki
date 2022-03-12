The linked list data structure is often used to implement other data structures.
A linked list is a sequence of nodes where each node stores its own data and a pointer (address) to the location of the next node.
One node links to another forming what can be thought of as a linked chain:

![linked list](https://user-images.githubusercontent.com/60461421/158020695-4eef8c0f-7ecb-451e-87ab-485755a90ae0.png)

The last item in the list has a link to NULL, indicating the end of the chain.

Advantages:

Although a linked list is similar to an array, it is not restricted to a declared number of elements. Additionally, unlike an array which stores data contiguously in memory or on disk, a linked list can easily insert or remove elements without reallocation or reorganization of the entire structure because the data items need not be stored contiguously.

Drawbacks:

1) Random access is not allowed. We must access nodes sequentially starting from the first one. Therefore, we cannot do a binary search on a linked list.
2) Extra memory space for a link is required for each element of the list.

Linked lists are generally used as the fundamental building block for implementing data structures such as stacks, queues, trees, and graphs.

Linked List Implementation of C++:

```
#include <iostream>
using namespace std;

class node {
    public:
        int data; //data
        node *next; //pointer
    node(int x) {
        data = x;
        next = NULL;
    }
};

class LinkedList {
    public:
    node *head;
    //function to add node at front
    void addAtFront(node *n) {
        n->next = head;
        head = n;
    }
    //function to check whether the list is empty
    bool isEmpty() {
        if(head == NULL) { return 1; }
        else { return 0; }
    }
    //function to add node at the end
    void addAtEnd(node *n) {
        if(head == NULL) {
            head = n;
            n->next = NULL;
        }
        else {
            node *n2 = getLastNode();
            n2->next = n;
        }
    }
    //function to get the last node
    node* getLastNode() {
        node* ptr = head;
        while(ptr->next!=NULL) {
            ptr = ptr->next;
        }
        return ptr;
    }
    //function to search a value
    node* search(int k) {
        node *ptr = head;
        while(ptr != NULL && ptr->data != k) {
            ptr = ptr->next;
        }
        return ptr;
    }
    //function to delete any node
    node* deleteNode(int x) {
        node *n = search(x);
        node *ptr = head;
        if(ptr == n) {
            head = n->next;
            return n;
        }
        else {
            while(ptr->next != n) {
                ptr = ptr->next;
            }
            ptr->next = n->next;
            return n;
        }
    }
    //function to print the list nodes
    void printList() {
        node *ptr = head;
        while(ptr != NULL) {
            cout << ptr->data<<" -> ";
            ptr = ptr->next;
        }
    }

    LinkedList() {
        head = NULL;
    }
};

int main() {
    LinkedList L;
    
    node *n1 = new node(5);
    node *n2 = new node(8);
    node *n3 = new node(12);
    
    L.addAtFront(n1);
    L.addAtFront(n2);
    L.addAtEnd(n3);
    
    L.printList();
    
    delete [] n1;
    delete [] n2;
    delete [] n3;
    
    return 0;
}
```

Java Implementation of Linked List:

```
class LinkedList {
    
    static class Node {
        int value;
        Node next;
    
        public Node(int value) {
            this.value = value;
        }
    }

    Node first = null;

    public void addAtFront(Node node) {
        node.next = first;
        first = node;
    }
    
    public void addAtEnd(Node node) {
        if (first == null)
            first = node;
        else {
            Node ptr = first;
            while(ptr.next != null)
                ptr = ptr.next;
            ptr.next = node;
        }
    }
    
    public void removeFront() {
        first = first.next;
    }

    public void print() {
        Node ptr = first;
        while(ptr != null) {
            System.out.print(ptr.value+" -> ");
            ptr = ptr.next;
        }
    }

    public static void main(String[] args) {
        LinkedList L = new LinkedList();
        L.addAtFront(new Node(1));
        L.addAtFront(new Node(2));
        L.addAtFront(new Node(4));
        L.addAtFront(new Node(8));
        L.addAtEnd(new Node(5));
        L.print();
    }
}
```

Python implementation of Linked List:

```
class node:
    def _init_(self, data = None, next = None):
        self.data = data
        self.next = next

class linked_list:
    def _init_(self):
        self.head = None
    
    # function to add a node at front
    def add_at_front(self, data):
        self.head = node(data=data, next=self.head)  

    # function to check whether the list is empty
    def is_empty(self):
        return self.head == None

    # function to add node at the end
    def add_at_end(self, data):
        if not self.head:
            self.head = node(data=data)
            return
        curr = self.head
        while curr.next:
            curr = curr.next
        curr.next = node(data=data)
    
    # function to delete any node
    def delete_node(self, key):
        curr = self.head
        prev = None
        while curr and curr.data != key:
            prev = curr
            curr = curr.next
        if prev is None:
            self.head = curr.next
        elif curr:
            prev.next = curr.next
            curr.next = None

    # function to get the last node
    def get_last_node(self):
        temp = self.head
        while(temp.next is not None):
            temp = temp.next
        return temp.data

    # function to print the list nodes
    def print_list( self ):
        node = self.head
        while node != None:
            print(node.data, end =" => ")
            node = node.next


s = linked_list()
s.add_at_front(5)
s.add_at_end(8)
s.add_at_front(9)

s.print_list()
```