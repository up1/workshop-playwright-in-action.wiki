# Auto-waiting machamics
* actionability checks
* web-first assertions
  * Retry จนผ่านหรือหมด expect.timeout
  * ต่างจาก isVisible(), textContent(), innerText(), count() ที่ อ่านครั้งเดียวทันที

## Example of Auto-waiting
```
import { test, expect } from '@playwright/test';
const NO_AUTH = { cookies: [], origins: [] };
test.use({ storageState: NO_AUTH });
test.beforeEach(async ({ page }) => { await page.goto('/lab.html'); });

test.describe('Actionability checks', () => {
  test('Enabled: click() รอจนปุ่มหายจาก disabled (1.5 วินาที) โดยไม่ต้อง sleep', async ({ page }) => {
    await page.getByRole('button', { name: 'Submit order' }).click();
    await expect(page.getByTestId('delayed-result')).toBeVisible();
  });

  test('Stable: click() รอจนปุ่มหยุดเคลื่อนที่', async ({ page }) => {
    await page.getByRole('button', { name: 'Catch me' }).click();
    await expect(page.getByTestId('moving-result')).toBeVisible();
  });

  test('Receives Events: click() รอจน overlay ที่บังอยู่หายไป', async ({ page }) => {
    await page.getByRole('button', { name: 'Run job' }).click(); // overlay 1.2 วินาที
    // ปุ่มนี้ถูก overlay บังอยู่ -> Playwright retry จนกว่าจะคลิกได้จริง
    await page.getByRole('button', { name: 'Load items' }).click();
    await expect(page.getByRole('list', { name: 'Items' }).getByRole('listitem')).toHaveCount(5);
  });
});
```

## Example of web-first assertions
```
// BAD :: isVisible() คืนค่าทันที ณ ตอนนั้น (ข้อมูลยังโหลดไม่เสร็จ) -> เหตุของ Flaky test ที่พบบ่อยที่สุดข้อหนึ่ง
expect(await list.isVisible()).toBe(false);

// GOOD ::  web-first assertion retry จนกว่าจะเห็น
await expect(list).toBeVisible();
```

Full example
```
import { test, expect } from '@playwright/test';
const NO_AUTH = { cookies: [], origins: [] };
test.use({ storageState: NO_AUTH });
test.beforeEach(async ({ page }) => { await page.goto('/lab.html'); });

test.describe('Web-first assertions vs การอ่านค่าครั้งเดียว', () => {

  test('isVisible() ไม่รอ  แต่ expect().toBeVisible() รอ', async ({ page }) => {
    await page.getByRole('button', { name: 'Load items' }).click();
    const list = page.getByRole('list', { name: 'Items' });

    // BAD :: isVisible() คืนค่าทันที ณ ตอนนั้น (ข้อมูลยังโหลดไม่เสร็จ) -> เหตุของ Flaky test ที่พบบ่อยที่สุดข้อหนึ่ง
    expect(await list.isVisible()).toBe(false);
    // GOOD ::  web-first assertion retry จนกว่าจะเห็น
    await expect(list).toBeVisible();
  });

  test('รอ loading หายแล้วตรวจข้อมูล', async ({ page }) => {
    await page.getByRole('button', { name: 'Load items' }).click();
    await expect(page.getByRole('status').filter({ hasText: 'Loading' })).toBeVisible();
    await expect(page.getByRole('status').filter({ hasText: 'Loading' })).toBeHidden();
    await expect(page.getByRole('listitem').filter({ hasText: 'Item' })).toHaveCount(5);
  });

  test('ปรับ timeout เฉพาะจุดที่ช้าจริง', async ({ page }) => {
    await page.getByRole('button', { name: 'Start order' }).click();
    await expect(page.getByTestId('order-status')).toHaveText('Processing');
    await expect(page.getByTestId('order-status')).toHaveText('Shipped', { timeout: 6_000 });
  });

  test('expect.poll: retry ค่าที่ต้องคำนวณเอง', async ({ page }) => {
    await page.getByRole('button', { name: 'Start order' }).click();
    await expect.poll(async () => page.getByTestId('order-status').textContent(), { timeout: 6_000 }).toBe('Shipped');
  });

  test('toPass: retry ทั้งชุดของขั้นตอน', async ({ page }) => {
    await page.getByRole('button', { name: 'Start order' }).click();
    await expect(async () => {
      const text = await page.getByTestId('order-status').innerText();
      expect(text).toBe('Shipped');
    }).toPass({ timeout: 6_000, intervals: [250, 500] });
  });
});
```