# Chapter 23: The Timer (While Loops)

A **`for` Loop** is great when you know *how many* times to repeat something. Sometimes, though, you do not know the exact number of turns in advance; you just want to keep going *while* a **Condition** stays `True`.

### 1. The Trap

If you write a Loop that checks a Condition, but forget to change the Variable inside the Loop:

```python
energy = 3
while energy > 0:
    print("Still running!")
```

Because `energy` stays `3` forever, `energy > 0` is always `True`, creating an **Infinite Loop** that never stops on its own.

### 2. The Tool

A **`while` Loop** checks its **Condition** before every single round. As long as the Condition is `True`, the **indented** block repeats; as soon as it becomes `False`, the Loop stops.

**Example:**

```python
countdown = 3

while countdown > 0:
    print(countdown)
    countdown = countdown - 1

print("Blast off!")
```

### 3. The Task

Set `coins = 0`. Write a **`while` Loop** that runs while `coins < 3`, prints `"Collecting a coin..."`, and adds `1` to `coins` (`coins = coins + 1`) on each turn.

* [Chapter 23 Task](https://colab.research.google.com/github/EthylOH/EthylOH-Python/blob/main/lessons/chapter-23/chapter-23.ipynb)

### 4. Challenge

Create a simple guessing Loop. Set `secret = "apple"` and ask `guess = input("Guess the fruit: ")`. Use a `while guess != secret:` Loop that keeps asking `guess = input("Try again! Guess the fruit: ")` until they get it right, then print `"You got it!"` after the Loop finishes.

### 5. Solution

* [Chapter 23 Solution](https://colab.research.google.com/github/EthylOH/EthylOH-Python/blob/main/lessons/chapter-23/chapter-23-solution.ipynb)
