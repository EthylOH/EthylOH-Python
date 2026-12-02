# Chapter 22: The Assembly Line (For Loops)

Copying and pasting the same line of code ten times gets messy fast, especially if you want to repeat something 100 times or go through a list of items one by one.

### 1. The Trap

If you want to count down from 5 to 1 and type `print()` five separate times:

```python
print(5)
print(4)
print(3)
print(2)
print(1)
```

It works for 5 lines, but if you ever need to repeat an action 50 times or change what happens inside each step, typing it out by hand wastes time and invites typos.

### 2. The Tool

A **`for` Loop** repeats a block of code a set number of times. Pairing it with **`range(n)`** runs the Loop `n` times, starting at `0` by default.

**Example:**

```python
for i in range(5):
    print("Lap number:", i)
```

Here, `i` is a **Loop Variable** that updates on each pass (`0`, `1`, `2`, `3`, `4`), and every **indented** line inside the Loop runs once per pass.

### 3. The Task

Use a **`for` Loop** with **`range(3)`** to print `"Coding is cool!"` three times.

* [Chapter 22 Task](https://colab.research.google.com/github/EthylOH/EthylOH-Python/blob/main/lessons/chapter-22/chapter-22.ipynb)

### 4. Challenge

Write a **`for` Loop** using **`range(1, 6)`** that prints each number multiplied by `2` (for example: `2`, `4`, `6`, `8`, `10`). Add a `#` **Comment** explaining what the Loop does.

### 5. Solution

* [Chapter 22 Solution](https://colab.research.google.com/github/EthylOH/EthylOH-Python/blob/main/lessons/chapter-22/chapter-22-solution.ipynb)
