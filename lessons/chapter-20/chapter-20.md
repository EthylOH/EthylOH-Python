# Chapter 20: The Fork in the Road (`elif` and `else`)

Right now, if an `if` Condition is `False`, your program simply does nothing and moves on. Often, you want a backup plan, or several different paths depending on the situation.

### 1. The Trap

If you stack a bunch of separate `if` Statements for grades or choices:

```python
grade = 95
if grade >= 90:
    print("A")
if grade >= 80:
    print("B")
```

Both blocks are **independent**, so a score of `95` would print both `"A"` and `"B"` unless you link the choices together.

### 2. The Tool

* **`elif`** (short for **"else if"**) checks a new Condition *only if* the `if` (or earlier `elif`) above it was `False`.
* **`else`** runs only when *none* of the `if` or `elif` Conditions above it were `True`. It needs no Condition of its own.

**Example:**

```python
temp = 22

if temp > 30:
    print("Turn on the AC!")
elif temp >= 20:
    print("Nice weather outside.")
else:
    print("Put on a sweater.")
```

### 3. The Task

Ask the user for a password using `input("Enter password: ")`. Use **`if`** to print `"Access granted!"` if it equals `"python123"`, and **`else`** to print `"Wrong password!"` otherwise.

* [Chapter 20 Task](https://colab.research.google.com/github/EthylOH/EthylOH-Python/blob/main/lessons/chapter-20/chapter-20.ipynb)

### 4. Challenge

Create a traffic-light responder. Ask the user to type `"red"`, `"yellow"`, or `"green"` using `input("Light color: ")`. Use **`if`**, **`elif`**, and **`else`** to print what a driver should do for each color, plus a fallback message if they type something else.

### 5. Solution

* [Chapter 20 Solution](https://colab.research.google.com/github/EthylOH/EthylOH-Python/blob/main/lessons/chapter-20/chapter-20-solution.ipynb)
