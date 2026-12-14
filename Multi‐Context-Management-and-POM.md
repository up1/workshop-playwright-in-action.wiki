# Multi‐Context Management
* Browser context = Isolated browser's Browser context (cookie/storage/cache)
  * https://playwright.dev/docs/browser-contexts

## Demo :: Workflow
* user ส่งคำขอ -> admin อนุมัติ -> user เห็นผล

## Contexts ?
* userContext=alice
* adminContext=admin

```
const userContext = await browser.newContext({ storageState: AUTH_FILES.alice });
const adminContext = await browser.newContext({ storageState: AUTH_FILES.admin });
const userPage = await userContext.newPage();
const adminPage = await adminContext.newPage();
```

## Design with [POM (Page Object Model)](https://playwright.dev/docs/pom)
* `NewRequestPage` with userContext
* `DashboardPage` with userContext
* `AdminPage` with adminContext
