# Accessibility

Safira targets **WCAG 2.1 AA**. This page explains how to use the accessibility modes and the keyboard, and what is still missing.

## Vision modes

Open them in **Interface > Accessibility**, or with the gear beside the Safira name on the home screen.

![Settings dialog with the accessibility modes and a short explanation of each](images/settings.png)

| Mode | For | What changes |
|---|---|---|
| Protanopia | Weak or no red | Own code colors. Run in blue, stop in orange |
| Deuteranopia | Weak or no green | The same treatment as protanopia |
| Tritanopia | Weak or no blue | Own code colors, warnings in teal |
| Achromatopsia | No color | Grays, with bold, italics and underlines |
| Low vision | Cataract, glaucoma, macular degeneration | Solid background, 7:1 contrast, no scenery |
| Light sensitivity | Migraine, photophobia | Dark surfaces and warm tones in any theme |
| Epilepsy and dizziness | Seizures triggered by motion, vestibular conditions | Turns off animations |

The theme still applies: each mode has versions for light and dark surfaces. In color modes, code also changes in weight, slant and underline, so color is never the only signal.

![The IDE in achromatopsia mode, in shades of gray](images/vision-achromatopsia.png)

## Keyboard

The whole IDE works without a mouse, with the exceptions listed below.

| Where | Keys |
|---|---|
| Any screen | <kbd>Tab</kbd> walks through the controls, and the skip link comes first |
| Top menu | Arrows navigate, <kbd>Esc</kbd> returns to the item |
| Dialogs | Take the focus and close with <kbd>Esc</kbd> |
| Panel dividers | Arrows resize |
| Sidebar | <kbd>Alt</kbd> + <kbd>↑</kbd> or <kbd>↓</kbd> change the order, <kbd>Alt</kbd> + <kbd>M</kbd> moves to a folder |
| Breakpoint | <kbd>F10</kbd> on the cursor line |

All shortcuts are in [[IDE tour|IDE-Tour]].

> [!IMPORTANT]
> In the editor, <kbd>Tab</kbd> indents the line. To leave it, use <kbd>Shift</kbd> + <kbd>Tab</kbd> or the skip link.

## Screen readers

- Page regions have landmarks and focus is always visible.
- Program output is announced as it appears.
- Theme and language buttons say the current option in their name.
- Moving an item in the sidebar is announced, and the focus follows the item.
- Letters rewritten during a language change are not announced.

## Motion

With the system's reduced motion preference, or the Epilepsy and dizziness mode, Safira cuts its animations. The aquarium becomes a still picture that says why.

## Phones

Touch targets are at least 44 pixels, and a long press opens the context menu. The layout is tested from 320 to 1440 pixels wide, with no horizontal scrolling.

## How this is tested

- **axe** runs in the end to end tests on the home screen, the editor and Lesson mode, in the three themes and in each vision mode.
- Each palette is measured: contrast against the editor background and distance between code groups, with simulated color blindness.
- **Lighthouse** has a floor of 95 for accessibility, run by hand.
- The accessibility lint runs on every change.

## Known limits

- [ ] Colors chosen by a program, with `in color`, do not change in vision modes.
- [ ] The aquarium and the flags in the language button do not change either.
- [ ] In the aquarium, only **Feed the fish** works by keyboard. It is optional and holds no content.
- [ ] A file moved into a closed folder stays hidden, so the focus cannot follow it.
- [ ] The palettes went through simulation, not yet through people with each condition.
- [ ] NVDA and Orca have not been tested by hand yet.

Found a barrier? [Open an issue](https://github.com/gabrielogregorio/safira/issues/new/choose). An accessibility barrier counts as a bug.
