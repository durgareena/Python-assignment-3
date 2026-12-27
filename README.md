# Python Assignment 3

This assignment contains three beginner-friendly Python programs demonstrating loops, control statements, functions, and user input.

## Task 1: Number Guessing Game

- Generates a random number from 1 to 10 using `random.randint(1, 10)`.
- Uses a `while` loop with 3 valid guessing attempts.
- Prints `Too high` or `Too low` for incorrect guesses.
- Uses `continue` for guesses outside 1 to 10, without counting them as attempts.
- Uses `break` when the number is guessed correctly.
- Uses `while ... else` to print `Better luck next time` after 3 unsuccessful valid guesses.

**Example:**
```text
Guess the secret number 89
Enter number between 1 to 10
Guess the secret number 4
Too high
Guess the secret number 3
correct guess
```

## Task 2: Multiplication Table Generator

- Takes a number from the user.
- Uses `for` and `range(1, 11)` to print its multiplication table from 1 to 10.

**Example (selected lines):**
```text
Enter a number: 6
6 x 1 = 6
6 x 2 = 12
...
6 x 10 = 60
```

## Task 3: BMI Calculator Using Function

- Defines `calculate_bmi(weight, height)`.
- Takes weight in kilograms and height in meters.
- Calculates BMI as `weight / (height ** 2)` and displays the result rounded to 2 decimal places.

**Example:**
```text
Enter your weight in kg: 64
Enter your height in meters: 1.51
Your BMI is: 28.07
```

**Note:** Height must be entered in meters, not centimeters (for example, 151 cm = 1.51 m).

## Requirements

- Python 3
- No third-party packages required (`random` is part of Python's standard library).

## How to Run

1. Open the assignment in a Python environment such as Jupyter Notebook, Google Colab, or VS Code.
2. Run each task's code separately.
3. Enter the requested values when prompted.
4. View the result in the output.

## Concepts Practiced

- `while` loops, `for` loops, and `range()`
- `if`, `elif`, `else`, `break`, and `continue`
- Functions and `return`
- `input()`, `int()`, `float()`, and `round()`
- Random number generation
