<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# unicode_ident

**The characters names are written with in programming languages**

<img src="https://img.shields.io/badge/license-MIT%20and%20Unicode--3.0-blue" alt="MIT and Unicode-3.0">

[العربية](../../README.md) · **English**

</div>

Tells which characters can begin a name in a programming language and which can follow, with the properties XID_Start and XID_Continue. The data is Unicode 18.0.

## Features

- The characters that begin a name (XID_Start)
- The characters that follow (XID_Continue)

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add unicode_ident
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `unicode_ident` | `معرفات_يونيكود` | The two functions |

## Notes

- An underscore does not begin a name in Unicode; a language that allows it adds it itself.

## License

The code is under [MIT](../../LICENSE); the tables and the test files from Unicode are under [Unicode-3.0](../../LICENSE-UNICODE).
