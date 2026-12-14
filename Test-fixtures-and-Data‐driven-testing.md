# Test fixtures and Data-driven testing
* https://playwright.dev/docs/test-fixtures

## Comparison and when to use 

Feature | Test Fixtures | Data-Driven Loops
-- | -- | --
Primary Goal | Reusable setup, teardown, and dependencies | Testing multiple inputs against one workflow
Best Used For | Page objects, DB connections, auth states | Form validations, search queries, role matrices
Execution | Runs once per test that requests it | Generates a separate test case per data item

## Playwright Test Fixtures
* `Lazy execution` 
   * Fixtures only run if a test explicitly requests them as an argument.
* `Encapsulation`
   * Setup (before await use()) and teardown (after await use()) live in one place instead of separate beforeEach/afterEach hooks.

**Create file `src/fixtures/index.ts`**
```
import { test as base, expect, type Page } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { DashboardPage } from '../pages/DashboardPage';
import { NewRequestPage } from '../pages/NewRequestPage';
import { AdminPage } from '../pages/AdminPage';
import { AUTH_FILES } from '../setup/users';


interface Fixtures {
  loginPage: LoginPage;
  dashboardPage: DashboardPage;
  newRequestPage: NewRequestPage;
  /** AdminPage ที่ login เป็น admin อยู่ใน browser context แยกจาก `page` (Module 4) */
  adminPage: AdminPage;
  /** page ของ bob (user อีกคน) ใน context แยก */
  bobPage: Page;
}

export const test = base.extend<Fixtures>({
  loginPage: async ({ page }, use) => { await use(new LoginPage(page)); },
  dashboardPage: async ({ page }, use) => { await use(new DashboardPage(page)); },
  newRequestPage: async ({ page }, use) => { await use(new NewRequestPage(page)); },

  adminPage: async ({ browser }, use) => {
    const context = await browser.newContext({ storageState: AUTH_FILES.admin });
    await use(new AdminPage(await context.newPage()));
    await context.close();
  },

  bobPage: async ({ browser }, use) => {
    const context = await browser.newContext({ storageState: AUTH_FILES.bob });
    await use(await context.newPage());
    await context.close();
  },
});

export { expect };
```

**Create test case with steps**
* https://playwright.dev/docs/api/class-teststepinfo
```
import { test, expect } from '../src/fixtures';
function uniqueText(prefix: string): string {
    return `${prefix} ${Date.now().toString(36)}${Math.random().toString(36).slice(2, 6)}`;
}

test.describe('POM + fixtures: เทสต์อ่านเหมือนเรื่องเล่าของ user (understanding)', () => {

    test('สร้างคำขอลาแล้วเห็นสถานะ pending บน dashboard without steps', { tag: '@e2e' }, async ({ newRequestPage, dashboardPage, page }) => {
        const reason = uniqueText('POM');
        // กรอกและส่งฟอร์ม
        await newRequestPage.goto();
        await newRequestPage.submitForm({ type: 'annual', startDate: '2027-12-01', endDate: '2027-12-02', reason });
        // ตรวจผลบน dashboard
        await expect(page).toHaveURL(/submitted=1/);
        await expect(dashboardPage.toast).toHaveText('Leave request submitted');
        await expect(dashboardPage.statusBadge(reason)).toHaveText('pending');
    });

    test('สร้างคำขอลาแล้วเห็นสถานะ pending บน dashboard with steps', { tag: '@e2e' }, async ({ newRequestPage, dashboardPage, page }) => {
        const reason = uniqueText('POM');
        await test.step('กรอกและส่งฟอร์ม', async () => {
            await newRequestPage.goto();
            await newRequestPage.submitForm({ type: 'annual', startDate: '2027-12-01', endDate: '2027-12-02', reason });
        });
        await test.step('ตรวจผลบน dashboard', async () => {
            await expect(page).toHaveURL(/submitted=1/);
            await expect(dashboardPage.toast).toHaveText('Leave request submitted');
            await expect(dashboardPage.statusBadge(reason)).toHaveText('pending');
        });
    });

});
```


## Data-Driven Testing (Parameterized Tests)
Playwright Test doesn't require a special plugin for parameterization—you simply loop over an array or external JSON/CSV file to dynamically generate test() blocks.
* `Isolation`
  * Each iteration creates a distinct, independent test case that can run in parallel.
* `Unique titles` 
  * Always include a unique variable in the test title (e.g., ${data.scenario}).


