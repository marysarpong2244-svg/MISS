# Special Methods in Object-Oriented Programming (OOP)

## Introduction
Special methods (also called **dunder methods** or magic methods) allow you to define how your objects behave with Python operators and built-in functions.

## 10 Common Special Methods

1. **`__init__(self, ...)`** – Constructor  
2. **`__str__(self)`** – Readable string representation  
3. **`__repr__(self)`** – Developer string representation  
4. **`__add__(self, other)`** – Addition (`+`)  
5. **`__eq__(self, other)`** – Equality (`==`)  
6. **`__len__(self)`** – Length (`len()`)  
7. **`__getitem__(self, key)`** – Indexing (`obj[key]`)  
8. **`__call__(self, ...)`** – Callable objects  
9. **`__iter__` / `__next__`** – Iteration  
10. **`__enter__` / `__exit__`** – Context managers (`with` statement)

## Detailed Examples

### Example Class: Custom `Vector`

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        return f"Vector({self.x}, {self.y})"

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

    def __add__(self, other):
        if isinstance(other, Vector):
            return Vector(self.x + other.x, self.y + other.y)
        return NotImplemented

    def __eq__(self, other):
        if isinstance(other, Vector):
            return self.x == other.x and self.y == other.y
        return NotImplemented

    def __len__(self):
        return 2

    def __getitem__(self, index):
        if index == 0: return self.x
        if index == 1: return self.y
        raise IndexError("Index out of range")

    def __call__(self):
        return f"Calling Vector: ({self.x}, {self.y})"

# Usage
v1 = Vector(3, 4)
v2 = Vector(1, 2)
print(v1 + v2)
print(len(v1))
print(v1[0])
print(v1())   # Calls __call__
