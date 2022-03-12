A stack is a simple data structure that adds and removes elements in a particular order. 
Every time an element is added, it goes on the "top" of the stack. 

![stack](https://user-images.githubusercontent.com/60461421/158021150-93112546-9954-41e8-b015-e68ad700b391.png)

A stack is a simple data structure that adds and removes elements in a particular order. 
Every time an element is added, it goes on the "top" of the stack. Only an element at the top of the stack can be removed, just like a stack of plates. This behavior is called LIFO (Last In, First Out).

Adding a new element onto the stack is called push.
Removing an element from the stack is called pop.

Applications:

Stacks can be used to create undo-redo functionalities, parsing expressions (infix to postfix/prefix conversion), and much more.

A Stack can be implemented using an array or a linked list.

C++ Implementation of Stack:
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

class Stack {
    public:
        node *top;
        
        void push(node *n) {
            n->next = top;
            top = n;
        }
        void pop() {
            node* n = top;
            top = top->next;
            delete(n);
        }
        void print() {
            node* ptr = top;
            while(ptr != NULL) {
                cout << ptr->data<<endl;
                ptr = ptr->next;
            }
        }
    
        Stack() {
            top = NULL;
        }
};

int main() {
    Stack S;
    
    node *n1 = new node(67);
    node *n2 = new node(42);
    node *n3 = new node(3);
    
    S.push(n1);
    S.push(n2);
    S.push(n3);
    
    S.print();
    
    cout << endl;
    
    S.pop();
    S.print();

    delete [] n1;
    delete [] n2;
    
    return 0;
}
```

Java Implementation of Stack:
```
public class Stack {
    
    static class Node {
        int value;
        Node next;
    
        public Node(int value) {
            this.value = value;
        }
    }

    private Node first = null;

    public void push(Node node) {
        node.next = first;
        first = node;
    }

    public void pop() {
        first = first.next;
    }
    
  public void print() {
      Node node = first;
    while(node != null) {
        System.out.println("|"+node.value+"|");
        node = node.next;
    }
  }

    public static void main(String[] args) {
        Stack s = new Stack();
        
        s.push(new Node(1));
        s.push(new Node(2));
        s.push(new Node(4));
        s.push(new Node(8));

        s.print();
    }
}
```

Python Implementation of Stack:
```
class Stack:
    def _init_(self):
        self.items = []  
  
    def is_empty(self):
        return self.items == []
  
    def push(self, item):
        self.items.insert(0, item)
    
    def pop(self):
        return self.items.pop(0)
    
    def print_stack(self):
        print(self.items)
    
s = Stack()
s.push('a')
s.push('b')
s.push('c')
s.print_stack()

s.pop()
s.print_stack()
```



