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
* `LoginPage` with no-context

File `./src/pages/AdminPage.ts`
```
import { type Page, type Locator, expect } from '@playwright/test';

export class AdminPage {
  readonly heading: Locator;
  readonly toast: Locator;

  constructor(readonly page: Page) {
    this.heading = page.getByRole('heading', { name: 'Pending approvals' });
    this.toast = page.getByRole('status').filter({ hasText: /Request (approved|rejected)/ });
  }

  async goto() { await this.page.goto('/admin.html'); await expect(this.heading).toBeVisible(); }

  rowFor(reason: string | RegExp): Locator {
    return this.page.getByRole('row').filter({ hasText: reason });
  }

  async approve(reason: string | RegExp) {
    await this.rowFor(reason).getByRole('button', { name: 'Approve' }).click();
  }

  async reject(reason: string | RegExp) {
    await this.rowFor(reason).getByRole('button', { name: 'Reject' }).click();
  }
}

```

File `./src/pages/DashboardPage.ts`
```
import { type Page, type Locator, expect } from '@playwright/test';

export type Status = 'all' | 'pending' | 'approved' | 'rejected';

export class DashboardPage {
  readonly heading: Locator;
  readonly statusFilter: Locator;
  readonly loading: Locator;
  readonly emptyState: Locator;
  readonly errorAlert: Locator;
  readonly retryButton: Locator;
  readonly toast: Locator;
  readonly envBadge: Locator;
  readonly userName: Locator;
  readonly signOutButton: Locator;

  constructor(readonly page: Page) {
    this.heading = page.getByRole('heading', { name: 'My leave requests' });
    this.statusFilter = page.getByLabel('Status');
    this.loading = page.getByRole('status').filter({ hasText: 'Loading requests' });
    this.emptyState = page.getByTestId('empty-state');
    this.errorAlert = page.getByRole('alert').filter({ hasText: 'Could not load requests' });
    this.retryButton = page.getByRole('button', { name: 'Retry' });
    this.toast = page.getByRole('status').filter({ hasText: /submitted|approved|rejected/i });
    this.envBadge = page.getByTestId('env-badge');
    this.userName = page.getByTestId('user-name');
    this.signOutButton = page.getByRole('button', { name: 'Sign out' });
  }

  async goto() { await this.page.goto('/'); await expect(this.heading).toBeVisible(); }

  /** แถวของ request ที่มีข้อความตรงกับ reason (หา row ด้วยข้อความ ไม่ใช้ลำดับ) */
  rowByReason(reason: string | RegExp): Locator {
    return this.page.getByRole('row').filter({ hasText: reason });
  }

  statusBadge(reason: string | RegExp): Locator {
    return this.rowByReason(reason).locator('.badge');
  }

  stat(name: 'pending' | 'approved' | 'rejected'): Locator {
    return this.page.getByTestId(`stat-${name}`);
  }

  async filterBy(status: Status) { await this.statusFilter.selectOption(status); }

  async signOut() { await this.signOutButton.click(); }
}

```


File `./src/pages/NewRequestPage.ts`
```
import { type Page, type Locator } from '@playwright/test';

interface LeaveFormData { type: string; startDate: string; endDate: string; reason: string }


export class NewRequestPage {
  readonly type: Locator;
  readonly startDate: Locator;
  readonly endDate: Locator;
  readonly reason: Locator;
  readonly submit: Locator;

  constructor(private readonly page: Page) {
    this.type = page.getByLabel('Leave type');
    this.startDate = page.getByLabel('Start date');
    this.endDate = page.getByLabel('End date');
    this.reason = page.getByLabel('Reason');
    this.submit = page.getByRole('button', { name: /Submit request|Submitting/ });
  }

  async goto() { await this.page.goto('/new-request.html'); }

  async fill(data: LeaveFormData) {
    if (data.type) await this.type.selectOption(data.type);
    if (data.startDate) await this.startDate.fill(data.startDate);
    if (data.endDate) await this.endDate.fill(data.endDate);
    await this.reason.fill(data.reason);
  }

  async submitForm(data: LeaveFormData) {
    await this.fill(data);
    await this.submit.click();
  }

  /** ข้อความ error ใต้ field (field = type | startDate | endDate | reason) */
  fieldError(field: string): Locator {
    return this.page.locator(`[data-field="${field}"]`);
  }
}

```

File `./src/pages/LoginPage.ts`
```
import { type Page, type Locator } from '@playwright/test';

export class LoginPage {
  readonly username: Locator;
  readonly password: Locator;
  readonly submit: Locator;
  readonly error: Locator;

  constructor(private readonly page: Page) {
    this.username = page.getByLabel('Username');
    this.password = page.getByLabel('Password');
    this.submit = page.getByRole('button', { name: 'Sign in' });
    this.error = page.getByTestId('login-error');
  }

  async goto() { await this.page.goto('/login.html'); }

  async login(username: string, password: string) {
    await this.username.fill(username);
    await this.password.fill(password);
    await this.submit.click();
  }
}

```

