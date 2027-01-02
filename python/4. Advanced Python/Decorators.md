### 1. What Are Decorators?

A decorator is a function that takes another function, adds or modifies its behavior, and returns a function.

In simple words:

**A decorator allows us to add extra functionality to an existing function without modifying its original code.**

For example, imagine an application where you want to:
- Log whenever a function executes.
- Check whether a user is authenticated.
- Measure function execution time.
- Check user permissions.
- Cache function results.

Instead of writing the same logic inside every function, you can create a decorator and reuse it.
Decorators are commonly used in Python frameworks such as Flask and FastAPI.

### 2. Understanding Functions as Objects

Before understanding decorators, you need to know that Python treats functions as first-class objects.

This means you can:
1. Store a function in a variable.
2. Pass a function as an argument.
3. Return a function from another function.

**Example 1: Assigning a function to a variable**

```python
def greet():
    print("Hello!")

message = greet
message()
```

**Output:**
Hello!

Notice that we assigned `greet` without parentheses.
- `greet` refers to the function itself.
- `greet()` executes the function.

**Example 2: Passing a function as an argument**

```python
def greet():
    print("Hello!")


def execute_function(function):
    function()


execute_function(greet)
```

**Output:**
Hello!

Here, `greet` is passed as an argument to another function.
This concept is important for understanding decorators.

### 3. Returning a Function From Another Function

Python also allows a function to return another function.

```python
def outer_function():

    def inner_function():
        print("Inside inner function")

    return inner_function


result = outer_function()
result()
```

**Output:**
Inside inner function

This is the basic mechanism behind decorators.

### 4. Creating Your First Decorator

Let's create a simple decorator.
Suppose we want to print a message before and after a function executes.

```python
def my_decorator(function):

    def wrapper():
        print("Before function execution")
        function()
        print("After function execution")

    return wrapper

def greet():
    print("Hello!")

greet = my_decorator(greet)
greet()
```

**Output:**
Before function execution
Hello!
After function execution

The original `greet` reference is replaced with the returned wrapper function.
Now, calling `greet()` executes the wrapper.

### 5. The `@` Decorator Syntax

Python provides a shorter syntax for applying decorators.

Instead of writing:

```python
greet = my_decorator(greet)
```

You can write:

```python
@my_decorator
def greet():
    print("Hello!")
```

Complete example:

```python
def my_decorator(function):

    def wrapper():
        print("Before function execution")
        function()
        print("After function execution")

    return wrapper

@my_decorator
def greet():
    print("Hello!")

greet()
```

**Output:**
Before function execution
Hello!
After function execution

The following two approaches are equivalent:

```python
greet = my_decorator(greet)
```

And:

```python
@my_decorator
def greet():
    print("Hello!")
```

The `@` syntax makes decorators easier to read and use.

### 6. Decorators With Function Arguments

Our previous decorator only works with functions that take no arguments.
What if the original function accepts arguments?

We can use `*args` and `**kwargs` in the wrapper.

```python
def my_decorator(function):

    def wrapper(*args, **kwargs):

        print("Executing function")
        result = function(*args, **kwargs)
        print("Function execution completed")

        return result

    return wrapper

@my_decorator
def add(a, b):
    return a + b

result = add(10, 20)
print(result)
```

**Output:**
Executing function
Function execution completed
30

Understanding:
- `*args` receives positional arguments.
- `**kwargs` receives keyword arguments.
- `function(*args, **kwargs)` forwards the arguments to the original function.
- `return result` preserves the original function's return value.

This is a common decorator structure.

### 7. Why Use `functools.wraps()`?

When a decorator replaces a function with a wrapper, the resulting function can lose the original function's metadata.

For example:
- Original function name.
- Original documentation.
- Original module information.

Python provides `functools.wraps()` to preserve this metadata.

**Without `wraps()`:**

```python
def my_decorator(function):

    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)

    return wrapper


@my_decorator
def greet():
    """Display a greeting."""
    print("Hello!")

print(greet.__name__)
```

**Output:**
wrapper

The function name becomes `wrapper`.

**With `wraps()`:**

```python
from functools import wraps

def my_decorator(function):

    @wraps(function)
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)

    return wrapper

@my_decorator
def greet():
    """Display a greeting."""
    print("Hello!")

print(greet.__name__)
print(greet.__doc__)
```

**Output:**
greet
Display a greeting.

**Important:** Use `@wraps(function)` in your own decorators unless you have a specific reason not to.

### 8. Practical Example: Execution Time Decorator

Imagine you want to measure how long different functions take to execute.
Instead of repeating timing logic inside every function, create one reusable decorator.

