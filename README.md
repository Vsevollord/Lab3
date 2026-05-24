# Лабораторная работа 3 (Очередь через два стека)
## Прудкин Всеволод ИДБ-25-02


### Описание
Реализовать очередь, используя **два стека**

---

### Обязательная часть

Реализовать:
- enqueue(x)
- dequeue()
- front()

---

### Вариативная часть
1. Ограничить максимальный размер очереди

## 1. Реализация стека
```python
class Stack:
    def __init__(self):
        self.stack = []

    def is_empty(self):
        return not self.stack

    def push(self, data):
        self.stack.append(data)

    def pop(self):
        if not self.is_empty():
            return self.stack.pop()
        return None
    def peek(self):
        if not self.is_empty():
            return self.stack[-1]
        return None

    def size(self):
        return len(self.stack)

    def print_stack(self):
        print(self.stack)
```
## 2. Реализация очереди через два стека 
```python
class TwoStacksQueue:
    def __init__(self,max_size=10):
        self.s1=Stack()
        self.s2=Stack()
        self.max_size=max_size

    def size(self):
        return self.s1.size()+self.s2.size()

    def enqueue(self, data):
        if self.size() < self.max_size:
            self.s1.push(data)
        else:
            print("Queue is full! Cannot add data")

    def dequeue(self):
        if self.size() == 0:
            print("Queue is empty! Nothing to delete")
            return None
        if  self.s2.is_empty():
            while not self.s1.is_empty():
                self.s2.push(self.s1.pop())
        return self.s2.pop()

    def front(self):
        if self.size() == 0:
            print("Queue is empty! Nothing to show")
            return None
        if self.s2.is_empty():
            while not self.s1.is_empty():
                self.s2.push(self.s1.pop())
        return self.s2.peek ()

    def print_queue(self):
        print(self.s2.stack[::-1]+self.s1.stack)
```

## Проверка работы

```python
if __name__ == '__main__':
    queue = TwoStacksQueue(max_size=3)

    queue.enqueue(1)
    queue.enqueue(2)
    queue.enqueue(3)
    queue.enqueue(4)
    queue.print_queue()

    print(f"Front: {queue.front()}")
    print(f"Dequeue: {queue.dequeue()}")
    print(f"Front after dequeue: {queue.front()}")
    queue.enqueue(4)
    print(f"Size: {queue.size()}")
    queue.print_queue()
```
### Вывод в консоль:
```
Queue is full! Cannot add data
[1, 2, 3]
Front: 1
Dequeue: 1
Front after dequeue: 2
Size: 3
[2, 3, 4]

Process finished with exit code 0
```