# Your data

In short: **everything stays in this browser, on this device**. There is no account, no server and no data collection.

## What is stored

| Data | Where |
|---|---|
| Projects, files, breakpoints and the sidebar order | Browser `localStorage` |
| Aquarium fish | Browser `localStorage` |
| Language, theme, modes, panel sizes and lesson progress | Browser `localStorage` |

None of this is sent anywhere.

## What this means in practice

| Situation | What happens |
|---|---|
| Closing the tab or restarting the PC | Everything stays there |
| Power cut or crash | The project comes back, possibly missing the last seconds |
| Opening in another browser or device | The projects are not there |
| Private window | The data disappears when it closes |
| Clearing the site's browsing data | **Your projects are deleted** |
| Reinstalling the system | The projects stay behind |

> [!CAUTION]
> There is no copy anywhere else. If a project matters, export a `.zip`.

## Back up

1. On the home screen, click **Export** on the project.
2. Keep the `.zip`.
3. To restore, use **Import project (.zip)** or drop the file on the home screen.

Details and limits in [[Projects and files|Projects-and-Files]].

## Move to another computer

Export on one and import on the other. There is no automatic sync.

## Delete everything

The gear on the home screen has **Delete everything**, which removes all Safira data from this browser after a confirmation. It cannot be undone. See the effect in [[Fish and secrets|Fish-and-Secrets]].

## Security

- Programs run isolated from the page, in a Web Worker.
- The language has no access to the disk, the network or browser storage.
- Safira never runs JavaScript from your code.
- An imported `.zip` has a size limit, and paths that leave the project are refused.

> [!NOTE]
> Found a security flaw? **Do not open a public issue.** Use the [private form](https://github.com/gabrielogregorio/safira/security/advisories/new). More details in [`docs/security.md`](https://github.com/gabrielogregorio/safira/blob/main/docs/security.md).

## Test versions

Each pull request preview keeps its data under its own keys, so testing one does not touch your site projects. This prevents accidents, but it is not isolation: that is why previews are only published from branches of the repository itself.
