# Workshop :: Flaky vs Brittle test
* Flaky vs Brittle test
* Locator strategies


## Start workshop
* https://demo-web-playwright.vercel.app/lab.html
  * G. Random class / random order

## 1. Anti-patterns to use selector/locator
* Random id
* XPATH absolute
* Random data listing

```
import { test, expect } from '@playwright/test';
const NO_AUTH = { cookies: [], origins: [] };

test.describe('Brittle locators (anti-pattern)', () => {
  test.use({ storageState: NO_AUTH });

  test('brittle: hard-coded CSS id', async ({ page }) => {
    await page.goto('https://demo-web-playwright.vercel.app/lab.html');
    await page.locator('#btn-abc12').click({ timeout: 1_500 });
  });

  test('brittle: hard-coded CSS id with fail', async ({ page }) => {
    test.fail();
    await page.goto('https://demo-web-playwright.vercel.app/lab.html');
    await page.locator('#btn-abc12').click({ timeout: 1_500 });
  });

  test.skip('brittle: hard-coded CSS id with random id', async ({ page }) => {
    await page.goto('https://demo-web-playwright.vercel.app/lab.html');
    await page.locator('#btn-abc12').click({ timeout: 1_500 });
  });

  test('brittle: ผูกกับโครงสร้าง DOM (xpath แบบ absolute)', async ({ page }) => {
    await page.goto('https://demo-web-playwright.vercel.app/lab.html');
    await page.locator('xpath=/html/body/main/section[7]/button').click();
    await expect(page.getByTestId('draft-result')).toBeVisible();
  });
});
```

### Problem :: Duplication URL
```
await page.goto('https://demo-web-playwright.vercel.app/lab.html');
```

Use `baseURL` in file `playwright.config.ts`
```
export default defineConfig({
  
  use: {
    /* Base URL to use in actions like `await page.goto('')`. */
    baseURL: 'https://demo-web-playwright.vercel.app',

    /* Collect trace when retrying the failed test. See https://playwright.dev/docs/trace-viewer */
    trace: 'on-first-retry',
  },
```

## 2. Robust locators
```
test.describe('Robust locators', () => {
  test.use({ storageState: NO_AUTH });
  test.beforeEach(async ({ page }) => { await page.goto('/lab.html'); });

  test('getByRole + accessible name (แนะนำเป็นอันดับแรก)', { tag: '@smoke' }, async ({ page }) => {
    await page.getByRole('button', { name: 'Save draft' }).click();
    await expect(page.getByText('Draft saved')).toBeVisible();
  });

  test('getByTestId สำหรับ element ที่ไม่มี role/ข้อความที่เสถียร', async ({ page }) => {
    await page.getByTestId('save-draft').click();
    await expect(page.getByTestId('draft-result')).toHaveText('Draft saved');
  });

  test('getByLabel สำหรับ form field', async ({ page }) => {
    await page.getByLabel('City').fill('Chi');
    await expect(page.getByRole('option', { name: 'Chiang Mai' })).toBeVisible();
  });
});
```

