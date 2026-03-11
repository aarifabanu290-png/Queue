# Queue
Data Structure Practicle program
7.Basic Queue ADT using Singly Linked List

class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class Queue:
    def __init__(self):
        self.front = None
        self.rear = None

    def enqueue(self, data):
        new = Node(data)

        if self.rear == None:
            self.front = self.rear = new
            return

        self.rear.next = new
        self.rear = new

    def dequeue(self):
        if self.front == None:
            print("Queue is empty")
            return

        temp = self.front
        self.front = temp.next

        if self.front == None:
            self.rear = None

        print("Deleted:", temp.data)

    def display(self):
        temp = self.front
        while temp:
            print(temp.data, end=" ")
            temp = temp.next

q = Queue()

q.enqueue(10)
q.enqueue(20)
q.enqueue(30)

q.display()

q.dequeue()

q.display()

Output:
10 20 30
Deleted: 20
20 30

