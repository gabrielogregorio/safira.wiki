# Getting started

In this tutorial you write a program that talks to a person, makes a decision and repeats itself. It takes 5 minutes and needs no prior knowledge. All you need is a browser.

![Creating a project, writing two lines and running them](images/first-program.gif)

## 1. Create a project

1. Open <https://gabrielogregorio.github.io/safira/>.
2. Click **Create project**.
3. Click **Go ahead**. The name and the example are optional.

That's it: you are in the IDE, with the cursor in the editor.

## 2. Make the computer speak

Delete whatever is in the editor and write:

```python
show "Hello, world!"
```

Press <kbd>Ctrl</kbd> + <kbd>Enter</kbd> or click the green run button. The dark panel shows:

```text
Hello, world!
```

> [!TIP]
> A program is a list of orders. The computer follows them from top to bottom, one line at a time.

Text goes between double quotes. Without quotes, Safira assumes it is the name of a variable.

## 3. Keep a value

A **variable** is a small box with a name. It holds a value for you to use later:

```python
name = "Ana"
show "Hello, " + name
```

Output:

```text
Hello, Ana
```

The `+` joins the text and the variable. Notice the space before the closing quote in `"Hello, "`: without it, the result would be `Hello,Ana`.

## 4. Ask a question

Replace the fixed value with what the person types:

<!-- safira: input "Bia" -->
```python
show "What is your name?"
name = what the user types
show "Hello, " + name
```

When it runs, the program stops and waits. Type a name in the field below the output and press <kbd>Enter</kbd>. If you type `Bia`, you see:

```text
What is your name?
Hello, Bia
```

## 5. Make a decision

To do math with what was typed, ask for a number. The `if` chooses what to do:

<!-- safira: input "20" -->
```python
show "How old are you?"
age = the number that the user enters

if age is greater than or equal to 18 then {
    show "You can get a driver's license"
} else {
    show "Not yet"
}
```

With `20`, the output is:

```text
How old are you?
You can get a driver's license
```

The braces `{` and `}` mark what belongs to each path. Only one of the two blocks runs.

## 6. Repeat

```python
repeat 3 times {
    show "💎"
}
```

Output:

```text
💎
💎
💎
```

## 7. Add color and sound

Put `in color` after the text, and use `play` to play a note. Check that the Safira sound is on, with the speaker icon or **Interface > Sound**.

```python
show "Well done!" in color green
play C, E, G for 300ms
```

The text appears in green, and you hear three notes:

```text
Well done!
```

`C` is the note Do, `D` is Re, `E` is Mi, and so on. The time says how long each note lasts.

## 8. Put it all together

Here is a small game. Write it, run it and try to get it right:

<!-- safira: input "4" "7" -->
```python
secret = 7
guess = 0

while guess is different from secret {
    show "Guess the number from 1 to 10:"
    guess = the number that the user enters
}

show "You got it! 🎉"
```

With the guesses `4` and `7`, the output is:

```text
Guess the number from 1 to 10:
Guess the number from 1 to 10:
You got it! 🎉
```

The `while` repeats the block until the condition stops being true.

## What you learned

- [x] Show text with `show`
- [x] Keep values in variables
- [x] Ask with `what the user types`
- [x] Decide with `if` and `else`
- [x] Repeat with `repeat` and `while`
- [x] Use color with `in color` and sound with `play`

## Next steps

1. Take [[Lesson mode|Lesson-Mode]], which checks your answers.
2. Open the **Learn** and **Examples** menus in the IDE: there are 43 programs to read and change, including songs.
3. Use the [[Language guide|Language-Guide]] when you need a new command.
4. If a red message appears, see [[Common errors|Common-Errors]].
