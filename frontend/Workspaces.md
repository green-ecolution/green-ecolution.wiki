The frontend is a **pnpm** monorepo driven by `frontend/pnpm-workspace.yaml`. React is shared via pnpm catalogs so every workspace uses the exact same version.

## Workspace layout

```
frontend/
├── pnpm-workspace.yaml
├── package.json              # root scripts (pnpm --filter ...)
├── app/                      # @green-ecolution/frontend (the Vite app)
└── packages/
    ├── backend-client/       # @green-ecolution/backend-client
    ├── plugin-interface/     # @green-ecolution/plugin-interface
    └── ui/                   # @green-ecolution/ui
```

| Package                              | Path                           | Description                                                                                                                |
| ------------------------------------ | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| `@green-ecolution/frontend`          | `frontend/app`                 | The Vite + React application.                                                                                              |
| `@green-ecolution/backend-client`    | `frontend/packages/backend-client` | TypeScript client generated from the backend's `swagger.json` via `@openapitools/openapi-generator-cli`. See [[Backend-Client]]. |
| `@green-ecolution/plugin-interface`  | `frontend/packages/plugin-interface` | Published as [`@green-ecolution/plugin-interface`](https://www.npmjs.com/package/@green-ecolution/plugin-interface). Exposes the React Context plugins consume. |
| `@green-ecolution/ui`                | `frontend/packages/ui`         | Shared component library (Radix UI + Tailwind v4). Documented with Storybook. See [[UI-Package]].                          |

## Catalogs

`pnpm-workspace.yaml` defines a `react19` catalog so React and React DOM versions stay in lockstep across workspaces:

```yaml
catalogs:
  react19:
    react: ^19.2.4
    react-dom: ^19.2.4
```

Consumers reference it with `"react": "catalog:react19"` in their `package.json`.

## Root scripts

Everyday commands are defined at `frontend/package.json` and delegate via `pnpm --filter`:

| Script                    | What it does                                                    |
| ------------------------- | --------------------------------------------------------------- |
| `pnpm dev`                | Run the Vite dev server (`app` workspace)                       |
| `pnpm build`              | Build all packages, then the app                                |
| `pnpm generate`           | Regenerate backend client from the stage API                    |
| `pnpm generate:local`     | Regenerate backend client from the local `backend/docs/swagger.json` |
| `pnpm build:ui`           | Build the UI package                                            |
| `pnpm storybook`          | Run Storybook for the UI package                                |
| `pnpm test`               | Run Vitest in the `app` workspace                               |
| `pnpm lint`               | Prettier check + ESLint in the `app` workspace                  |

A `preinstall` script enforces pnpm via `only-allow`; `yarn`/`npm install` will fail.

## References

- [pnpm workspaces documentation](https://pnpm.io/workspaces)
- [pnpm catalogs documentation](https://pnpm.io/catalogs)
