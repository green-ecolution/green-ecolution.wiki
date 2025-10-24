The following environment variables are available:

| Name | Description |
| -------------------------- | -------------------------------------------------------------------------------------- |
| `VITE_BACKEND_BASEURL`     | Set Base URL from backend. <br/> **default:** `/api-local`                             |
| `VITE_FRONTEND_VERSION`    | Set Version from Frontend. <br/> **default:** `development`                            |
| `VITE_FRONTEND_COMMIT_SHA` | Set Git Commit SHA. <br/> **default:** `<current sha>`                                 |
| `VITE_FRONTEND_BRANCH`     | Set Git Branch. <br/> **default:** `<current git branch>`                              |
| `VITE_FRONTEND_BUILD_TIME` | Set time when frontend has been built. <br/> **default:** `<current time>`             |
| `NODE_ENV`                 | Set development environment. Possible values: `production`, `staging` or `development` |

Please note: Currently only `VITE_BACKEND_BASEURL` and `NODE_ENV` are used.