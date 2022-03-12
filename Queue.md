A queue is a simple data structure that allows elements to be inserted from one end, called the rear (also called tail), and deleted from the other end, called the front (also called head). This behavior is called FIFO (First in First Out).

![queue](https://user-images.githubusercontent.com/60461421/158021407-c99d5761-27c9-483a-a247-c759db0df879.png)

The process of adding new elements into the queue is called enqueue.
The process of removal of an element from the queue is called dequeue.

Applications:

Queues are used whenever we need to manage objects in order starting with the first one in.
Scenarios include printing documents on a printer, call center systems answering people on hold people, and so on.

C++ Implementation of Queue:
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

class Queue {
    public:
        node *front;
        node *back;
        
        void enqueue(node *n) {
            if(back == NULL) {
                front = back = n;
            }
            else {
                back->next = n;
                back = n;
            }
        }
        void dequeue() {
            if(front == NULL)
                return;
            
            node* n = front;
            front = front->next;
            if(front == NULL)
                back = NULL;
                
            delete(n);
        }
        void print() {
            node* ptr = front;
            while(ptr != NULL) {
                cout << ptr->data<<" -> ";
                ptr = ptr->next;
            }
        }
    
        Queue() {
            front = back = NULL;
        }
};

int main() {
    Queue Q;
    
    node *n1 = new node(7);
    node *n2 = new node(78);
    node *n3 = new node(11);
    
    Q.enqueue(n1);
    Q.enqueue(n2);
    Q.enqueue(n3);
    Q.print();
    
    cout << endl;
    
    Q.dequeue();
    Q.print();

    delete [] n2;
    delete [] n3;
    
    return 0;
}
```

Java Implementation of Queue:
```
public class Queue {
    
    static class Node {
        int value;
        Node next;
    
        public Node(int value) {
            this.value = value;
        }
    }
    
    private Node first = null;
    private Node last = null;

    public void enqueue(Node node) {
        if(last == null) {
            first = last = node;
        } else {
            last.next = node;
            last = node;
        }
    }
    
    public void dequeue() {
        first = first.next;
        if(first == null)
            last = null;
    }

    public void print() {
        Node node = first;
        while(node != null) {
            System.out.print(node.value+" ");
            node = node.next;
        }
    }
        
    public static void main(String[] args) {
        Queue q = new Queue();
    
        q.enqueue(new Node(1));
        q.enqueue(new Node(2));
        q.enqueue(new Node(4));
        q.enqueue(new Node(8));
        
        q.print();

    }
}
```

Python Implementation:
```
class Queue:
    def _init_(self):
        self.items = []

    def is_empty(self):
        return self.items == []

    def enqueue(self, item):
        self.items.insert(0, item)

    def dequeue(self):
        return self.items.pop()

    def print_queue(self):
        print(self.items)

q = Queue()
q.enqueue('a')
q.enqueue('b')
q.enqueue('42')
q.print_queue()

q.dequeue()
q.print_queue()
```