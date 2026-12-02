# Chapter 18: The Gatekeeper (If-Statements)

A program only feels smart when it changes what it does based on that truth. Right now, your code runs every single line from top to bottom without skipping anything.

### 1. The Trap

If you just write a line of code and hope it only runs when something is true:

```python
print("Access granted!")
```

The computer will print that message every single time, even if the user entered the wrong passcode. There is no **Condition** guarding the code.

### 2. The Tool

An **`if` Statement** lets code run *only* when a **Condition** is `True`. If the Condition is `False`, Python skips the **indented** block underneath it.

**Example:**

```python
has_ticket = True

if has_ticket:
    print("Welcome to the concert!")
```

Notice the **Colon** (`:`) at the end of the `if` line and the **indented** (spaced-in) line underneath. **Indentation** is how Python knows which lines belong inside the `if` block.

### 3. The Task

Set a Variable `is_raining = True`. Write an **`if` Statement** that checks `is_raining` and prints `"Grab an umbrella!"` if it is `True`.

* [Chapter 18 Task](https://colab.research.google.com/github/EthylOH/EthylOH-Python/blob/main/lessons/chapter-18/chapter-18.ipynb)

### 4. Challenge

Create a Variable `battery_low = True` and another Variable `has_charger = True`. Write two separate **`if` Statements**: one that prints a low-battery warning when `battery_low` is `True`, and another that prints a reminder to plug in when `has_charger` is `True`.

### 5. Solution

* [Chapter 18 Solution](https://colab.research.google.com/github/EthylOH/EthylOH-Python/blob/main/lessons/chapter-18/chapter-18-solution.ipynb)
