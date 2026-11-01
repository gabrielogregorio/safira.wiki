# IDE tour

A reference for the editing screen: what each part, menu and shortcut does.

![The IDE with the menu at the top, files on the left, the editor in the center, output and variables on the right](images/ide.png)

## Parts of the screen

| Part | Where | What it is for |
|---|---|---|
| **Back to projects** | Top left corner | Returns to the home screen |
| **Menu** | Top | File, Run, Learn, Examples, Interface and Help |
| **Run and stop** | Top right corner | Green button runs, red button stops |
| **Tabs** | Below the menu | Open files |
| **A and a** | Beside the suggestions | Increase and decrease the code font |
| **Smart suggestions** | Right of the tabs | Turns suggestions on and off |
| **Sidebar** | Left | Project name, files and folders |
| **Editor** | Center | Where you write. The dots left of the numbers are breakpoints |
| **Output** | Right, top | What the program shows |
| **Variables** | Right, bottom | Value and type of each variable, with search |
| **Status bar** | Bottom | Cursor line and column |

Panels can be resized: drag the dividers with the mouse, or focus one and use the arrow keys. The size is saved.

## Menus

### File

| Item | Does |
|---|---|
| New tab | Creates a new file in the project. <kbd>Ctrl</kbd> + <kbd>N</kbd> |
| Export project (.zip) | Downloads the whole project |
| Import .zip into this project | Brings files from a `.zip` into the open project |
| Format code | Fixes the indentation according to the braces |

### Run

| Item | Shortcut | Does |
|---|---|---|
| Run all | <kbd>Ctrl</kbd> + <kbd>Enter</kbd> or <kbd>F5</kbd> | Runs and stops at breakpoints |
| Run line by line | <kbd>F6</kbd> | Stops at each line |
| Run to breakpoint | <kbd>F7</kbd> | Runs to the first red dot |
| Stop execution | | Ends the program |
| Toggle breakpoint | <kbd>F10</kbd> | Turns the dot on the cursor line on or off |
| Clear breakpoints | | Removes all of them |

How to use each one: [[Debugging|Debugging]].

### Learn

Opens a short example as a new file in the project. There are 21, one per concept, like Variables, Lists and Handle errors.

### Examples

Opens a ready-made program as a new file. There are 30, like Dinosaur, Mini RPG, Crystal ball and Liftoff, plus songs: Sapphire Sky, Oh! Susanna, Malagueña, Mo Li Hua, Sakura Sakura and the opening of Asa Branca.

![The Examples menu open, with the ready-made programs](images/menu-examples.png)

### Interface

| Item | Does |
|---|---|
| Theme | Light, Dark or Simple |
| Accessibility | Modes for color blindness, low vision, light and motion |
| Language | The five interface languages |
| Code font | JetBrains Mono or Istok Web |
| Sound | Turns sounds on and off |
| Increase and Decrease font | The same as A and a |
| Full screen | <kbd>F11</kbd> |

Details in [[Themes, languages and sounds|Themes-Languages-and-Sounds]] and [[Accessibility|Accessibility]].

### Help

| Item | Does |
|---|---|
| Lesson mode | Turns on [Lesson mode](Lesson-Mode). It disappears after the cat leaves |
| Available commands | Lists the language commands |
| Report a bug | Opens the issues page |
| Community blog | Opens this wiki |

## Suggestions

As you type, the suggestion appears in gray italics with a **Tab** label. Press <kbd>Tab</kbd> to accept. On a phone, tap the suggestion.

![Typing sho, the suggestion completes the command](images/suggestions.gif)

Suggestions complete commands, whole lines, names in the file, `import` paths and function calls with their parameters, including from imported files. They are painted over the text and change nothing until you accept.

To turn them off, use the **Smart suggestions** switch.

## Output and input

The output is a terminal. When the program asks for something, the **Type here and press Enter** field appears right below it. What you type goes to the program.

When it ends, the output shows `Script finished in ... seconds`. Running again clears the output.

### Program area

The output is also where a program hears the keyboard: click it, or reach it with <kbd>Tab</kbd>, and the keys go to the program. Click anywhere else and they stop. See [Keyboard](Language-Guide#keyboard).

The button in its top right corner **maximizes** the program area over the whole screen, with a larger font, which is good for games and animations. The same button minimizes it.

## Variables

After a run, or during a pause, the table lists name, value and type. Use **Search variables** to filter, and hover over the type to read the explanation.

| Type shown | Means |
|---|---|
| `float` | Number |
| `string` | Text |
| `booleano` | True or false |
| `lista` | List of values |

## Shortcuts

| Shortcut | Action |
|---|---|
| <kbd>Ctrl</kbd> + <kbd>Enter</kbd> or <kbd>F5</kbd> | Run, or continue during a pause |
| <kbd>F6</kbd> | Run line by line |
| <kbd>F7</kbd> | Run to breakpoint |
| <kbd>F10</kbd> | Toggle breakpoint |
| <kbd>F11</kbd> | Full screen |
| <kbd>F2</kbd> | Rename the open file |
| <kbd>Ctrl</kbd> + <kbd>N</kbd> | New tab |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | Force a save. Not needed |
| <kbd>Alt</kbd> + <kbd>↑</kbd> and <kbd>Alt</kbd> + <kbd>↓</kbd> | Move an item in the sidebar |
| <kbd>Alt</kbd> + <kbd>M</kbd> | Move an item to a folder |
| <kbd>Tab</kbd> | Accept a suggestion, or indent the line |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | Leave the editor by keyboard |
| <kbd>Esc</kbd> | Close a menu or dialog |

## On a phone

The IDE becomes one screen at a time, with buttons to switch between **Files**, **Code**, **Output** and **Variables**. Buttons are at least 44 pixels. Opening a file, an example or a tab goes straight to **Code**, and the **a** button shrinks the code down to size 12.

| Home screen | IDE |
|---|---|
| <img src="images/phone-home.png" alt="Home screen on a phone, with large buttons" width="260"> | <img src="images/phone-ide.png" alt="IDE on a phone, showing the panel buttons" width="260"> |

The ⋮ button of each file and folder opens the same menu as the right click, and so does a long press.

## Addresses

Each screen has its own address, which works with the browser back button and can be bookmarked.

| Address | Screen |
|---|---|
| `#/` | Home screen |
| `#/new` | Create project |
| `#/new/16-listas` | Create project with an example chosen |
| `#/projects/<id>/<file>` | A file of a project |
| `#/aquarium` | Full screen aquarium |
| `#/globe` | Full screen globe |

Example: <https://gabrielogregorio.github.io/safira/#/new/16-listas>.

> [!NOTE]
> A project address only works in the browser where the project was created. To share, use the `.zip` export.
