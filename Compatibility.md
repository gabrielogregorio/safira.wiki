# Compatibility

Old scripts keep running. This page explains how Safira handles versions and what changed since the Python version.

## The hidden version

Every script keeps the language version on the first line:

```python
#safira 1.1
show "Hello"
```

Output:

```text
Hello
```

The editor hides this line. You only hear about it if the version is not supported, when the IDE shows an alert.

| Version in the script | Status |
|---|---|
| `#safira 1.1` | Current |
| `#safira 1.0` | Supported |
| `#safira 0.9` | Supported. This is the version of the examples and lessons |
| `#safira 0.38` | Supported. This is the last Python version |
| No line | Treated as `0.38` |
| Anything else | Alert in the IDE |

## What changed since Python

| Before | Now |
|---|---|
| `3.0` for whole numbers | `3` |
| Commands without accents | Accents accepted, as in `função` and `senão` |
| An `else` could fail after a true `if` | Runs after a false `if` |
| `;` inside a text broke the program | Works, and `;` separates commands |
| `\n` cut the text | Breaks the line |
| Parentheses failed in conditions | They work |
| A function could not call itself | It can |
| `replace` did not change the text | It does |
| `x[2:2]` failed | Returns the second letter |

## What no longer exists

- Real disk files. All files are now [[virtual|Projects-and-Files]].
- Automatic updates and access logs.
- The Python and Tkinter application.

## Behavior kept on purpose

These points look strange, but they are part of the contract with old scripts:

- `print` and `display` do not end the line. Use `show`.
- Variables are always global, including function parameters.
- The sentence is `in capitalized`, and in Portuguese `captalizado`.
- `is less than or equal a` ends in `a`.
- `true` appears as `True`, and `type of` answers `float`, `string`, `booleano` and `lista`, whatever the language.

## How this is guaranteed

The file [`legacyGolden.json`](https://github.com/gabrielogregorio/safira/blob/main/src/language/legacyGolden.json) holds outputs recorded from the original Python interpreter. Every old script runs again in each test run. The only accepted difference is the whole number: `3` instead of `3.0`.

This file is never regenerated. If the test fails, the new code is what's wrong.
