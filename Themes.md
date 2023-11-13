# Create custom themes or use the provided builtins

## Using a theme

```ts
import { highlight } from "web-code-color";

const text = `function test() {
  console.log("hello world!");
}`

const highlighted = highlight(text, { theme: "atom-one-dark" });

console.log(highlighted) // generated & colored HTML
```

## Builtin Themes

- Atom One Dark: `atom-one-dark`,
- GitHub Dark: `github-dark`

## Custom Themes

<details>
<summary>Create your own custom themes</summary>

```ts
import type { ColorConfig } from "web-code-color";

// Using AtomOneDark colors
export const CustomTheme: ColorConfig = {
    comments: {
        value: "#5c6370",
    },
    strings: {
        value: "#98c379",
    },
    numbers: {
        value: "#d19a66",
    },
    keywords: {
        value: "#c678dd",
    },
    builtins: {
        value: "#e6c07b",
    },
    operators: {
        value: "#abb2bf",
    },
    identifiers: {
        value: "#d19a66",
    },
    punctuations: {
        value: "#abb2bf",
    },
    others: {
        value: "#abb2bf",
    },
    bgColor: "#282c34",
};
```

</details>

### Using a Custom Theme

```ts
const custom_theme = "..."

const highlighted = highlight(text, { theme: custom_theme });
```