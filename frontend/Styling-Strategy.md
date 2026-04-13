## Style guidelines

The design was created in [Figma](https://www.figma.com) and this page captures the rules every new component should honor.

### Fonts

Two typefaces:

1. [Lato](https://fonts.google.com/specimen/Lato) — headlines
2. [Nunito Sans](https://fonts.google.com/specimen/Nunito+Sans) — body copy

### Colors

Four core colors — derivatives (lighter/darker tints) are welcome, additional palettes should stay in the same tonal family. Default background is the light grey tone, default body text is near-black.

- light green: `#ACB63B`
- dark green:  `#4C7741`
- light grey:  `#FCFCFC`
- dark grey:   `#171717`

![colors](https://github.com/user-attachments/assets/7baad253-8187-459e-9623-cb442b8d5dd3)

For accessibility, not every combination is legal. Use the contrast grid below ([ EightShapes Contrast Grid](https://contrast-grid.eightshapes.com)) when picking foreground/background pairs:

![contrast](https://github.com/user-attachments/assets/f938c860-e1ce-4524-b977-8706edae7c37)

## Tailwind CSS v4

Styling is driven by [TailwindCSS v4](https://tailwindcss.com/) via the `@tailwindcss/vite` plugin. Tailwind v4 adopts a **CSS-first configuration** — colors and fonts are declared inside CSS (usually `frontend/app/src/css/index.css`) using the `@theme` directive instead of a `tailwind.config.ts`:

```css
@import "tailwindcss";

@theme {
  --color-primary: #4C7741;
  --color-primary-light: #ACB63B;
  --font-display: "Lato", "sans-serif";
  --font-body: "Nunito Sans", "sans-serif";
}
```

Design tokens defined this way are consumed via utility classes (`bg-primary`, `text-primary-light`, `font-display`, …) across both the app and the `@green-ecolution/ui` package, keeping the look consistent. See [[UI-Package]] for how the shared library re-exports the theme.
