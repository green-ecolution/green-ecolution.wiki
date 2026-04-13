The frontend talks to the backend through a typed TypeScript client that is **generated** from the backend's OpenAPI specification. The client lives in its own pnpm workspace (`frontend/packages/backend-client/`) and is published internally as `@green-ecolution/backend-client`.

## Why generate?

- The backend ships the OpenAPI contract at `/api/v1/swagger/` via [Swaggo](https://github.com/swaggo/swag).
- Regenerating the client keeps request/response types in sync with the server without hand-written bindings.
- `swagger.json` is committed under `frontend/packages/backend-client/`, so a fresh `pnpm install && pnpm build` works offline and in CI without hitting the stage backend.

## Generator

`@openapitools/openapi-generator-cli` produces the TypeScript sources via `frontend/packages/backend-client/openapi-generator.sh`. The script has three modes matching the pnpm scripts:

| pnpm script              | Source                                                                                        | When                                  |
| ------------------------ | --------------------------------------------------------------------------------------------- | ------------------------------------- |
| `pnpm generate:local`    | Copies `backend/docs/swagger.json` from the monorepo, then generates via Docker               | Day-to-day local development          |
| `pnpm generate` / `generate:stage` | Fetches the spec from `https://app.stage.green-ecolution.de/api/v1`                   | Working against stage                 |
| `pnpm ci`                | Uses the committed `swagger.json` without Docker                                              | CI pipelines                          |

After generating, rebuild the package (run once; the root build covers this automatically):

```bash
pnpm --filter backend-client build
```

## Typical workflow

```bash
# After backend API changes
cd backend && make generate            # refreshes backend/docs/swagger.json
cd ../frontend && pnpm generate:local  # regenerates the TS client
pnpm build:backend-client              # rebuild the workspace
```

Commit the updated `swagger.json` and the regenerated sources together.

> [!TIP]
> The GitHub Actions pipeline keeps `swagger.json` up-to-date automatically when the backend exposes a new endpoint. Commit `d686602b chore(frontend): generate backend-client locally from committed swagger.json` introduced the committed artifact so that the client build no longer depends on a reachable stage backend.

## References

- [OpenAPI Generator documentation](https://openapi-generator.tech/docs/usage)
- [Swaggo (backend side)](https://github.com/swaggo/swag)
