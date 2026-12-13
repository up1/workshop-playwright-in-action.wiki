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
## 3. BAD test cases
```
import { test, expect } from '@playwright/test';
import { AUTH_FILES, USERS } from '../src/data/users';
test.use({ storageState: AUTH_FILES.admin });

test('BAD test case', async ({ page }) => {
  await page.goto('https://demo-web-playwright.vercel.app');
  await page.waitForTimeout(2000);
  await page.click('body > main > section:nth-child(7) > button');
  const items = await page.$$('#team-list li');
  expect(await items[0].innerText()).toBe('Somchai (QA)');
  await page.click('#start-order');
  await page.waitForTimeout(3000);
  expect(await page.innerText('[data-testid=order-status]')).toBe('Shipped');
});
```

List of problems
```
1. hard-code URL/port  -> ใช้ baseURL ใน config แล้ว goto('/lab.html')
2. waitForTimeout(2000) -> sleep ตายตัว: ช้าเมื่อระบบเร็ว และไม่พอเมื่อระบบช้า (Flaky)
3. selector 'body > main > section:nth-child(7) > button' ผูกกับโครงสร้าง DOM (Brittle)
4. page.$$ + items[0] ไม่มี auto-wait และลำดับรายการสุ่ม -> ต้องใช้ locator + filter
5. innerText() อ่านค่าครั้งเดียวทันที ไม่ retry -> ใช้ web-first assertion (toHaveText)
6. page.click(selector) แบบ string เป็น API เก่า ใช้ locator (getByRole/getByTestId) แทน
7. ทดสอบ 3 เรื่องในเทสต์เดียว -> แยกให้อิสระต่อกัน
```

## 4. Workshop with Robust locators/selectors
* [Web-first assertion](https://playwright.dev/docs/api/class-playwrightassertions)
```
test.fixme('1. กด "Save draft" แล้วเห็นข้อความ Draft saved', async ({ page }) => {
  await page.goto('/lab.html');
  // TODO: ใช้ getByRole + web-first assertion (expect(...).toBeVisible())
});

test.fixme('2. รายการทีมต้องมี "Somchai" (ลำดับสุ่มทุกครั้ง)', async ({ page }) => {
  await page.goto('/lab.html');
  // TODO: ห้ามใช้ nth() / $$  -> ใช้ getByRole('list', { name }) + filter({ hasText })
});

test.fixme('33. Start order แล้วสถานะต้องเป็น Shipped', async ({ page }) => {
  await page.goto('/lab.html');
  // TODO: ห้ามใช้ waitForTimeout -> ใช้ expect(locator).toHaveText('Shipped', { timeout: ... })
});
```

Solution
```
import { test, expect } from '@playwright/test';
const NO_AUTH = { cookies: [], origins: [] };
test.use({ storageState: NO_AUTH });

test('1. กด "Save draft" แล้วเห็นข้อความ Draft saved', async ({ page }) => {
  await page.goto('/lab.html');
  await page.getByRole('button', { name: 'Save draft' }).click();
  await expect(page.getByText('Draft saved')).toBeVisible();
});

test('2. รายการทีมต้องมี "Somchai" (ลำดับสุ่มทุกครั้ง)', async ({ page }) => {
  await page.goto('/lab.html');
  const team = page.getByRole('list', { name: 'Team' });
  await expect(team.getByRole('listitem').filter({ hasText: 'Somchai' })).toHaveText('Somchai (QA)');
});

test('3. Start order แล้วสถานะต้องเป็น Shipped', async ({ page }) => {
  await page.goto('/lab.html');
  await page.getByRole('button', { name: 'Start order' }).click();
  await expect(page.getByTestId('order-status')).toHaveText('Shipped', { timeout: 5_000 });
});
```

