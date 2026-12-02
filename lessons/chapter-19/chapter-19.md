# Chapter 19: The Scale (Comparison Operators)

**Booleans** like `True` and `False` are useful, but most of the time you are comparing numbers or text, like checking if a score is high enough or if a password matches.

### 1. The Trap

If you try to check whether two things are equal using a single equals sign (`=`):

```python
if score = 100:
```

Python will throw an error. A single `=` is for assigning (storing) a value into a Variable, not for comparing two values.

### 2. The Tool

**Comparison Operators** compare two values and produce a **Boolean** (`True` or `False`).

* `==` : Equal to (two equals signs)
* `!=` : Not equal to
* `>` : Greater than
* `<` : Less than
* `>=` : Greater than or equal to
* `<=` : Less than or equal to

**Example:**

```python
score = 85

if score >= 80:
    print("You passed the level!")
```

### 3. The Task

Ask the user for their age using `input()` and convert it with `int(input("How old are you? "))`. Write an `if` Statement that prints `"You can ride the roller coaster!"` if their age is greater than or equal to `12`.

* [Chapter 19 Task](https://colab.research.google.com/github/EthylOH/EthylOH-Python/blob/main/lessons/chapter-19/chapter-19.ipynb)

### 4. Challenge

Build a number-guessing check. Ask the user to type a secret number using `int(input("Guess the number: "))`. Write an `if` Statement using `==` that prints `"Bullseye!"` if their guess equals `7`, and another `if` Statement using `!=` that prints `"Not quite!"` if their guess is not equal to `7`.

### 5. Solution

* [Chapter 19 Solution](https://colab.research.google.com/github/EthylOH/EthylOH-Python/blob/main/lessons/chapter-19/chapter-19-solution.ipynb)
