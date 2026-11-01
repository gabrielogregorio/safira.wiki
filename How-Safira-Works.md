# How Safira works

An overview for anyone who wants to understand or change the code. The detailed, always current reference is [`docs/architecture.md`](https://github.com/gabrielogregorio/safira/blob/main/docs/architecture.md). This page holds the reasoning.

## The central idea

Safira runs only in the browser. There is no server, and a program never reaches the disk, the network or storage. Almost everything follows from that: the language lives isolated in a Web Worker, and files are virtual.

```mermaid
flowchart TB
    subgraph Page[Page: main thread]
        UI[React screens]
        Store[Projects in localStorage]
    end
    subgraph Worker[Web Worker]
        Runner[RunnerSession]
        Interp[Interpreter]
        VFS[Virtual files]
    end
    UI -- Project files --> Runner
    Runner --> Interp
    Interp --> VFS
    Runner -- Output, variables and pauses --> UI
    UI <--> Store
```

## From sentence to result

```mermaid
flowchart LR
    A[Program text] --> B[Tokenizer]
    B --> C[Phrase table]
    C --> D[Parser]
    D --> E[Syntax tree]
    E --> F[Interpreter]
    F --> G[Effects]
```

| Stage | File | Role |
|---|---|---|
| Tokenizer | `src/language/tokenizer.ts` | Splits words, numbers, text and comments |
| Phrases | `src/language/commands.json` | Every phrase of every language, longest first |
| Parser | `parser.ts`, `expressionParser.ts` | Builds the syntax tree |
| Interpreter | `interpreter.ts` | Walks the tree |
| Versions | `version.ts` | Reads the hidden line and the list of supported versions |

### Why a phrase table

In a usual language, each command is a reserved word. Here, a command is a phrase like `is greater than or equal to`, and each language has its own. They all live in `commands.json`, and every language is always active. That is why they can be mixed.

### Why the parser never fails

An unknown line does not stop the program from being read. It becomes an invalid statement that only fails **when it runs**. That way, `try` can catch even a command that does not exist.

## Pausing without freezing the page

The interpreter is a **generator**. Instead of doing things, it yields effects, and whoever drives it decides how to serve each one.

```mermaid
sequenceDiagram
    participant I as Interpreter
    participant D as driveExecution
    participant U as Interface
    I->>D: output "Hello"
    D->>U: shows it in the output
    I->>D: input
    D->>U: asks for typing
    U-->>D: "Ana"
    D-->>I: continues with "Ana"
    I->>D: step on line 4
    Note over D,U: With a breakpoint, waits for the user
    U-->>D: Continue
    D-->>I: continues
```

That is what allows waiting for typing, honoring a `wait` and stopping at breakpoints without blocking anything. The stop button terminates the Worker, so it works even in an infinite loop.

## Code organization

| Folder | Responsibility |
|---|---|
| `src/language` | The language. No dependency on React or the DOM |
| `src/runtime` | Drives the interpreter in the Worker |
| `src/projects` | Storage, file tree and `.zip` |
| `src/routing` | Hash addresses |
| `src/ui` | Screens and components |
| `src/content/<locale>` | Examples and lessons, with the same file names in each language |
| `src/lessons` | Challenge checking, in its own Worker |
| `src/settings`, `src/i18n` | Settings and translations |

## How tests protect the project

```mermaid
flowchart TB
    G[Python golden] --> Regression[Old scripts stay the same]
    M[Command matrix] --> Langs[Every command in every language]
    U[Unit tests] --> Cov[100% coverage]
    E[E2E with axe] --> Screen[Real Worker and accessibility]
```

- **Golden:** outputs recorded from the original Python. They are never regenerated.
- **Matrix:** each command alone, in pairs, nested and with each kind of value, in the five languages.
- **Unit:** each layer is tested beside its code, with a 100% floor on four metrics.
- **Content:** for each language, each solution passes its challenge, the starting code fails it and each example runs.
- **E2E:** Playwright with axe, in the three themes and at widths from 320 to 1440 pixels.

## Known weak spots

The full list is in [Known gaps](https://github.com/gabrielogregorio/safira/blob/main/docs/architecture.md#known-gaps). The main ones:

- Content in the five languages loads at once, which weighs on the bundle.
- `localStorage` does not promise a disk write at the moment of a power cut.
- Previews are not removed from `gh-pages` when a pull request closes.
