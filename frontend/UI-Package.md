`@green-ecolution/ui` is the shared component library that powers the frontend. It lives in its own pnpm workspace at `frontend/packages/ui/` and is consumed by the app via `"@green-ecolution/ui": "workspace:*"`.

## What it provides

- **Primitives built on [Radix UI](https://www.radix-ui.com/primitives)** — accessible, unstyled base components wrapped with Tailwind CSS:
  alert-dialog, avatar, checkbox, dialog, dropdown-menu, label, popover, select, separator, slider, slot, tabs.
- **Higher-level components** — buttons, form fields, data tables, charts (via [Recharts](https://recharts.org/)), toasts (via [Sonner](https://sonner.emilkowal.ski/)), calendars (via [`react-day-picker`](https://daypicker.dev/)).
- **Design tokens** — Tailwind v4 `@theme` tokens are bundled in `dist/index.css` and exported under the `./styles` entry point.
- **Icons** — [`lucide-react`](https://lucide.dev/).

## Entry points

```json
{
  "exports": {
    ".":        { "import": "./dist/index.js", "types": "./dist/index.d.ts" },
    "./styles": "./dist/index.css"
  }
}
```

Consumers import components from the package root and load the stylesheet once:

```ts
import "@green-ecolution/ui/styles";
import { Button, Dialog, Tabs } from "@green-ecolution/ui";
```

## Build

Built with **Vite + `vite-plugin-dts`** so the package ships both ES modules and TypeScript declarations:

```bash
pnpm --filter @green-ecolution/ui build
```

## Storybook

Every exported component should have a story under `frontend/packages/ui/stories/`. Storybook is the preview environment used to design components in isolation and the source of truth for contributors.

```bash
pnpm storybook          # dev server on http://localhost:6006
pnpm build-storybook    # static build (deployable preview)
```

Addons in use: `@storybook/addon-a11y` (axe accessibility checks) and `@storybook/addon-docs`.

## Adding a new component

1. Create the component under `frontend/packages/ui/src/` and export it from `src/index.ts`.
2. Style with Tailwind v4 utilities; compose variants with [`class-variance-authority`](https://cva.style/).
3. Add a Storybook story and exercise the a11y addon.
4. Run `pnpm lint:ui` and `pnpm build:ui`.
5. Consume it from `frontend/app/` through `@green-ecolution/ui` — no version bump needed because the workspace link resolves locally.

## Versioning and publishing

The package is currently versioned at `0.1.0` and used in-tree via the workspace protocol. Releases are driven by the monorepo-wide release-please flow (see [How to release](../How-to-release)). External publishing to npm is not part of the current release process.
