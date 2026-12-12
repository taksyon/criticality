<!-- https://raw.githubusercontent.com/taksyon/criticality/main
-->

# Criticality

A color theme with a nuclear reactor vibe.

## Criticality Color

![Criticality Color overview](https://raw.githubusercontent.com/taksyon/criticality/main/images/criticality-color-hero.png)

## Criticality Mono Red

![Criticality Mono Red overview](https://raw.githubusercontent.com/taksyon/criticality/main/images/criticality-hero-shot.png)

## Screenshots

![C++ in Criticality](https://raw.githubusercontent.com/taksyon/criticality/main/images/crit-color.png)

![C++ in Criticality](https://raw.githubusercontent.com/taksyon/criticality/main/images/crit-color-1.png)

## Installation

**From VS Code:** open the Extensions view (`Ctrl+Shift+X`), search for **Criticality**, and select **Install**.

**From the command line:**

```sh
code --install-extension taksyon.criticality-theme
```

## Palette

Both variants share the same base:

| Role                    | Hex       |
| ----------------------- | --------- |
| Background              | `#050505` |
| Foreground              | `#c9d1d9` |
| Accent red              | `#ff474c` |
| Strings (Mono Red)      | `#afd6ff` |
| Brushed steel (borders) | `#30363d` |
| Comments                | `#6e7681` |

**Criticality Color** adds:

| Name            | Hex       | Used for                                       |
| --------------- | --------- | ---------------------------------------------- |
| Control-rod red | `#cc3a3e` | Preprocessor directives, doc comment tags      |
| Cherenkov blue  | `#6c8cff` | Links, info, git renamed                       |
| Coolant teal    | `#4fd8c4` | Functions, methods, JSON/YAML keys             |
| Hazard amber    | `#ffb547` | Types, classes, warnings, git modified         |
| Ion violet      | `#b48cff` | Numbers, constants, enum members, type params  |
| Uranium glass   | `#a3e635` | Escapes, regex, format specifiers, git added   |
| Decay orange    | `#ff8f4a` | Macros, attributes, decorators, git conflicts  |
| Brass           | `#c9a36b` | Namespaces, Rust lifetimes                     |
| Yellowcake      | `#e6d49a` | Strings, Markdown code (replaces `#afd6ff`)    |

<!-- Update this table if you change any colors -->

## Feedback

Found a token that looks wrong? [Open an issue](https://github.com/taksyon/criticality/issues) with a screenshot and, if you can, the output of **Developer: Inspect Editor Tokens and Scopes** for that token.

## License

[MIT](LICENSE) © taksyon
