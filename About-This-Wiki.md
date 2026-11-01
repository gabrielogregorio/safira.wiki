# About this wiki

Rules to keep this wiki useful, and how to edit it. They apply to people and to AI agents.

## The role of each document

| Document | Role |
|---|---|
| Wiki | How to use Safira, tutorials, troubleshooting |
| [README](https://github.com/gabrielogregorio/safira#readme) | Quick overview and setup |
| [`docs/`](https://github.com/gabrielogregorio/safira/tree/main/docs) | Architecture, security and accessibility, versioned with the code |
| [`CHANGELOG.md`](https://github.com/gabrielogregorio/safira/blob/main/CHANGELOG.md) | What changed in each version |

> [!IMPORTANT]
> The wiki does not move with the code and does not go through pull requests. What must match a version exactly belongs in `docs/`. Here, explain and link to it, without copying.

## The four kinds of page

Each page serves one need, following the [Diátaxis](https://diataxis.fr/) method. Mixing the kinds is the most common mistake: a tutorial full of theory doesn't teach, and a reference with step by step instructions is hard to look things up in.

| Kind | Serves to | Pages |
|---|---|---|
| **Tutorial** | Learn by doing | [Getting started](Getting-Started), [Lesson mode](Lesson-Mode), [Running locally](Running-Locally) |
| **How-to** | Reach a goal | [Projects and files](Projects-and-Files), [Debugging](Debugging), [Recipes](Recipes), [Hidden gems](Hidden-Gems), [Common errors](Common-Errors), [Contributing](Contributing) |
| **Reference** | Look up a fact | [Language guide](Language-Guide), [Commands by language](Commands-by-Language), [IDE tour](IDE-Tour) |
| **Explanation** | Understand why | [How Safira works](How-Safira-Works), [Compatibility](Compatibility), [Project origins](Project-Origins) |

## How to edit

The wiki is a separate git repository:

```bash
git clone https://github.com/gabrielogregorio/safira.wiki.git
cd safira.wiki
# edit, check and publish
git add .
git commit -m "Explain how breakpoints work"
git push origin master
```

- The branch is `master`. Only that branch goes live.
- There are no pull requests: a push publishes at once.
- Prefer editing locally. Editing on the web suggests a generic commit message, and pasting an image there sends the file outside the repository.
- Safira scripts use `python` code blocks only to color strings and comments.

## Conventions

### Files

- ASCII names with hyphens, like `Common-Errors.md`. The name becomes the page title.
- No `\ / : * ? " < > |` in the name and no frontmatter.
- The structure is flat: organization comes from `_Sidebar.md`. Every new page goes there.

### Links

```text
[[Link text|Page-Name]]
[[Link text|Page-Name#section-title]]
[Link text](#title-on-the-same-page)
```

The order is `[[label|page]]`, with the label first. **Inside a table, use `[label](Page)`**, because the bar in `[[ ]]` can split the cell.

### Images

They live in `images/`, always with alternative text:

```text
![What the image shows](images/name.png)
```

- Prefer PNG for screens and a short GIF to show movement.
- Keep GIFs short and under 1 MB. Use few colors and no dithering.
- Record the image again when the screen changes. An old image misleads more than no image.

### Features used here

| Feature | When to use |
|---|---|
| Alerts | `[!NOTE]` for context, `[!TIP]` for a shortcut, `[!IMPORTANT]` for the essential, `[!WARNING]` for risk, `[!CAUTION]` for data loss |
| Mermaid | Flows and sequences |
| Tables | Comparing options or listing commands |
| `<details>` | Frequently asked questions |
| `<kbd>` | Keys |
| Task lists | Limits and checklists |

### Text

- Short sentences, active voice.
- Start with what the person wants to do.
- No em dashes. Prefer a period or a colon.
- Interface terms in bold, exactly as they appear on screen.
- Version specific behavior must name the version.

## Code on the pages

Every example must run. Write the output in a `text` block right after the code, and check it in the IDE before publishing. When this wiki was created, every block was run in the real interpreter and compared with the output written here. Comments like `<!-- safira: input "Ana" -->` before a block keep the inputs used in that check: don't delete them.

## Security

- Keep editing restricted to collaborators, in **Settings > Features**. On a public repository, leaving it open attracts spam: in the Netflix Hystrix wiki, 54% of commits came from spam accounts in one week.
- Never publish secrets. The wiki history is public.

## When to update

Update the wiki with each version:

- [ ] The footer names the right version
- [ ] A new command is in the [[Language guide|Language-Guide]] and in [[Commands by language|Commands-by-Language]]
- [ ] Changed screens have a new image
- [ ] [[Compatibility|Compatibility]] lists behavior changes
