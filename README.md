# Basic Salary Tracker Documentation

This document provides a detailed explanation of the `main.py` script, which implements an employee salary tracking system giving a breakdown of the code line-by-line and method-by-method.

## Class: `Employee`

The script defines a single class `Employee` to represent an employee in the system.

### Class Attributes (Lines 2-7)
```python
_base_salaries = {
    'trainee': 1000,
    'junior': 2000,
    'mid-level': 3000,
    'senior': 4000,
}
```
-   **Purpose**: Defines the standard base salaries for different job levels.
-   **Use**: Used to validate input levels and set initial salaries. It is a dictionary where keys are level names (strings) and values are salaries (integers).

### `__init__` Method (Lines 9-16)
```python
def __init__(self, name, level):
```
-   **Purpose**: The constructor method initializes a new instance of the `Employee` class.
-   **Lines 10-11**: Checks if both `name` and `level` are strings. Raises a `TypeError` if they are not.
-   **Lines 12-13**: Checks if the provided `level` is a valid key in the `_base_salaries` dictionary. Raises a `ValueError` if the level is invalid.
-   **Line 14**: `self._name = name` - Assigns the validated name to the protected attribute `_name`.
-   **Line 15**: `self._level = level` - Assigns the validated level to the protected attribute `_level`.
-   **Line 16**: `self._salary = Employee._base_salaries[level]` - Sets the initial salary based on the base salary for that level.

### `__str__` Method (Lines 18-19)
-   **Purpose**: Defines the string representation of the object for end-users.
-   **Use**: When `print(employee)` is called.
-   **Return**: Returns a string in the format "Name: Level".

### `__repr__` Method (Lines 21-22)
-   **Purpose**: Defines the official string representation, typically used for debugging.
-   **Use**: When `repr(employee)` is called or in interactive shells.
-   **Return**: Returns a string showing how to recreate the object, e.g., `Employee('Name', 'Level')`.

### `name` Property (Lines 24-33)
Encapsulates the access to the `_name` attribute.

-   **Getter (`@property`)**:
    -   **Line 26**: Returns the current value of `_name`.
-   **Setter (`@name.setter`)**:
    -   **Line 30-31**: Validates that the new name is a string; raises `TypeError` otherwise.
    -   **Line 32**: Updates the `_name` attribute.
    -   **Line 33**: Prints a confirmation message indicating the name update.

### `level` Property (Lines 35-49)
Encapsulates logic for employee promotion and level management.

-   **Getter (`@property`)**:
    -   **Line 37**: Returns the current value of `_level`.
-   **Setter (`@level.setter`)**:
    -   **Line 41-42**: Checks if the `new_level` exists in the `_base_salaries` dictionary.
    -   **Line 43-44**: Ensures the `new_level` is different from the current level.
    -   **Line 45-46**: Prevents demotion by checking if the base salary of the `new_level` is less than the current level's base salary.
    -   **Line 47**: Prints a message announcing the promotion.
    -   **Line 48**: Automatically updates the `_salary` to match the new level's base salary.
    -   **Line 49**: Updates the `_level` attribute.

### `salary` Property (Lines 51-62)
Encapsulates access and validation for salary changes.

-   **Getter (`@property`)**:
    -   **Line 53**: Returns the current `_salary`.
-   **Setter (`@salary.setter`)**:
    -   **Line 57-58**: Validates that `new_salary` is a number (int or float).
    -   **Line 59-60**: Enforces a business rule that the salary cannot be lower than the base salary for the employee's current level.
    -   **Line 61**: Updates the `_salary` attribute.
    -   **Line 62**: Prints a confirmation message.

## Main Execution Block (Lines 65-68)

This section demonstrates how to use the class.

-   **Line 65**: `charlie_brown = Employee('Charlie Brown', 'trainee')`
    -   Creates a new `Employee` instance named "Charlie Brown" at the 'trainee' level.
-   **Line 66**: `print(charlie_brown)`
    -   Prints the string representation of the object (uses `__str__`). Output: `Charlie Brown: trainee`.
-   **Line 67**: `print(f'Base salary: ${charlie_brown.salary}')`
    -   Accesses the `salary` property and prints it. Output: `Base salary: $1000`.
-   **Line 68**: `charlie_brown.level = 'junior'`
    -   Uses the `level` setter to promote the employee to 'junior'. This will trigger the validation logic, update the salary to 2000, and print a promotion message.
