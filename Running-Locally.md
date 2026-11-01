# Running locally

How to download the code and run Safira on your machine, to study or change it. To just use the language, [open the site](https://gabrielogregorio.github.io/safira/).

## What you need

| Tool | Version | Note |
|---|---|---|
| Git | Any current | To clone |
| [nvm](https://github.com/nvm-sh/nvm) | Any current | To install Node |
| Node.js | 24 | Installed by nvm |
| pnpm | The one in `package.json` | Enabled by Corepack |
| Playwright Chromium | The one in the lockfile | Only for end to end tests |

## Step by step

```bash
# 1. Node 24
nvm install 24 && nvm use 24

# 2. Code
git clone https://github.com/gabrielogregorio/safira.git
cd safira
git checkout dev

# 3. Dependencies
corepack enable
pnpm install

# 4. Development server
pnpm run dev
```

Open the address Vite shows in the terminal.

> [!NOTE]
> Projects live in the `localStorage` of each address. What you created on the site does not appear on the local server. Use the `.zip` export to bring it over.

## Check that everything works

```bash
pnpm exec playwright install --with-deps chromium
pnpm run check:all
```

`check:all` runs formatting, lint, coverage, the command matrix, the build and the end to end tests. It is the same bar as CI.

> [!TIP]
> The full run is heavy. While working, run only `pnpm run unit` or a specific file, and leave `check:all` for the end.

## Commands

| Command | Does |
|---|---|
| `pnpm run dev` | Development server |
| `pnpm run build` | Type check and production build in `build/` |
| `pnpm run preview` | Serves the build on port 5556 |
| `pnpm run lint` | ESLint and TypeScript |
| `pnpm run format` | Prettier |
| `pnpm run unit` | Unit tests |
| `pnpm run unit:coverage` | Unit tests with the coverage floor |
| `pnpm run unit:matrix` | Command matrix in every language |
| `pnpm run e2e` | Playwright with axe, against the build |
| `pnpm run e2e:resources` | Measures memory and CPU, with `preview` running |
| `pnpm run e2e:lighthouse` | Lighthouse floors, with `preview` running |
| `pnpm run check:all` | Everything CI demands |

## Test on a phone

`pnpm run dev` already opens the server to the local network and shows a **Network** address in the terminal. Open that address on the phone, on the same network.

## Common problems

| Symptom | Cause | Solution |
|---|---|---|
| Wrong pnpm version | Corepack off | `corepack enable` |
| Syntax error while installing | Old Node | `nvm use 24` |
| Package refused during install | Version published less than 3 days ago | Wait, this is a protection |
| E2E tests old code | Old server on port 5556 | Stop the server. Playwright reuses whatever is there |
| E2E has no browser | Chromium not installed | `pnpm exec playwright install chromium` |

Next: [[How Safira works|How-Safira-Works]] and [[Contributing|Contributing]].
