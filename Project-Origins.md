# Project origins

Safira started in August 2019, early in the career of Gabriel Gregorio, as a natural language programming language for people who had never programmed.

```mermaid
timeline
    title Safira over time
    2019 : First commit, in August
         : Language and IDE in Python with Tkinter
    2021 : Version 0.38, in May
         : Last Python version
    2026 : Complete rewrite for the web
         : Version 1.0.0 in TypeScript
```

## The two Safiras

| | Python version | Web version |
|---|---|---|
| Last version | 0.38 | 1.0.0 |
| Interface | Tkinter, installed on the computer | Browser, nothing to install |
| Execution | Python | TypeScript in a Web Worker |
| Files | Real disk | Virtual, per project |
| Updates | Automatic, by the application | Open the site |
| Languages | Portuguese, English and Spanish | Plus Simplified Chinese and Japanese |
| Phones | No | Yes |

## The rewrite

Version 1.0.0 took Safira to the browser: now the path to the first line of code is opening a link.

Execution compatibility held. Before the Python code left the repository, its outputs were recorded, and that recording became a test that still runs today. See [[Compatibility|Compatibility]].

## What came with 1.0.0

The full list is in the [CHANGELOG](https://github.com/gabrielogregorio/safira/blob/main/CHANGELOG.md). The highlights:

- A web IDE with suggestions, breakpoints and a variables inspector.
- Projects with folders, automatic saving and `.zip`.
- [[Lesson mode|Lesson-Mode]] with 13 lessons in five languages.
- Seven [[accessibility|Accessibility]] modes.
- 100% test coverage and a matrix with every command in every language.

## License

Safira is distributed under the [MIT license](https://github.com/gabrielogregorio/safira/blob/main/LICENSE), by Gabriel Gregorio. The Istok Web and JetBrains Mono fonts use the SIL Open Font License 1.1, and the interface sounds come from Kenney's pack, under CC0. The Brazilian language sound plays the opening of *Asa Branca*, by Luiz Gonzaga and Humberto Teixeira (1947), which is not in the public domain and is not covered by the MIT license.