```python
import time
from functools import wraps

def calculate_time(function):

    @wraps(function)
    def wrapper(*args, **kwargs):

        start_time = time.perf_counter()
        result = function(*args, **kwargs)
        end_time = time.perf_counter()
        execution_time = end_time - start_time

        print(f"Execution time: {execution_time:.4f} seconds")
        return result

    return wrapper

@calculate_time
def process_products():
    time.sleep(2)
    print("Products processed")

process_products()
```

**Output will be similar to:**
Products processed
Execution time: 2.00XX seconds

The decorator measures execution time without changing the original function's implementation.
`time.perf_counter()` is suitable for measuring elapsed time.

### 9. Decorators With Arguments

Sometimes we want to pass configuration values to a decorator.
For example, we want to create a decorator that accepts a custom number of retries.
To achieve this, we use an additional outer function.

```python
from functools import wraps

def repeat(times):

    def decorator(function):

        @wraps(function)
        def wrapper(*args, **kwargs):

            for i in range(times):
                print(f"Execution {i + 1}")
                function(*args, **kwargs)

        return wrapper

    return decorator

@repeat(3)
def greet():
    print("Hello!")

greet()
```

**Output:**
Execution 1
Hello!
Execution 2
Hello!
Execution 3
Hello!

### 10. Multiple Decorators on One Function

Python allows multiple decorators on the same function.

```python
from functools import wraps

def first_decorator(function):

    @wraps(function)
    def wrapper():
        print("First decorator - Before")
        function()
        print("First decorator - After")

    return wrapper


def second_decorator(function):

    @wraps(function)
    def wrapper():
        print("Second decorator - Before")
        function()
        print("Second decorator - After")

    return wrapper

@first_decorator
@second_decorator
def greet():
    print("Hello!")

greet()
```

**Output:**
First decorator - Before
Second decorator - Before
Hello!
Second decorator - After
First decorator - After


Important:

```python
@first_decorator
@second_decorator
def greet():
    pass
```

Is equivalent to:

```python
greet = first_decorator(second_decorator(greet))
```

Decorators are applied from bottom to top.
But during execution, the outermost wrapper runs first.

### 11. Built-in Decorators in Python

Python provides several built-in decorators.

#### `@staticmethod`

Defines a method that does not automatically receive `self` or `cls`.

```python
class Calculator:

    @staticmethod
    def add(a, b):
        return a + b


print(Calculator.add(10, 20))
```

Output:
30

#### `@classmethod`

Defines a method that receives the class as its first argument.

```python
class Product:

    category = "Electronics"

    @classmethod
    def get_category(cls):
        return cls.category

print(Product.get_category())
```

Output:
Electronics

#### `@property`

Allows a method to be accessed like an attribute.

```python
class Product:

    def __init__(self, price):
        self._price = price

    @property
    def price(self):
        return self._price

product = Product(5000)
print(product.price)
```

Output:
5000

These decorators were introduced in our OOP topics. Now you can understand that they are special decorator-based features.

### 12. Where Are Decorators Used in Real Projects?

Decorators are widely used in Python frameworks and applications.

| Purpose | Example |
|---|---|
| Authentication | Check whether a user is logged in |
| Authorization | Check user permissions |
| Logging | Record function execution |
| Performance | Measure execution time |
| Caching | Store function results |
| Validation | Validate function inputs |
| Rate limiting | Limit function or endpoint calls |
| Framework routing | Register API routes |

For example, FastAPI uses decorators to register routes:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/products")
def get_products():
    return {"products": ["Laptop", "Mouse"]}
```

Here, `@app.get("/products")` is a decorator that registers the function as a GET endpoint.

### 13. Important Points to Remember

1. A decorator modifies or extends a function's behavior without changing its original implementation.
2. A decorator receives a function and returns a function or another callable.
3. `@decorator_name` is shorthand for applying a decorator.
4. The wrapper function contains the additional functionality.
5. Use `*args` and `**kwargs` to support different function arguments.
6. Use `functools.wraps()` to preserve function metadata.
7. Decorators can accept configuration arguments.
8. Multiple decorators can be applied to one function.
9. `@staticmethod`, `@classmethod` and `@property` are built-in decorator-based features.
10. Decorators are commonly used for authentication, logging, caching and API routing.

### Quick Recap

A basic decorator:

```python
from functools import wraps


def my_decorator(function):

    @wraps(function)
    def wrapper(*args, **kwargs):

        print("Before execution")

        result = function(*args, **kwargs)

        print("After execution")

        return result

    return wrapper


@my_decorator
def greet(name):
    print(f"Hello, {name}!")


greet("Aman")
```

**Remember the flow:**

```text
Original Function
       |
       v
Decorator
       |
       v
Wrapper Function
       |
       v
Additional Functionality
       |
       v
Original Function Executes
```