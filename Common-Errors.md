# Common errors

When something goes wrong, the IDE paints the line red and shows the message above the output, with the line number. Sometimes a hint and a **See an example** button appear too.

![The line with the error in red and the explanation above the output](images/error.png)

> [!TIP]
> The line number is the best place to start. Look at that line and the one before it. To watch the program run slowly, see [[Debugging|Debugging]].

> [!NOTE]
> Messages here are shown exactly as they appear. Some English messages read awkwardly, so this page explains what each one really means.

**On this page:** [The variable does not exist](#the-variable-does-not-exist) · [Unknown command](#unknown-command) · [Braces](#braces) · [Numbers and text](#numbers-and-text) · [Functions](#functions) · [Lists](#lists) · [Files](#files) · [The program never ends](#the-program-never-ends) · [No error, but wrong](#no-error-but-wrong)

## The variable does not exist

**Missing quotes.** Without quotes, the word is the name of a variable.

<!-- safira: error -->
```python
city = Lima
```

Message:

```text
You need to define the variable 'Lima'
```

Fix: `city = "Lima"`.

**Case matters.** `Name` and `name` are different things.

<!-- safira: error -->
```python
Name = "Ana"
show name
```

Message:

```text
You need to define the variable 'name'
```

**The variable was not created yet.** Safira reads from top to bottom. Create the variable on a line above where you use it.

## Unknown command

The line does not match any command.

<!-- safira: error -->
```python
x = 1
if x equal to 1 then show "one"
```

Message:

```text
An unknown command was found: 'if x equal to 1 then show "one"'
```

| Written | Correct |
|---|---|
| `if x equal to 1` | `if x is equal to 1` |
| `if x is 1` | `if x is equal to 1` |
| `if name is "Ana"` | `if name is equal to "Ana"` |
| `if x greater than 0` | `if x is greater than 0` |
| `if x is less than or equal to 1` | `if x is less than or equal a 1`, or `if x <= 1` |
| `repeat 2 {` | `repeat 2 times {` |
| `repeat 1 time {` | `repeat 1 times {` |
| `wait 1s` | `wait 1 s` |
| `wait 100 milliseconds` | `wait 100 ms` |
| `full name = "Ana"` | `full_name = "Ana"` |
| `x += 1` or `x++` | `increase 1 in x` |
| `SHOW "hi"` | `show "hi"` |
| `show 'hi'` | `show "hi"` |

> [!TIP]
> Keep **Smart suggestions** on and accept with <kbd>Tab</kbd>. The suggestion already has the right sentence.

## Braces

Every `{` needs a `}`.

<!-- safira: error -->
```python
repeat 2 times {
    show "hi"
```

Message:

```text
You need to close a {
```

An extra `}` gives `You used more {than usual`. Despite the text, the problem in this case is a `}` too many.

**Format code**, in the **File** menu, fixes the indentation and makes a missing brace easy to see.

An `else` without an `if` before it is also an error. The message below says "snag", but it means `else`:

<!-- safira: error -->
```python
else {
    show "hi"
}
```

Message:

```text
You need to define a condition, to test the snag
```

## Numbers and text

**Letters where a number was expected.**

<!-- safira: input "abc" error -->
```python
age = the number that the user enters
```

Message, after typing `abc`:

```text
You said you wanted to enter a number, but you entered text: "abc"
```

To keep going anyway, use `try`, as in [Handle errors](Language-Guide#handle-errors).

**Text where a number was expected.**

<!-- safira: error -->
```python
points = "ten"
increase 1 in points
```

Message:

```text
The variable 'points' is not numeric!
```

**Math with text.** Here "account" means the calculation.

<!-- safira: error -->
```python
show "a" * 3
```

Message:

```text
Unable to complete account
```

**Division by zero.**

<!-- safira: error -->
```python
show 10 / 0
```

Message:

```text
It is not possible to divide by zero
```

**Upper case on a number.** `in upper case` only works with text.

<!-- safira: error -->
```python
x = 1
show x in upper case
```

Message:

```text
To convert between upper and lower case, you need to enter a string
```

**Inverted raffle.** The first value must be **lower** than the second, despite what the end of the message says.

<!-- safira: error -->
```python
x = a random number between 5 and 1
```

Message:

```text
Value 1 is greater than value 2
```

## Functions

| Message | What happened |
|---|---|
| `The function 'g' does not exist` | The function was not created, or is spelled differently |
| `The function 'f' has '1' parameters, you need to pass them!` | Values are missing in the parentheses |
| `The "f" function has 1 parameters, but you passed 2 parameters!` | Too many values |
| `The function called itself too many times` | The function has no end. Check the stop condition |

Create the function **before** calling it:

<!-- safira: error -->
```python
greet()

function greet() {
    show "hi"
}
```

Message:

```text
The function 'greet' does not exist
```

## Lists

The first position is 1 and the last is the size of the list.

<!-- safira: error -->
```python
list of colors receive "blue", "green"
show list of colors in position 5
```

Message:

```text
The position is above the list size:
```

Creating a list needs the word `list`. `colors = "blue", "green"` is an unknown command.

Removing a value that is not in the list is also an error:

<!-- safira: error -->
```python
list of colors receive "blue"
remove "purple" from the list of colors
```

Message:

```text
is not on the list
```

## Files

`add` and `overwrite` do not create the file.

<!-- safira: error -->
```python
add "hi" to the file "new.txt"
read the file "new.txt"
```

Message:

```text
The file 'new.txt' does not exist!
```

Put `create the file "new.txt"` before it. For `import`, check the name and the folder:

<!-- safira: error -->
```python
import "none"
```

Message:

```text
Error opening the library 'none.safira'
```

## The program never ends

A loop whose condition never becomes false runs forever. Click the red stop button: it always works, because the program runs apart from the page.

Look for a variable that should change inside the `while` and does not. If the **Type here and press Enter** field is visible, the program is just waiting for your answer.

## No error, but wrong

| What appears | Cause | Fix |
|---|---|---|
| `Hello,Ana` | Missing space inside the quotes | `"Hello, " + name` |
| `51` instead of `6` | Math with typed text | Use `the number that the user enters` |
| `32` instead of `5` | One side is text | Remove the quotes from the number |
| Everything on one line | `print` and `display` do not end the line | Use `show` |
| `True` and `False` | This is how Safira shows true and false | Use an `if` to show another text |
| The `if` never runs | `"10"` is not equal to `10` | Compare values of the same type |
| A variable changed by itself | Variables are global, even inside functions | Use different names |
| Nothing appears and there is no error | The program never reached `show`, or `clear` erased the output | Check with [Debugging](Debugging) |

Your case is not here? See the [[FAQ|FAQ]] or [open an issue](https://github.com/gabrielogregorio/safira/issues/new/choose).
