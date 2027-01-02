### 1. What Are Generators?

A generator is a special type of iterator that produces values one at a time instead of generating and storing all values in memory at once.

Generators are useful when working with:
- Large datasets.
- Database records.
- API responses.
- Large files.
- Data processing pipelines.
- Continuous or potentially unlimited sequences.

For example, imagine you need to process one million product records.

Creating a list containing all one million records may consume significant memory.
A generator can produce one record at a time when needed.

This is called **lazy evaluation**.

### 2. What Is the `yield` Keyword?

Python provides the `yield` keyword to create generators.
It looks similar to `return`, but there is an important difference:

| `return` | `yield` |
|---|---|
| Returns a value and ends the function. | Produces a value and pauses the function. |
| Function execution finishes. | Function execution can resume later. |
| Normally returns one final result. | Can produce multiple values over time. |
| Does not preserve the function's execution state after returning. | Preserves local variables and execution position between yields. |

### 3. Creating Your First Generator

A function containing `yield` becomes a generator function.

```python
def get_numbers():
    yield 1
    yield 2
    yield 3


numbers = get_numbers()

print(numbers)
```

**Output will be similar to:**
<generator object get_numbers at 0x...>

Notice that calling `get_numbers()` does not immediately execute the entire function and return a list.

It returns a generator object.
We can retrieve its values using `next()`.

```python
def get_numbers():
    yield 1
    yield 2
    yield 3

numbers = get_numbers()

print(next(numbers))
print(next(numbers))
print(next(numbers))
```

**Output:**
1
2
3

Each call to `next()` resumes the generator and executes until the next `yield`.

### 4. How Does `yield` Work Internally?

Consider this example:

```python
def get_numbers():
    print("Starting generator")
    yield 10
    print("Resuming generator")
    yield 20
    print("Generator finished")

numbers = get_numbers()
print(next(numbers))
print(next(numbers))
```

**Output:**
Starting generator
10
Resuming generator
20

Let's understand the execution:
1. `get_numbers()` creates a generator object.
2. The function body has not started executing yet.
3. First `next()` starts execution.
4. Python prints `Starting generator`.
5. `yield 10` produces `10` and pauses execution.
6. Second `next()` resumes from the previous position.
7. Python prints `Resuming generator`.
8. `yield 20` produces `20` and pauses again.

The function's execution state is preserved between calls.

### 5. Using a Generator With a For Loop

You don't need to manually call `next()` every time.
A `for` loop automatically retrieves values from the generator.

```python
def get_numbers():
    yield 10
    yield 20
    yield 30


for number in get_numbers():
    print(number)
```

**Output:**
10
20
30

Python automatically stops when the generator is exhausted.

### 6. Generator vs Normal Function

Let's compare a normal function and a generator function.

**Normal function:**

```python
def get_numbers():
    return [1, 2, 3, 4, 5]

numbers = get_numbers()
print(numbers)
```

Output:
[1, 2, 3, 4, 5]

The function creates and returns a complete list.

**Generator function:**

```python
def get_numbers():
    yield 1
    yield 2
    yield 3
    yield 4
    yield 5

numbers = get_numbers()

for number in numbers:
    print(number)
```

Output:
1
2
3
4
5

The generator produces each value when requested.

### 7. Practical Example: Generating Product IDs

Imagine an application needs to generate product IDs sequentially.
Instead of creating a complete list of IDs, we can generate them as required.

```python
def generate_product_ids(start, end):

    current = start

    while current <= end:
        yield current
        current += 1


for product_id in generate_product_ids(1001, 1005):
    print(product_id)
```

**Output:**
1001
1002
1003
1004
1005

The generator only produces the next ID when the loop requests it.
This approach is useful when generating large sequences.

### 8. Generators With Parameters

Generator functions can accept parameters just like normal functions.

```python
def generate_multiples(number, limit):

    for i in range(1, limit + 1):
        yield number * i


for value in generate_multiples(5, 5):
    print(value)
```

**Output:**
5
10
15
20
25

The function receives the number and limit, then produces each multiple individually.

### 9. Generator Expressions

Python also provides generator expressions.
They are similar to list comprehensions, but use parentheses instead of square brackets.

**List comprehension:**

```python
numbers = [x * x for x in range(1, 6)]
print(numbers)
```

Output:
[1, 4, 9, 16, 25]

