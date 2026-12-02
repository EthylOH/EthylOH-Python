# Chapter 21: The Rule Combine (Logical Operators)

Sometimes one Condition is not enough. You might want to check if a player has *both* a key and a torch, or if the user typed `"yes"` *or* `"y"`.

### 1. The Trap

If you try to check two Conditions at once by writing `and` or `or` carelessly:

```python
if choice == "yes" or "y":
```

In Python, `"y"` by itself is treated as a **non-empty String** (which counts as `True`), so that Condition would be `True` even if the user typed `"no"`. Every **Comparison** needs to be written out clearly.

### 2. The Tool

**Logical Operators** combine **Boolean Expressions**:

* **`and`** : `True` only if **both** sides are `True`.
* **`or`** : `True` if **at least one** side is `True`.
* **`not`** : Flips a **Boolean** (`True` becomes `False`, and `False` becomes `True`).

**Example:**

```python
answer = input("Play again? (yes/y): ")

if answer == "yes" or answer == "y":
    print("Starting a new round!")
```

### 3. The Task

Create two Variables: `has_ticket = True` and `is_vip = False`. Write an **`if` Statement** using **`and`** that prints `"Backstage pass unlocked!"` only when both are `True`.

* [Chapter 21 Task](https://colab.research.google.com/github/EthylOH/EthylOH-Python/blob/main/lessons/chapter-21/chapter-21.ipynb)

### 4. Challenge

Write a program that asks the user for their age (as an **Integer**) and whether they have a permission slip (`"yes"` or `"no"`). Use **`and`** to check if they are `>= 13` **and** have `"yes"` for a permission slip to join a trip, and use **`else`** to explain they cannot go yet.

### 5. Solution

* [Chapter 21 Solution](https://colab.research.google.com/github/EthylOH/EthylOH-Python/blob/main/lessons/chapter-21/chapter-21-solution.ipynb)
