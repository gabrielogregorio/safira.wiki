# Language guide

A reference for every command, with the real output of each example. The examples are in English. To see the same command in other languages, use [[Commands by language|Commands-by-Language]].

**On this page:** [General rules](#general-rules) · [Show on screen](#show-on-screen) · [Variables and values](#variables-and-values) · [Math](#math) · [Text](#text) · [Ask the user](#ask-the-user) · [Conditions](#conditions) · [Loops](#loops) · [Lists](#lists) · [Functions](#functions) · [Files](#files) · [Import another file](#import-another-file) · [Handle errors](#handle-errors) · [Time and music](#time-and-music) · [Keyboard](#keyboard) · [Stop and clear](#stop-and-clear)

## General rules

- **One order per line.** To put two on the same line, separate them with `;`.
- **Commands and names are case sensitive.** `show` works and `Show` does not. `Name` and `name` are different variables.
- **Text uses double quotes.** Single quotes do not work.
- **A comment starts with `#`.** Safira ignores the rest of the line. Inside a text, `#` is just a character.
- **Spaces at the start of a line change nothing**, but they make code easier to read. **Format code**, in the **File** menu, tidies them.
- **All languages are always active.** You can mix commands in the same program.

```python
# This is a comment.
show "one"; show "two"
show "the # here is text" # and this is another comment
```

Output:

```text
one
two
the # here is text
```

## Show on screen

`show` writes a value and moves to the next line. It has several synonyms:

| You want to | Write |
|---|---|
| Show and end the line | `show`, `write`, `println`, `printf` |
| Use the full sentence | `show on the screen`, `show on screen`, `write on the screen`, `print on the screen` |
| Stay on the same line | `show on this line`, `print on this line`, `print`, `display` |

```python
show "First line"
show on this line "Good "
show on this line "morning!"
show ""
show "Last line"
```

Output:

```text
First line
Good morning!
Last line
```

> [!IMPORTANT]
> `print` and `display` **do not end the line**, to stay compatible with old scripts. To end the line, use `show`. See [[Compatibility|Compatibility]].

### With color

Put `in color` after or before the text. Names, `#331`, `#ff1122` and `0xff1122` all work:

```python
show "Blue" in color blue
show "Pink" in color pink
show "Hexadecimal" in color #ff1122
show in color #331 "Short, with the color first"
show "Another format" in color 0xff1122
```

Output, without the colors:

```text
Blue
Pink
Hexadecimal
Short, with the color first
Another format
```

Color names: `blue`, `green`, `red`, `yellow`, `orange`, `purple`, `violet`, `pink`, `black`, `white`, `gray`, `grey`, `brown`, `cyan`, `magenta`, `gold`, `silver`, `turquoise`. Portuguese and Spanish names work too, like `azul`, `vermelho` and `rojo`.

> [!NOTE]
> The color can come from a variable: `tone = "#00ff00"` and then `show "Hi" in color tone`. A word that is neither a color nor a variable is an error.

### Fill in a text

`inserting` replaces each `%` in the text with a value, in order:

```python
show "Hi, %! You are % years old." inserting "Ana", 20
```

Output:

```text
Hi, Ana! You are 20 years old.
```

## Variables and values

Create a variable with `=` or with words like `receives`, `is worth`, `equals` or `has the value of`:

```python
name = "Ana"
age receives 20
height is worth 1.65
active = true

show name
show age
show height
show active
```

Output:

```text
Ana
20
1.65
True
```

Variable names use letters, numbers and `_`, start with a letter and have no spaces. `full_name` works and `full name` does not.

### Value types

| Type | Example | What `type of` answers |
|---|---|---|
| Number, with or without decimals | `10`, `2.5`, `-3` | `float` |
| Text | `"Hello"` | `string` |
| True or false | `true`, `false` | `booleano` |
| List | `list of colors receive "blue", "green"` | `lista` |

```python
show type of 10
show type of "Hello"
show type of true
```

Output:

```text
float
string
booleano
```

> [!TIP]
> In the IDE variables table, hover over the type to read an explanation in your language.

## Math

| Operation | Symbol | In words | Example | Result |
|---|---|---|---|---|
| Add | `+` | `plus` | `2 + 3` | `5` |
| Subtract | `-` | `minus` | `5 - 3` | `2` |
| Multiply | `*` | `multiplied by` | `2 * 3` | `6` |
| Divide | `/` | `divided by` | `7 / 2` | `3.5` |
| Remainder | `%` | | `7 % 3` | `1` |
| Power | `**` | `elevated by` | `2 ** 3` | `8` |

Parentheses and the usual order of operations apply:

```python
show 2 + 3 * 4
show (2 + 3) * 4
show 2 elevated by 10
show 10 divided by 4
```

Output:

```text
14
20
1024
2.5
```

### Increase and decrease

```python
points = 10
increase 5 in points
show points
decrease 2 in points
show points
```

Output:

```text
15
13
```

Shortcuts like `points += 1` and `points++` do not exist. Use `increase` or `points = points + 1`.

### Random number

<!-- safira: free -->
```python
die = a random number between 1 and 6
show "You rolled " + die
```

The first value must be lower than the second.

> [!NOTE]
> Decimal numbers can come out imprecise, as in almost every language: `0.1 + 0.2` shows `0.30000000000000004`.

## Text

### Join

The `+` joins text. If one side is text, the other becomes text:

```python
show "Hello, " + "world"
show "Grade: " + 10
show "3" + 2
show 1 + 2 + " points"
show "points: " + 1 + 2
```

Output:

```text
Hello, world
Grade: 10
32
3 points
points: 12
```

### Upper and lower case

```python
name = "ana maria"
show name in upper case
show name in lower case
show name in capitalized
```

Output:

```text
ANA MARIA
ana maria
Ana maria
```

`to upper` and `to lower` also work.

### Pieces of a text

Counting starts at 1, and the end is included:

```python
word = "Safira"
show word[2:4]
show word[1:1]
```

Output:

```text
afi
S
```

### Replace

```python
sentence = "I like coffee"
replace "coffee" with "tea" in the variable sentence
show sentence
```

Output:

```text
I like tea
```

### Line break

`\n` inside a text breaks the line. Other codes, like `\t`, appear as they are. A text cannot contain double quotes.

```python
show "Line one\nLine two"
```

Output:

```text
Line one
Line two
```

## Ask the user

| You want | Write |
|---|---|
| Text | `name = what the user types` |
| A number | `age = the number that the user enters` |
| Text, as a sentence | `save the answer in name` |

<!-- safira: input "Ana" "30" -->
```python
show "Name?"
name = what the user types
show "Age?"
age = the number that the user enters
show name + " will be " + (age + 1)
```

With `Ana` and `30`:

```text
Name?
Age?
Ana will be 31
```

`save the answer in` reads like speech and puts what is typed in the variable:

<!-- safira: input "7" -->
```python
show "What is your grade?"
save the answer in grade
show "Grade: " + grade
```

With `7`:

```text
What is your grade?
Grade: 7
```

> [!NOTE]
> `save the answer in` arrived in version 1.1.0. It gives you text, like `what the user types`.

The sentence accepts natural variations:

| Part | English | Português | Español |
|---|---|---|---|
| Verb | `save`, `store`, `keep`, `put` | `guarde`, `guarda`, `salve`, `salva`, `armazene`, `coloque`, `anote`, or `guardar`, `salvar`, `armazenar`, `colocar`, `anotar` | `guarda`, `guarde`, `guardar`, `salva`, `salvar` |
| What | `the answer`, `answer`, `the response`, `response`, `what the user types` | `a resposta`, `resposta`, `a resposta do usuário`, `o que o usuário digitar`, `o que for digitado` | `la respuesta`, `respuesta`, `lo que escribe el usuario` |
| Where | `in`, `to`, `into`, `as`, `in the variable` | `em`, `na`, `no`, `na variável` | `en`, `en la`, `en el`, `en la variable` |

Any combination works: `put the response into grade`, `salve o que o usuário digitar na nota`. The IDE only suggests the main form.

> [!WARNING]
> `what the user types` always gives you text. If you add to it, `"5" + 1` becomes `51`. To do math, ask for `the number that the user enters`.

If someone types letters where a number is expected, the program stops with an error. To avoid that, see [Handle errors](#handle-errors).

## Conditions

```python
grade = 7

if grade is greater than or equal to 9 then {
    show "Excellent"
} else if grade is greater than or equal to 6 then {
    show "Passed"
} else {
    show "Failed"
}
```

Output:

```text
Passed
```

### Comparisons

| Question | In words | Symbol |
|---|---|---|
| Equal | `is equal to`, `equals` | `==` |
| Different | `is different from`, `is not equal to` | `!=` |
| Greater | `is greater than` | `>` |
| Less | `is less than` | `<` |
| Greater or equal | `is greater than or equal to` | `>=` |
| Less or equal | `is less than or equal a` | `<=` |

> [!IMPORTANT]
> The sentence must be exact. `if x is equal to 1` works. `if x equal to 1` and `if x is 1` are errors. When in doubt, accept the suggestion with <kbd>Tab</kbd>.

> [!WARNING]
> "Less or equal" really is `is less than or equal a`, ending in `a`. `is less than or equal to` is an error. The symbol `<=` avoids the problem.

### Combine conditions

Use `and` when both must be true, and `or` when one is enough. Parentheses make it clearer:

```python
age = 30
has_ticket = true

if age is greater than 17 and has_ticket then {
    show "You can enter"
}

if (age < 12) or (age > 60) then {
    show "Half price"
} else {
    show "Full price"
}
```

Output:

```text
You can enter
Full price
```

### On one line

For something short, skip the braces:

```python
name = "Gabriel"
if name is equal to "Gabriel" then show "Yes!"
if name is equal to "Ana" then show "Hi, Ana" else show "Who are you?"
```

Output:

```text
Yes!
Who are you?
```

You can also write `if x > 5 { ... }`, without `then`.

> [!NOTE]
> Text and numbers are never equal: `"10"` is different from `10`.

## Loops

### A number of times

```python
repeat 2 times {
    show "Hello!"
}
```

Output:

```text
Hello!
Hello!
```

The number can come from a variable. Decimals round down: `repeat 2.5 times` runs twice. The word is always `times`, even for one: `repeat 1 time` is an error.

### While it is true

```python
counter = 3

while counter is greater than 0 {
    show counter
    counter = counter - 1
}

show "Go!"
```

Output:

```text
3
2
1
Go!
```

> [!CAUTION]
> If the condition never becomes false, the program never ends. Press the red stop button: it always works.

### Forever

`repeat forever` runs until something stops it, which is the usual shape of a game or an animation. `loop forever` and `forever` work too, and in Portuguese `repita pra sempre`, `repita para sempre` and `para sempre`.

```python
turn = 0

repeat forever {
    turn = turn + 1
    if turn == 3 then break
    show turn
}

show "Done"
```

Output:

```text
1
2
Done
```

Use `break`, `interrupt` or the red stop button to leave. Inside a game, add a short `wait`, or the program uses the whole processor. `repeat forever` arrived in version 1.1.0.

### Counting from one number to another

The count includes both numbers and works forwards and backwards. `for` alone also works, as in `for i from 1 to 3`:

```python
for each number from 1 to 3 {
    show number
}

for each number from 3 to 1 {
    show number
}
```

Output:

```text
1
2
3
3
2
1
```

### Going through each item

`scroll through` goes through a list or the letters of a text:

```python
list of fruits receive "grape", "apple"

scroll through the list of fruits assigning in fruit {
    show fruit
}

scroll through "Hi" assigning in letter {
    show letter
}
```

Output:

```text
grape
apple
H
i
```

### Skip and leave

| Command | Does |
|---|---|
| `continue` | Jumps to the next round |
| `break` | Leaves the loop |

```python
for each number from 1 to 5 {
    if number is equal to 2 then continue
    if number is equal to 4 then break
    show number
}
```

Output:

```text
1
3
```

## Lists

A list keeps several values in one variable. The **first position is 1**.

```python
list of shopping receive "apple", "bread"

add "milk" at the end of the list of shopping
add "coffee" at the start of the list of shopping
add "egg" in position 2 of the list of shopping
remove "bread" from the list of shopping

show shopping
show list of shopping in position 1
show the size of the list of shopping
```

Output:

```text
['coffee', 'egg', 'apple', 'milk']
coffee
4
```

| You want to | Write |
|---|---|
| Create with values | `list of names receive "Ana", "Bia"` |
| Create with empty positions | `list of names with 3 positions` |
| Read a position | `list of names in position 2` |
| Change a position | `list of names in position 2 = "Caio"` |
| Add at the end | `add "Caio" at the end of the list of names` |
| Add at the start | `add "Caio" at the start of the list of names` |
| Add at a position | `add "Caio" in position 2 of the list of names` |
| Remove by value | `remove "Caio" from the list of names` |
| Get the size | `the size of the list of names` |
| Check for a value | `if have "Ana" in the list of names then` |

```python
list of grades receive 7, 9

if have 9 in the list of grades then {
    show "There is a 9"
}

list of grades in position 1 = 10
show grades
```

Output:

```text
There is a 9
[10, 9]
```

A list accepts values of different types. Once created, it can be used by name (`shopping`) or as `list of shopping`.

## Functions

A function gives a name to a block of code. It only runs when called:

```python
function greet(name) {
    show "Hello, " + name + "!"
}

greet("Ana")
greet("Bia")
```

Output:

```text
Hello, Ana!
Hello, Bia!
```

With `return`, the function gives back a value and ends at once:

```python
function sum(a, b) {
    return a + b
}

total = sum(2, 3)
show total
show sum(sum(1, 1), 8)
```

Output:

```text
5
10
```

There is also a form in words:

```python
function double receives parameters number {
    show number * 2
}

double passing parameters 4
```

Output:

```text
8
```

> [!WARNING]
> **All variables are global, including parameters.** A variable changed inside a function stays changed outside it. Use different names so you don't overwrite a value by accident.

```python
total = 1

function change() {
    total = 2
}

change()
show total
```

Output:

```text
2
```

A function that calls itself works, as long as it has an end. Without one, Safira stops with an error.

## Files

Files are **virtual**: they live inside the project, appear in the sidebar and never touch the computer's disk.

```python
create the file "data/notes.txt"
add "Buy bread" to the file "data/notes.txt"
add " and milk" to the file "data/notes.txt"

text = read the file "data/notes.txt"
show text

overwrite "All new" to the file "data/notes.txt"
show read the file "data/notes.txt"

if the file "data/notes.txt" exists then {
    delete the file "data/notes.txt"
}

if the file "data/notes.txt" does not exist then {
    show "Deleted"
}
```

Output:

```text
Buy bread and milk
All new
Deleted
```

| You want to | Write |
|---|---|
| Create | `create the file "a.txt"` |
| Write at the end, without a line break | `add "text" to the file "a.txt"` |
| Replace all content | `overwrite "text" to the file "a.txt"` |
| Read | `read the file "a.txt"` |
| Delete | `delete the file "a.txt"` |
| Test | `if the file "a.txt" exists then`, or `does not exist`. The name goes in quotes, not in a variable |

> [!IMPORTANT]
> `add` and `overwrite` need the file to exist. Use `create the file` first. Creating a file that already exists is not an error.

See how this looks in the IDE in [[Projects and files|Projects-and-Files]].

## Import another file

`import` runs another `.safira` file from the project. Everything it creates becomes available. The search starts in the current file's folder and then goes to the project root, with or without `.safira`:

```python
create the file "library.safira"
overwrite "age = 25" to the file "library.safira"

import "library"
show age
```

Output:

```text
25
```

Valid forms: `import "library"`, `import "library.safira"`, `import "./lib/util"` and `import "lib/util.safira"`. The IDE suggests the project's files.

## Handle errors

Code inside `try` does not bring the program down:

```python
try {
    show 1 / 0
} except {
    show "You can't divide by zero"
} if it doesn't go wrong {
    show "All good"
} finally {
    show "Always runs"
}

show "The program continues"
```

Output:

```text
You can't divide by zero
Always runs
The program continues
```

| Block | When it runs |
|---|---|
| `except` | Something failed in `try` |
| `if it doesn't go wrong` | Nothing failed |
| `finally` | Always |

The blocks after `try` are optional. An unknown line is also an error that `try` catches.

A useful example: asking for a number without breaking the program.

<!-- safira: input "abc" -->
```python
try {
    age = the number that the user enters
    show age
} except {
    show "That is not a number"
}
```

With `abc`:

```text
That is not a number
```

## Time and music

### Wait

```python
show "Ready..."
wait 1 second
show "Go!"
wait 500 ms
wait 0.5 seconds
```

Output:

```text
Ready...
Go!
```

Units: `second`, `seconds`, `s`, `millisecond` and `ms`, always **with a space** after the number. `wait 1 s` works and `wait 1s` does not. `wait 100 milliseconds` is also an error: use `ms`.

### Play notes

`play` works with letters (`C` to `B`) and with names (`Do`, `Ré`, `Mi`, `Fá`, `Sol`, `Lá`, `Si`). A number picks the octave, `#` raises a semitone and `R` is a rest.

```python
play C for 1s
play D# for 0.5
play C, E, G for 500ms
play C2#, R, Sol for 200ms
show "End of the song"
```

Output:

```text
End of the song
```

Unlike `wait`, here `1s` can be written together. A number with no unit counts as seconds. In a list, each note lasts the given time.

> [!NOTE]
> Notes follow the Safira sound switch. With sound off, the program still waits for each note, but nothing plays. See [[Themes, languages and sounds|Themes-Languages-and-Sounds]].

## Keyboard

A program can react to keys while it runs, which makes games possible. These are conditions, so they work with `if`, `while`, `and` and `or`.

> [!IMPORTANT]
> **Click the output area first.** A program only hears the keys while that area has the focus, so typing in the editor never reaches it. While the program listens and the area has no focus, a button reminds you. On a phone, arrows and Enter appear on the screen.

| Word | True when |
|---|---|
| `press` | The key went down. Once per press |
| `hold` | The key is down right now, for as long as it stays down |
| `release` | The key went up. Once per release |

```python
if press Enter then show "You pressed Enter"
```

Check keys inside a loop, with a short `wait`, so the program keeps listening:

<!-- safira: skip -->
```python
x = 0

while true {
    if press Esc then interrupt
    if hold Right then x = x + 1
    if press Up or press W then show "Jump!"

    on release Enter {
        show "Released at " + x
    }

    wait 30 ms
}
```

`on release Enter {` is the same as `if release Enter then {`, and `on press` works too.

### Naming the keys

Case never matters: `Enter`, `enter` and `ENTER` are the same key, and so are `A` and `a`.

| Key | Names |
|---|---|
| Arrows | `Up`, `Down`, `Left`, `Right`, `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight`, and in Portuguese `Cima`, `Baixo`, `Esquerda`, `Direita`, `pra cima` |
| Others | `Enter`, `Space`, `Esc`, `Tab`, `Shift`, `Alt`, `Backspace`, `Delete` |
| Letters and digits | `A`, `w`, `7` |
| Combinations | `Shift+Enter`, `Shift+A` |

Combinations with <kbd>Ctrl</kbd> never reach a program: they stay with the browser, so shortcuts like reload keep working.

The key can also come from a text or a variable:

<!-- safira: skip -->
```python
jump_key = "Space"

if press jump_key then show "Jump!"
if press "Shift+Enter" then show "Sent"
```

A name that is no key gives the error `The key 'banana' does not exist`. See a complete game in the **Mini RPG**, in the **Examples** menu.

> [!NOTE]
> Keys arrived in version 1.1.0.

## Stop and clear

| Command | Does |
|---|---|
| `clear` | Erases the output. Good for animations |
| `interrupt` | Ends the program at once |
| `do nothing` | Nothing. Useful for a path of a condition that needs no action |

```python
show "This disappears"
clear
show "This stays"
interrupt
show "This never appears"
```

Output:

```text
This stays
```

> [!NOTE]
> `interrupt` ends everything, without running even the `finally` of a `try`.

### Do nothing

```python
points = 5

if points is greater than 3 then {
    do nothing
} else {
    show "Keep trying"
}

show "Done"
```

Output:

```text
Done
```

> [!NOTE]
> `do nothing` arrived in version 1.1.0. In Portuguese it is `não faça nada`, and in Spanish `no hagas nada`.