**Generator expression:**

```python
numbers = (x * x for x in range(1, 6))
print(numbers)

# To retrieve the values:

for number in numbers:
    print(number)
```

Output will be similar to:
<generator object <genexpr> at 0x...>
1
4
9
16
25


**Main difference:**

| List Comprehension | Generator Expression |
|---|---|
| Uses `[]`. | Uses `()`. |
| Creates a complete list. | Creates a generator object. |
| Stores generated elements in the list. | Produces elements on demand. |
| Useful when you need the complete collection. | Useful when processing values one at a time. |

### 10. Memory Efficiency

Let's understand why generators are useful for large data.

**Using a list:**

```python
numbers = [x for x in range(1, 1000000)]
```

This creates a list containing all the numbers.

**Using a generator:**

```python
numbers = (x for x in range(1, 1000000))
```

This creates a generator that produces numbers when requested.
The generator does not store the entire sequence of generated numbers.
It maintains the information needed to continue producing values.

Important: Generators are generally more memory-efficient for sequential processing, but they are not automatically faster for every operation.

### 11. Generator State and Exhaustion

A generator remembers its execution state.
Once it has produced all its values, it becomes exhausted.

```python
def get_numbers():
    yield 10
    yield 20
    yield 30

numbers = get_numbers()

print(next(numbers))
print(next(numbers))
print(next(numbers))
print(next(numbers, "Finished"))
```

**Output:**
10
20
30
Finished

The generator cannot automatically restart.
To start again, create a new generator object.

```python
numbers = get_numbers()

for number in numbers:
    print(number)
```

### 12. The `yield from` Keyword

Python provides `yield from` to delegate values from another iterable or generator.
It makes working with nested generators easier.

**Example:**

```python
def get_numbers():
    yield 1
    yield 2

def get_more_numbers():
    yield 3
    yield 4

def get_all_numbers():
    yield from get_numbers()
    yield from get_more_numbers()

for number in get_all_numbers():
    print(number)
```

**Output:**
1
2
3
4

Instead of writing separate `yield` statements for every value, `yield from` delegates iteration to another iterable.

### 13. Sending Values Into a Generator

Generators can also receive values using the `.send()` method.
This makes generators useful for more than simply producing sequences.

**Example:**

```python
def calculator():

    result = 0

    while True:
        number = yield result
        result += number

calc = calculator()

print(next(calc))
print(calc.send(10))
print(calc.send(20))
print(calc.send(30))
```

**Output:**
0
10
30
60

Understanding:
1. `next(calc)` starts the generator and reaches `yield result`.
2. It produces `0` and pauses.
3. `calc.send(10)` sends `10` into the paused `yield` expression.
4. `number` receives `10`.
5. `result` becomes `10`.
6. The generator reaches the next `yield` and produces `10`.

The same process repeats for subsequent values.

**Important:** A generator must be started before sending it a non-`None` value. Calling `.send(10)` on a newly created, unstarted generator raises a `TypeError`.


### 14. Practical Example: Reading Large Files

Generators are particularly useful when processing large files.

```python
def read_products(filename):

    with open(filename, "r", encoding="utf-8") as file:

        for line in file:
            yield line.strip()


for product in read_products("products.txt"):
    print(product)
```

Instead of loading the entire file into memory, the generator produces one line at a time.

This is useful when working with:
- Large CSV files.
- Exported order records.
- Product feeds.
- Application logs.
- Large datasets.

### 15. Important Points to Remember

1. A generator is a special type of iterator.
2. A generator function contains at least one `yield` statement.
3. `yield` produces a value and pauses execution.
4. The generator preserves its local variables and execution position.
5. `next()` resumes execution and retrieves the next value.
6. A generator produces values lazily.
7. Generator expressions use parentheses `()`.
8. `yield from` delegates iteration to another iterable.
9. `.send()` allows values to be sent into a generator.
10. An exhausted generator does not automatically restart.
11. Generators can reduce memory usage when processing large sequences.

### Quick Recap

```python
def generate_numbers(limit):

    for number in range(1, limit + 1):
        yield number


numbers = generate_numbers(5)

for number in numbers:
    print(number)
```

**Remember:**

- `return` → Returns a result and finishes the function.
- `yield` → Produces a value and pauses the function.
- Generator → Produces values when needed.
- Lazy evaluation → Values are produced only when requested.