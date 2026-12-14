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

Install csv-parse lib
```
$npm i -S csv-parse
```

Create test case with data from CSV file
```
import { test, expect } from '../src/fixtures';
import { readFileSync } from 'fs';
import { resolve } from 'path';
import { parse } from 'csv-parse/sync';

function uniqueText(prefix: string): string {
    return `${prefix} ${Date.now().toString(36)}${Math.random().toString(36).slice(2, 6)}`;
}

// ข้อมูลฟอร์มการลาที่ใช้ในเทสต์
interface LeaveFormData { type: string; startDate: string; endDate: string; reason: string }
interface ValidScenario extends LeaveFormData { title: string }
const validScenarios = () => readCsv<ValidScenario & Record<string, string>>('./data/valid-requests.csv');

function readCsv<T extends Record<string, string>>(file: string): T[] {
  return parse(readFileSync(resolve(file), 'utf-8'), { columns: true, skip_empty_lines: true, trim: true, bom: true }) as T[];
}

test.beforeAll(async () => {
  // Call rest api ti reset data :: /api/reset
  await fetch('https://demo-web-playwright.vercel.app/api/reset', { method: 'POST' });
});

// เทสต์สำหรับกรณีสำเร็จ โดยใช้ข้อมูลจาก CSV
test.describe('Success case with create a leave request :: Data-driven จาก CSV', () => {
  for (const s of validScenarios()) {
    test(`สร้างสำเร็จ: ${s.title}`, async ({ newRequestPage, dashboardPage }) => {
      const reason = uniqueText(s.reason); // ทำให้ข้อมูลไม่ซ้ำ -> รัน parallel ได้
      await newRequestPage.goto();
      await newRequestPage.submitForm({ ...s, reason });
      await expect(dashboardPage.statusBadge(reason)).toHaveText('pending');
    });
  }
});
```

File data = `./data/valid-requests.csv`
```title,type,startDate,endDate,reason
annual leave one week,annual,2027-04-05,2027-04-09,Songkran holiday with family
sick leave one day,sick,2027-04-12,2027-04-12,Fever and headache
personal leave thai text,personal,2027-04-20,2027-04-20,ไปทำธุระที่ที่ว่าการอำเภอ
```




