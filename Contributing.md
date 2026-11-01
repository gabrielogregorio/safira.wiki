# Contributing

A practical guide to the most common tasks. The official rules are in [`CONTRIBUTING.md`](https://github.com/gabrielogregorio/safira/blob/main/CONTRIBUTING.md). Set up your environment with [[Running locally|Running-Locally]].

## The flow

```mermaid
gitGraph
    commit id: "main"
    branch dev
    commit id: "dev"
    branch your-change
    commit id: "test and code"
    checkout dev
    merge your-change
    branch release/1.1.0
    commit id: "version in package.json"
    checkout main
    merge release/1.1.0 tag: "1.1.0"
```

1. Branch from `dev` and open the pull request to `dev`.
2. Add tests with the behavior. A bug fix brings a regression test.
3. Run `pnpm run check:all`.

A new version comes from a `release/X.Y.Z` branch into `main`, with the same version in `package.json`. The merge creates the tag and the release. Other merges only publish the site.

## Before opening the pull request

- [ ] The new test fails without the change
- [ ] `pnpm run check:all` passes
- [ ] Interface text goes through `t()`, in the five languages
- [ ] Commits are one line, in English, with no conventional prefix
- [ ] `CHANGELOG.md` is updated if users will notice the change

## Add a command

1. Add the phrases to `src/language/commands.json`.
2. Teach the parser and the interpreter.
3. Create the scenario in `src/language/matrix/scenarios.ts`.
4. Fill in the five dictionaries of `src/language/matrix/dialects.ts`.
5. Run `pnpm run unit:matrix`.

> [!IMPORTANT]
> The order of the rules in `parser.ts` is part of the language. Changing it can change the meaning of existing programs.

## Add an example

Create the `.safira` file in the five folders of `src/content/<locale>/examples`, with the **same name**. The first line is `#safira 0.9`, and the next one, with `#`, becomes the title.

## Add or change a lesson

A lesson is a Markdown file in `src/content/<locale>/lessons`. The `# title` names it, each `## section` is a step with a `safira` block, and the comments explain. A challenge also has `solution` and `check` blocks:

```json
{ "uses": ["repeat|while"], "exact": false, "hint": "Shown after a failure", "cases": [{ "inputs": ["4"], "shows": ["8"], "hides": ["9"] }] }
```

| Field | Means |
|---|---|
| `uses` | Required syntax. `a\|b` accepts either |
| `exact` | If `true`, case, accents and punctuation count |
| `hint` | Hint after a failure |
| `inputs` | What the program receives |
| `shows` | What must appear, in order |
| `hides` | What must not appear |

Content tests guarantee that the solution passes and the starting code fails.

## Translate

Interface text lives in `src/i18n/dictionaries.ts`, and language messages in `src/language/messages.json`. Each new text needs an entry in the five languages: `pt-br`, `en-us`, `es`, `zh-cn` and `ja`.

## What never to do

> [!CAUTION]
> - Regenerate `legacyGolden.json` or rewrite `legacyExamples`. They prove old scripts work.
> - Lower a coverage or accessibility floor to make a test pass.
> - Save browser data without `storageKey`. A reset only removes its own prefix, because all sites of an account share one origin.

## Report without coding

- **Bug or idea:** [issue forms](https://github.com/gabrielogregorio/safira/issues/new/choose).
- **Security flaw:** [private form](https://github.com/gabrielogregorio/safira/security/advisories/new).
- **Accessibility barrier:** it counts as a bug.

Everyone taking part follows the [Code of Conduct](https://github.com/gabrielogregorio/safira/blob/main/CODE_OF_CONDUCT.md).
