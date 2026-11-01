# Lesson mode

Lesson mode is a short tutorial inside the IDE. There are **14 lessons and 28 steps**: each lesson shows a ready program for you to run, then sets a challenge. Safira checks your answer by itself.

![The cat teacher introduces the lesson, points at the code and leads to the run button](images/lesson-mode.gif)

## How to start

1. Open a project.
2. In the **Help** menu, choose **Lesson mode**.
3. The cat appears, and a lesson bar takes the place of the file tabs. A **Lesson mode** switch appears beside **Smart suggestions**: turn it off to leave.

The bar has the lesson selector, the step numbers and the previous and next buttons. Your progress shows at the bottom of the screen.

On a phone, the lessons appear as numbered pages at the bottom of the screen, six at a time, and the arrows turn the pages. The bar at the top shows the title of the lesson.

![Lesson bar at the top, with the Lesson mode switch, and the cat saying it will teach you](images/lesson-mode.png)

## How each lesson works

```mermaid
flowchart LR
    A[Read the code] --> B[Run it]
    B --> C[See the result]
    C --> D[Challenge step]
    D --> E[Write the solution]
    E --> F{Passed?}
    F -- Yes --> G[Get the check and move on]
    F -- No --> H[The cat complains and gives a hint]
    H --> E
```

The code does the teaching: the comments, the lines with `#`, explain each thing. The cat only points at where to look.

## The lessons

| # | Lesson | What it trains |
|---|---|---|
| 1 | Talk to me | `show` |
| 2 | The math | Math |
| 3 | Your city | Variables and joining text |
| 4 | Double it | Asking for a number |
| 5 | First and last name | Joining typed text |
| 6 | Count | `for each` |
| 7 | Countdown | `wait` |
| 8 | Traffic light | `repeat` and `clear` |
| 9 | Blinking tree | Animation in the output |
| 10 | Guess | Random numbers and `if` |
| 11 | Shout | Upper case |
| 12 | Shopping list | Lists and `scroll through` |
| 13 | Diary | Virtual files |
| 14 | Color and sound | `in color` and `play` |

## What happens in a challenge

When you run it, Safira runs your program with hidden inputs and checks the result.

- **Case, accents and punctuation are forgiven** in most challenges. The result is what counts.
- **If you get it wrong**, a hint appears and the cat slaps his forehead.
- **If you get it right**, he gives a thumbs up and the step gets a check.
- **If you get stuck**, the lesson list stays free. You can jump to any lesson.

Each step is a real file in the project's `lessons` folder. Saving, breakpoints and the inspector work as in any file. Your progress is kept, even if you change language.

## The end

> [!WARNING]
> Spoiler. In the last lesson the cat loses his patience, tells you to figure things out with the examples and leaves this browser **forever**. The **Lesson mode** item disappears from the menu.

There is only one way to bring the cat back: **Delete everything**, which also deletes your projects. See [[Your data|Your-Data]].

## Next steps

- Continue with the [[Recipes|Recipes]].
- Open the **Examples** menu, listen to the songs and change them.
- Look things up in the [[Language guide|Language-Guide]].
