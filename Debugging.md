# Debugging

Debugging means watching a program walk slowly to find where it leaves the plan. With Safira, you stop at any line and check the value of each variable.

![Setting a breakpoint, stepping line by line and watching the variables change](images/debugging.gif)

## Stop at a line

1. Click the dot left of the line number. It turns red.
2. Run with <kbd>Ctrl</kbd> + <kbd>Enter</kbd> or <kbd>F7</kbd>.
3. The program stops **before** running that line, and the bar shows **Paused on line 4**.
4. Check the values in **Variables**.

![Program paused on line 4, with total 0 and number 1 in the variables table](images/breakpoint.png)

By keyboard, leave the cursor on the line and press <kbd>F10</kbd>.

> [!TIP]
> A dot on a comment or an empty line stops at the next command.

## Move forward

| Button | Shortcut | Does |
|---|---|---|
| **Next line** | <kbd>F6</kbd> | Runs one line and stops again |
| **Continue** | <kbd>Ctrl</kbd> + <kbd>Enter</kbd> or <kbd>F7</kbd> | Goes on to the next breakpoint or the end |
| Stop | | Ends the program |

To start already stopped on the first line, use **Run line by line**, with <kbd>F6</kbd>. No breakpoint needed.

## A complete example

This program should add 1 to 3 and show 6, but it shows 3:

```python
total = 0

for each number from 1 to 3 {
    total = number
}

show "End: " + total
```

Output:

```text
End: 3
```

1. Set a breakpoint on the line `total = number`.
2. Run it. At the first stop, `number` is `1` and `total` is `0`.
3. Press **Continue**. `number` is `2` and `total` is `1`.
4. Press **Continue**. `number` is `3` and `total` is `2`.

`total` only repeats the last `number`, so it never accumulates. The fix is to add:

```python
total = 0

for each number from 1 to 3 {
    total = total + number
}

show "End: " + total
```

Output:

```text
End: 6
```

## Other techniques

- **A temporary `show`.** Add `show "got here"` to find out if a part runs.
- **`type of`.** If a calculation gives a strange result, `show type of x` tells you whether `x` is text or a number.
- **`try`.** Catch the error so the program continues while you investigate.

## Clean up

Click the red dot to turn it off, or use **Run > Clear breakpoints**. Breakpoints are saved in the project.

> [!NOTE]
> The dots work with mouse and touch. By keyboard, use <kbd>F10</kbd>. See [[Accessibility|Accessibility]].
