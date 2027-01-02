### 1. What Is Iteration?

Iteration means going through elements one by one.

For example, when you loop through a list:

```python
products = ["Laptop", "Mouse", "Keyboard"]

for product in products:
    print(product)
```

**Output:**
Laptop
Mouse
Keyboard

Python retrieves each element from the list one at a time.
This process is called iteration.

To understand how Python performs this internally, we need to understand two concepts:
- Iterable
- Iterator

### 2. What Is an Iterable?

An iterable is an object that can return an iterator.
In simple words, an iterable is something you can loop through.

Common examples:
- Lists
- Tuples
- Strings
- Dictionaries
- Sets
- Files
- Ranges

```python
products = ["Laptop", "Mouse", "Keyboard"]

for product in products:
    print(product)
```

Here, `products` is an iterable.
An iterable generally implements the `__iter__()` method, which returns an iterator.

You can check whether an object is iterable using `iter()`.

```python
products = ["Laptop", "Mouse", "Keyboard"]
iterator = iter(products)
print(iterator)
```

The output will show a list iterator object.

### 3. What Is an Iterator?

An iterator is an object that produces elements one at a time.
It remembers its current position and knows how to retrieve the next element.

An iterator implements two methods:

1. `__iter__()` – Returns the iterator itself.
2. `__next__()` – Returns the next element.

When no more elements are available, `__next__()` raises `StopIteration`.

**Example:**

```python
products = ["Laptop", "Mouse", "Keyboard"]

iterator = iter(products)

print(next(iterator))
print(next(iterator))
print(next(iterator))
```

**Output:**
Laptop
Mouse
Keyboard

Each call to `next()` retrieves the next available element.
Calling `next()` again raises `StopIteration` because there are no more elements.

### 4. Difference Between Iterable and Iterator

| Iterable | Iterator |
|---|---|
| An object that can provide an iterator. | An object that produces elements one by one. |
| Implements `__iter__()`. | Implements `__iter__()` and `__next__()`. |
| Usually does not maintain iteration progress itself. | Maintains its current iteration state. |
| Can generally create multiple independent iterators. | Usually consumed as elements are retrieved. |
| Example: List, tuple, string. | Example: `list_iterator`. |

**Example:**

```python
products = ["Laptop", "Mouse", "Keyboard"]

iterator = iter(products)

print(type(products))
print(type(iterator))
```

**Output will be similar to:**
<class 'list'>
<class 'list_iterator'>

The list is an iterable, while the object returned by `iter()` is an iterator.

### 5. How Does a For Loop Work Internally?

A Python `for` loop automatically uses the iterator protocol.

Consider:

```python
products = ["Laptop", "Mouse", "Keyboard"]

for product in products:
    print(product)
```

Conceptually, Python performs something similar to:

```python
products = ["Laptop", "Mouse", "Keyboard"]
iterator = iter(products)

while True:
    try:
        product = next(iterator)
        print(product)
    except StopIteration:
        break
```

The actual implementation is handled internally by Python, but this is a useful way to understand the process.

Steps:
1. Python calls `iter(products)`.
2. It receives an iterator.
3. Python calls `next(iterator)` to get each element.
4. The loop body executes.
5. This continues until `StopIteration` is raised.
6. Python automatically ends the loop.

You don't need to manually handle `StopIteration` when using a normal `for` loop.

### 6. Creating Your Own Iterator

We can create a custom iterator by implementing `__iter__()` and `__next__()`.

**Example:**

```python
class NumberIterator:

    def __init__(self, limit):
        self.limit = limit
        self.current = 1

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= self.limit:
            number = self.current
            self.current += 1
            return number

        raise StopIteration


numbers = NumberIterator(5)

for number in numbers:
    print(number)
```

**Output:**
1
2
3
4
5

Understanding the implementation:

**`__init__()`**

```python
def __init__(self, limit):
    self.limit = limit
    self.current = 1
```

Stores the maximum number and current position.

**`__iter__()`**

```python
def __iter__(self):
    return self
```

Returns the iterator object itself.

**`__next__()`**

