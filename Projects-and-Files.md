# Projects and files

How to create, organize and move your work. A **project** is a set of virtual files saved in the browser.

![Home screen with the Create project button and the My projects list](images/home.png)

## Create a project

1. On the home screen, click **Create project**.
2. If you want, give it a name and pick one of the 51 examples.
3. Click **Go ahead**.

Everything is optional. Without a name, the project is called **New project**, and the first file is `main.safira`.

![New project dialog with the name and the examples](images/new-project.png)

## Save

There is no save button. Safira saves as you type, when you change screens and when you close the page. After a power cut, reopen it and continue.

> [!WARNING]
> Saving depends on the browser. In a power cut, the last seconds can be lost. And clearing browser data deletes your projects. See [[Your data|Your-Data]].

## Rename

| What | How |
|---|---|
| Project, on the home screen | Click the name |
| Project, in the IDE | Click the name at the top of the sidebar |
| File or folder | Right click > **Rename**, or <kbd>F2</kbd> on the open file |

<kbd>Enter</kbd> or a click outside saves. <kbd>Esc</kbd> cancels. A name already in use is refused. Tabs and breakpoints follow the new name.

## Create files and folders

Use the two round buttons in the sidebar, or the right click. The item appears in the tree with a selected provisional name: type over it or press <kbd>Enter</kbd> to keep it. A file with no extension gets `.safira`.

![A program creates a folder, then a file is created in the sidebar and opened](images/files.gif)

Programs create files too. A `create the file "data/notes.txt"` makes the folder and the file appear in the sidebar.

## Organize

The right click, the ⋮ button of the row, or a long press on a phone opens the actions of an item:

![Right click menu with Rename, Move, Download and Delete](images/files.png)

| Action | With a mouse | With the keyboard |
|---|---|---|
| Change the order | Drag | <kbd>Alt</kbd> + <kbd>↑</kbd> or <kbd>↓</kbd> |
| Put in a folder | Drag to the folder | <kbd>Alt</kbd> + <kbd>M</kbd>, which opens the folder list |
| Download | Right click > **Download** | Context menu |
| Delete | Right click > **Delete** | Context menu |

**Download** gives you the file as it is. A folder comes as a `.zip`. **Delete** always asks for confirmation.

## Export and import

To back up or move to another computer, use `.zip`.

| You want to | How |
|---|---|
| Export from the home screen | The project's **Export** button |
| Export from the IDE | **File > Export project (.zip)** |
| Create a project from a `.zip` | **Import project (.zip)**, or drop the file on the home screen |
| Bring files into the open project | **File > Import .zip into this project** |

Limits of an imported `.zip`:

- Up to **500 files** and **4 MB** in total.
- Binary files, like images, are skipped.
- Paths that try to leave the project are refused.
- The `.zip` does not keep the order chosen in the sidebar.

## Delete a project

On the home screen, click **Delete** and confirm. There is no trash: export first if in doubt.

## Hidden version

Every script keeps the language version on a hidden first line, like `#safira 1.1`. You don't need to handle it. See [[Compatibility|Compatibility]].
