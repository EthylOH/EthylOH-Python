# Chapter 17: The Truth Detector (Booleans)

Now your program needs a way to keep track of simple yes-or-no facts, like whether a game is over or a player has a key.

### 1. The Trap

If you try to store a "true" or "false" answer using quotation marks like this:

```python
is_game_over = "True"
```

The computer treats `"True"` as regular text (a String), not an actual truth value. It cannot tell the difference between `"True"` and `"banana"` when making decisions.

### 2. The Tool

A **Boolean** is a Data Type that can only have one of two values: `True` or `False` (always with a capital first letter and no quotation marks).

**Example:**

```python
has_key = True
```

When you write `True` or `False` without quotes, Python recognizes it as a built-in truth value rather than plain text.

### 3. The Task

Create two Variables: one called `is_hungry` set to `True`, and one called `has_homework` set to `False`. Print both of them out.

* [Chapter 17 Task](https://colab.research.google.com/github/EthylOH/EthylOH-Python/blob/main/lessons/chapter-17/chapter-17.ipynb)

### 4. Challenge

Write a program that sets up three **Boolean Variables** for a video game character (such as `is_jumping`, `has_shield`, and `is_invisible`). Print each Variable with a short label so the player can see their character's current status.

### 5. Solution

* [Chapter 17 Solution](https://colab.research.google.com/github/EthylOH/EthylOH-Python/blob/main/lessons/chapter-17/chapter-17-solution.ipynb)