## Test case :: Login success

```
import { test as testcase, expect } from '@playwright/test';
import { NewRequestPage } from '../src/pages/NewRequestPage';
import { LoginPage } from '../src/pages/LoginPage';

function uniqueText(prefix: string): string {
  return `${prefix} ${Date.now().toString(36)}${Math.random().toString(36).slice(2, 6)}`;
}

testcase('Login success without POM', async ({ page }) => {
  await page.goto('/login.html');
  await page.getByLabel('Username').fill('alice');
  await page.getByLabel('Password').fill('password123');
  await page.getByRole('button', { name: 'Sign in' }).click();
  await expect(page).toHaveURL('/');
});

testcase('Login success with POM', async ({ page }) => {
  const login = new LoginPage(page);
  await login.goto();
  await login.login('alice', 'password123');
  await expect(page).toHaveURL('/');
});
```

## Test case :: user สร้างคำร้องขอ
```
import { test as testcase, expect } from '@playwright/test';
import { NewRequestPage } from '../src/pages/NewRequestPage';

function uniqueText(prefix: string): string {
  return `${prefix} ${Date.now().toString(36)}${Math.random().toString(36).slice(2, 6)}`;
}


testcase('สร้างคำขอลา (ไม่ใช้ POM)', async ({ page }) => {
    const reason = uniqueText('Without POM');
    await page.goto('/new-request.html');
    await page.getByLabel('Leave type').selectOption('annual');
    await page.getByLabel('Start date').fill('2027-06-01');
    await page.getByLabel('End date').fill('2027-06-02');
    await page.getByLabel('Reason').fill(reason);
    await page.getByRole('button', { name: 'Submit request' }).click();
    await expect(page.getByRole('row').filter({ hasText: reason })).toBeVisible();
});

testcase('สร้างคำขอลา (ใช้ POM)', async ({ page }) => {
  const reason = uniqueText('With POM');
  const newRequest = new NewRequestPage(page);
  await newRequest.goto();
  await newRequest.fill({
    type: 'annual',
    startDate: '2027-06-01',
    endDate: '2027-06-02',
    reason,
  });
  await newRequest.submitForm({
    type: 'annual',
    startDate: '2027-06-01',
    endDate: '2027-06-02',
    reason,
  });
  await expect(page.getByRole('row').filter({ hasText: reason })).toBeVisible();
});
```


## Test case :: user ส่งคำขอ -> admin อนุมัติ -> user เห็นผล
```
import { test, expect } from '@playwright/test';
import { AUTH_FILES } from '../src/setup/users';

import { AdminPage } from '../src/pages/AdminPage';
import { DashboardPage } from '../src/pages/DashboardPage';
import { NewRequestPage } from '../src/pages/NewRequestPage';

function uniqueText(prefix: string): string {
  return `${prefix} ${Date.now().toString(36)}${Math.random().toString(36).slice(2, 6)}`;
}

test.afterEach(async ({ browser }) => {
  const contexts = browser.contexts();
  for (const context of contexts) {
    await context.close();
  }
});

test.describe('Multi-context: user ส่งคำขอ -> admin อนุมัติ -> user เห็นผล', () => {
  test('แบบ manual: สร้าง context เอง 2 ใบ', async ({ browser }) => {
    const reason = uniqueText('Manual multi-context');

    const userContext = await browser.newContext({ storageState: AUTH_FILES.alice });
    const adminContext = await browser.newContext({ storageState: AUTH_FILES.admin });
    const userPage = await userContext.newPage();
    const adminPage = await adminContext.newPage();

    // 1) user ส่งคำขอ
    const newRequest = new NewRequestPage(userPage);
    await newRequest.goto();
    await newRequest.submitForm({ type: 'annual', startDate: '2027-07-01', endDate: '2027-07-03', reason });

    // 2) admin อนุมัติ (คนละ context = คนละ session)
    const admin = new AdminPage(adminPage);
    await admin.goto();
    await admin.approve(reason);
    await expect(admin.toast).toHaveText('Request approved');
    await expect(admin.rowFor(reason)).toHaveCount(0);

    // 3) user reload แล้วเห็น approved
    const dashboard = new DashboardPage(userPage);
    await dashboard.goto();
    await expect(dashboard.statusBadge(reason)).toHaveText('approved');

    await userContext.close();
    await adminContext.close();
  });
});
```

## Run test in UI mode
```
$npx playwright test --ui --project chromium
```