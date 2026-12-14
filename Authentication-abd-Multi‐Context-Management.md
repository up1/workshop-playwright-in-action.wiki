# Authentication and Multi-Context Management
* [Playwright's authentication](https://playwright.dev/docs/auth)
* Isolated environments

## Authentication in web browser
* Local/session storage
* Cookie

## Authentication setup
* Create folder `src/setup`
* Create file `auth.setup.ts`
```
import { test as setup, expect } from '@playwright/test';
import { USERS, AUTH_FILES } from './users';

// ทุก project จะรันไฟล์นี้ก่อน (dependencies: ['setup']) -> login ครั้งเดียว ใช้ซ้ำทุกเทสต์

setup('reset demo data', async ({ request }) => {
  await resetData(request);
});

// วิธีที่ 1: login ผ่าน UI (ใกล้เคียงผู้ใช้จริง และยืนยันว่าหน้า login ใช้งานได้)
setup('authenticate as alice via UI', async ({ page }) => {
  await page.goto('/login.html');
  await page.getByLabel('Username').fill(USERS.alice.username);
  await page.getByLabel('Password').fill(USERS.alice.password);
  await page.getByRole('button', { name: 'Sign in' }).click();
  await expect(page.getByTestId('user-name')).toHaveText(USERS.alice.name);
  await page.context().storageState({ path: AUTH_FILES.alice });
});

// วิธีที่ 2: login ผ่าน API (เร็วกว่า ไม่ต้องเปิดหน้าเว็บ)
for (const key of ['bob', 'admin'] as const) {
  setup(`authenticate as ${key} via API`, async ({ request }) => {
    const res = await request.post('/api/login', { data: { username: USERS[key].username, password: USERS[key].password } });
    expect(res.ok()).toBeTruthy();
    await request.storageState({ path: AUTH_FILES[key] });
  });
}

// Utility function to reset demo data via API
import type { APIRequestContext } from '@playwright/test';
async function resetData(request: APIRequestContext) {
  const res = await request.post('/api/reset');
  if (!res.ok()) throw new Error(`reset failed: ${res.status()}`);
}

```

* Create file `users.ts`
```
// Shared constants (not a test file) - safe to import from both setup and spec files
export interface TestUser { username: string; password: string; name: string; role: 'user' | 'admin' }

export const USERS = {
  alice: { username: 'alice', password: 'password123', name: 'Alice Wonder', role: 'user' },
  bob: { username: 'bob', password: 'password123', name: 'Bob Builder', role: 'user' },
  admin: { username: 'admin', password: 'admin123', name: 'Admin Boss', role: 'admin' },
} as const satisfies Record<string, TestUser>;

// ไฟล์ storageState ที่สร้างโดย src/setup/auth.setup.ts
export const AUTH_FILES = {
  alice: 'playwright/.auth/user.json',
  bob: 'playwright/.auth/bob.json',
  admin: 'playwright/.auth/admin.json',
} as const;

// storageState ว่าง = ยังไม่ได้ login (ใช้ในเทสต์ที่ทดสอบหน้า login เอง)
export const NO_AUTH = { cookies: [], origins: [] };

```

## Config `playwright.config.ts`

```
projects: [

    { name: 'setup', testDir: './src/setup', testMatch: /auth\.setup\.ts/ },

    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'], storageState: `${AUTH_DIR}/user.json` },
    },
```

## Run setup
```
$npx playwright test --project setup
```
Created output in folder `./playwright/.auth/`
* *.json

## Run test with autologin
```
import { test, expect } from '@playwright/test';
import { AUTH_FILES, USERS } from '../src/setup/users';

test.describe('Login features', { tag: ['@login', '@e2e'] }, () => {

  // Reuse the admin session created by auth.setup.ts
  test.use({ storageState: AUTH_FILES.admin });

  test.beforeEach(async ({ page }) => {
    await page.goto('/');
  });

  test('E2E', async ({ page }) => {
    // Already logged in as admin: no redirect to login.html
    await expect(page).not.toHaveURL(/login\.html/);
    await expect(page.getByTestId('user-name')).toHaveText(USERS.admin.name);
  });
});
```

Run
```
$npx playwright test  --grep @autologin
```

## Run test with login page
```
import { test, expect } from '@playwright/test';
import { NO_AUTH } from '../src/setup/users';

# No login
test.use({ storageState: NO_AUTH });

test.describe('Login features', { tag: ['@login', '@e2e'] }, () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('https://demo-web-playwright.vercel.app/');
  });

  test('E2E', async ({ page }) => {
    // Check rediect to login.html and page is ready for login
    await expect(page).toHaveURL('https://demo-web-playwright.vercel.app/login.html');
    await expect(page.getByRole('textbox', { name: 'Username' })).toBeVisible();

    // Fill in login credentials and submit the form
    await page.getByRole('textbox', { name: 'Username' }).click();
    await page.getByRole('textbox', { name: 'Username' }).fill('admin');
    await page.getByRole('textbox', { name: 'Password' }).click();
    await page.getByRole('textbox', { name: 'Password' }).fill('admin123');
    await page.getByRole('button', { name: 'Sign in' }).click();

    // Check url admin.html
    await expect(page).toHaveURL('https://demo-web-playwright.vercel.app/admin.html');
    // Check text in page element <h1>Pending approvals</h1> = Pending approvals
    const heading = await page.locator('h1');
    await expect(heading).toHaveText('Pending approvals');
   
  });

});
```

Run
```
npx playwright test  --grep @login
```

## Run in UI mode
```
$npx playwright test --ui --project chromium
```
