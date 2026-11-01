# Recipes

Short programs to copy, run and change. Each one solves a real problem using what is in the [[Language guide|Language-Guide]]. The IDE has 50 more in the **Learn** and **Examples** menus, including songs like Sakura Sakura and Oh! Susanna.

**On this page:** [Race start lights](#race-start-lights) · [Calculator](#calculator) · [Class average](#class-average) · [Times table](#times-table) · [Odd or even](#odd-or-even) · [Guessing game](#guessing-game) · [Raffle](#raffle) · [Traffic light](#traffic-light) · [To-do list in a file](#to-do-list-in-a-file) · [Music](#music) · [Your own library](#your-own-library)

## Race start lights

Five red lights, a random hold, then green. It uses most of the language: variables, input, a function, a loop, a condition, a random number, sound, color and a list.

<!-- safira: input "Ana" -->
```python
# 🏁 Race start lights
show "Driver name?"
driver = what the user types
lamps = ""

function light() {
    lamps = lamps + "🔴"
    clear
    show lamps
    play C for 300ms
    wait 1 second
}

repeat 5 times {
    light()
}

hold = a random number between 1 and 3
wait hold seconds
clear

if hold is greater than 2 then show "Long wait!"
show "🟢 GO, " + driver + "!" in color green
play C5, E5, G5 for 200ms

list of podium receive "Max", "Lia"
add driver at the start of the list of podium

scroll through the list of podium assigning in car {
    show "🏆 " + car
}
```

Output at the end, with `Ana`:

```text
🟢 GO, Ana!
🏆 Ana
🏆 Max
🏆 Lia
```

## Calculator

Uses a function and prevents division by zero.

<!-- safira: input "10" "4" -->
```python
function divide(a, b) {
    try {
        show a + " / " + b + " = " + (a / b)
    } except {
        show "You can't divide by zero"
    }
}

show "First number:"
x = the number that the user enters
show "Second number:"
y = the number that the user enters

show x + " + " + y + " = " + (x + y)
divide(x, y)
```

With `10` and `4`:

```text
First number:
Second number:
10 + 4 = 14
10 / 4 = 2.5
```

## Class average

Adds up the values of a list.

```python
list of grades receive 7, 8.5, 10, 6

total = 0
scroll through the list of grades assigning in grade {
    total = total + grade
}

average = total / the size of the list of grades
show "Average: " + average

if average is greater than or equal to 7 then {
    show "The class passed" in color green
} else {
    show "The class needs a retake" in color red
}
```

Output:

```text
Average: 7.875
The class passed
```

## Times table

<!-- safira: input "7" -->
```python
show "Times table of which number?"
n = the number that the user enters

for each i from 1 to 3 {
    show "% x % = %" inserting n, i, n * i
}
```

With `7`:

```text
Times table of which number?
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
```

Change the `3` to `10` to see the whole table.

## Odd or even

The `%` operator gives the remainder of a division.

<!-- safira: input "9" -->
```python
n = the number that the user enters

if n % 2 is equal to 0 then show "Even" else show "Odd"
```

With `9`:

```text
Odd
```

## Guessing game

Draws a number and gives hints.

<!-- safira: free input "1" -->
```python
secret = a random number between 1 and 20
tries = 0
guess = 0

while guess is different from secret {
    show "Your guess:"
    guess = the number that the user enters
    tries = tries + 1

    if guess is less than secret then show "Higher ⬆️"
    if guess is greater than secret then show "Lower ⬇️"

    if tries is equal to 5 then {
        show "Out of tries. It was " + secret
        interrupt
    }
}

show "You got it in " + tries + " tries! 🎉"
```

## Raffle

Picks a name from a list.

<!-- safira: free -->
```python
list of names receive "Ana", "Bia", "Caio", "Davi"

total = the size of the list of names
winner = a random number between 1 and total

show "🎉 The winner is " + list of names in position winner
```

## Traffic light

`clear` with `wait` makes an animation.

```python
repeat 2 times {
    clear
    show "🔴 Stop"
    wait 4 seconds

    clear
    show "🟢 Go"
    wait 4 seconds

    clear
    show "🟠 Caution"
    wait 2 seconds
}
```

Output at the end:

```text
🟠 Caution
```

## To-do list in a file

The file stays in the project and appears in the sidebar. Run it twice and watch the list grow.

<!-- safira: input "Study" -->
```python
if the file "todo.txt" does not exist then {
    create the file "todo.txt"
}

show "New task:"
task = what the user types
add task + "\n" to the file "todo.txt"

show "Your tasks:"
show read the file "todo.txt"
```

With `Study`:

```text
New task:
Your tasks:
Study
```

## Music

Plays the start of *Twinkle, Twinkle, Little Star*. Check that the Safira sound is on.

```python
play C, C, G, G, A, A for 300ms
play G for 600ms
play F, F, E, E, D, D for 300ms
play C for 600ms
show "🎵"
```

Output:

```text
🎵
```

## Your own library

Keep functions in another file. Create the file `calculations.safira` from the sidebar with this content:

```python
function double(n) {
    return n * 2
}
```

And use it in `main.safira`:

<!-- safira: skip -->
```python
import "calculations"

show double(21)
```

Output:

```text
42
```

To try it without creating the file by hand, the program can write it:

```python
create the file "calculations.safira"
overwrite "function double(n) {\n    return n * 2\n}" to the file "calculations.safira"

import "calculations"
show double(21)
```

Output:

```text
42
```