```python
def __next__(self):
    if self.current <= self.limit:
        number = self.current
        self.current += 1
        return number

    raise StopIteration
```

Returns the next number and updates the current position.
When the limit is reached, it raises `StopIteration`.

### 7. Iterators Are Usually Consumed Once

An iterator generally does not restart automatically.
Once all elements have been retrieved, it is exhausted.

```python
products = ["Laptop", "Mouse", "Keyboard"]
iterator = iter(products)

for product in iterator:
    print(product)

print("Second loop:")

for product in iterator:
    print(product)
```

**Output:**
Laptop
Mouse
Keyboard
Second loop:

The second loop produces nothing because the iterator has already been consumed.
However, you can create a new iterator from the original iterable.

```python
products = ["Laptop", "Mouse", "Keyboard"]
iterator = iter(products)

for product in iterator:
    print(product)

iterator = iter(products)

for product in iterator:
    print(product)
```

Both loops will print all three products.

### 8. Useful Built-in Functions for Iteration

Python provides several useful functions that work with iterables and iterators.

#### `iter()`

Returns an iterator from an iterable.

```python
numbers = [10, 20, 30]
iterator = iter(numbers)
print(next(iterator))
```

Output:
10

#### `next()`

Retrieves the next element from an iterator.

```python
numbers = iter([10, 20, 30])

print(next(numbers))
print(next(numbers))
```

Output:
10
20

You can provide a default value to avoid `StopIteration`.

```python
numbers = iter([10, 20])

print(next(numbers, "Finished"))
print(next(numbers, "Finished"))
print(next(numbers, "Finished"))
```

Output:
10
20
Finished

#### `enumerate()`

Returns an iterator that provides an index and an element.

```python
products = ["Laptop", "Mouse", "Keyboard"]

for index, product in enumerate(products):
    print(index, product)
```

Output:
0 Laptop
1 Mouse
2 Keyboard

#### `zip()`

Combines elements from multiple iterables.

```python
products = ["Laptop", "Mouse", "Keyboard"]
prices = [50000, 1000, 2000]

for product, price in zip(products, prices):
    print(product, price)
```

Output:
Laptop 50000
Mouse 1000
Keyboard 2000

`zip()` stops when the shortest input iterable is exhausted by default.

### 9. Iterable and Iterator Using Dictionaries

Dictionaries are also iterable.
By default, iterating over a dictionary produces its keys.

```python
product = {
    "name": "Laptop",
    "price": 50000,
    "stock": 10
}

for key in product:
    print(key)
```

Output:
name
price
stock

To iterate over values:

```python
for value in product.values():
    print(value)
```

To iterate over key-value pairs:

```python
for key, value in product.items():
    print(key, value)
```

The methods `keys()`, `values()` and `items()` return iterable view objects.

### 10. Why Are Iterators Important?

Iterators are useful when working with:
- Large datasets.
- Database records.
- Files.
- API responses.
- Streams of data.
- Custom collections.

For example, reading a large file line by line:

```python
with open("products.txt", "r", encoding="utf-8") as file:

    for line in file:
        print(line.strip())
```

The file object is iterable.

Python retrieves lines as the loop progresses instead of requiring you to load the entire file into memory using `read()`.

This is particularly useful for large files.

### 11. Important Points to Remember

1. An iterable is an object that can provide an iterator.
2. An iterator produces elements one at a time.
3. `iter()` obtains an iterator.
4. `next()` retrieves the next element.
5. `__iter__()` returns an iterator.
6. `__next__()` returns the next element.
7. `StopIteration` indicates that iteration is finished.
8. A `for` loop automatically handles the iterator protocol.
9. Iterators are generally consumed once.
10. Files, lists, tuples, dictionaries and strings are examples of iterables.

### Quick Recap

```python
products = ["Laptop", "Mouse", "Keyboard"]

# Iterable
iterator = iter(products)

# Retrieve elements one at a time
print(next(iterator))
print(next(iterator))
print(next(iterator))
```

**Remember the relationship:**

- Iterable → Provides an iterator.
- Iterator → Produces the next element.
- `iter()` → Gets an iterator.
- `next()` → Gets the next element.