# Hidden gems

Commands that are easy to miss, each with a fun program in the **Examples** menu. All of these programs exist in the five languages.

| Program | What it shows off |
|---|---|
| 🔮 Crystal ball | `save the answer in`, `inserting` |
| 🕵️ Secret code | `replace`, `in upper case`, pieces of a text |
| 🎒 Adventurer's backpack | `list of ... with 3 positions`, `at the start of`, `remove`, `have`, `the size of the list of`, `do nothing` |
| 🏴‍☠️ Pirate's chest | `try`, `except`, `if it doesn't go wrong`, `finally` |
| 💣 Self-destructing letter | `the file ... exists`, `overwrite`, `delete the file` |
| ✍️ Math in words | `plus`, `minus`, `multiplied by`, `divided by`, `elevated by`, `receives parameters`, `passing parameters`, `type of` |
| 🦘 Super jump | `hold`, `on release`, `increase` |
| ⚔️ Mini RPG | `press`, functions, lists and a whole game |
| 🦖 Dinosaur | `press`, `wait` with a variable and a game that speeds up |

## Crystal ball

`inserting` fills each `%` of a text, which reads better than a chain of `+`:

<!-- safira: input "Will it rain?" -->
```python
show "Ask a question:"
save the answer in question
show "You asked: %" inserting question
```

With `Will it rain?`:

```text
Ask a question:
You asked: Will it rain?
```

## Secret code

`replace` changes every copy of a text inside a variable:

```python
message = "hello there"
replace "e" with "3" in the variable message
replace "o" with "0" in the variable message
show message in upper case
```

Output:

```text
H3LL0 TH3R3
```

## Pirate's chest

`try` has four parts, and most people only use two:

<!-- safira: input "20" -->
```python
try {
    coins = the number that the user enters
} except {
    show "Numbers only!"
} if it doesn't go wrong {
    show "Each pirate gets " + coins / 4
} finally {
    show "🦜 The sharing is over!"
}
```

With `20`:

```text
Each pirate gets 5
🦜 The sharing is over!
```

## Math in words

Math can be written in words, and functions can too, with no parentheses:

```python
function total receives parameters a, b {
    show a multiplied by b
    show a elevated by b
}

total passing parameters 3, 2
```

Output:

```text
6
9
```

## Do nothing

`do nothing` fills a path of a condition that needs no action, which makes the choice clear:

```python
list of bag receive "potion"
if have "potion" in the list of bag then show "You can heal!" else do nothing
```

Output:

```text
You can heal!
```

## Super jump

`hold` stays true while the key is down, and `on release` runs once. Together they make a charge bar. Click the output to give it the keyboard:

<!-- safira: skip -->
```python
power = 0

while true {
    if press Esc then interrupt
    if hold Space then increase 1 in power

    on release Space {
        show "A jump of % meters!" inserting power
        power = 0
    }

    wait 100 ms
}
```

See every command in the [[Language guide|Language-Guide]].
