## Mocking
* https://playwright.dev/docs/network

## Sequence diagram of web and API

```mermaid
sequenceDiagram
    autonumber
    participant Web
    participant API

    Note over Web,API: Open the app at "/"
    Web->>API: GET /api/me
    API-->>Web: 401 Unauthorized
    Note over Web: Redirect to /login.html

    Note over Web: Fill username "admin" and password "admin123", click "Sign in"
    Web->>API: POST /api/login
    API-->>Web: 200 {status: success, message: Login successful}
    Web->>API: GET /api/me
    API-->>Web: 200 {username: admin, role: admin, name: Admin Boss Somkiat}
    Note over Web: Show "My leave requests"

    Note over Web: Go to /admin.html
    Web->>API: GET /api/me
    API-->>Web: 200 admin profile
    Web->>API: GET /api/requests?status=pending
    API-->>Web: 200 [Alice (id 3), Bob (id 4), Charlie (id 5)]
    Note over Web: Show "Pending approvals", caption "3 pending request(s)" and the first row
```

## Example code
```
import { test, expect } from '@playwright/test';

test.describe('Login features with mocking', () => {
  test.beforeEach(async ({ page }) => {
    // Intercept network requests for mocking

    // POST https://demo-web-playwright.vercel.app/api/login
    await page.route('https://demo-web-playwright.vercel.app/api/login', route =>
      route.fulfill({
        status: 200,
        contentType: 'application/json',
        body: JSON.stringify({
          status: 'success',
          message: 'Login successful'
        })
      })
    );

    // Me => first time=401 and second time=200
    let meCallCount = 0;
    await page.route('https://demo-web-playwright.vercel.app/api/me', route => {
      meCallCount++;
      if (meCallCount === 1) {
        route.fulfill({
          status: 401,
          contentType: 'application/json',
          body: JSON.stringify({
            message: 'Unauthorized'
          })
        });
      } else {
        route.fulfill({
          status: 200,
          contentType: 'application/json',
          body: JSON.stringify({
            username: 'admin',
            role: 'admin',
            name: 'Admin Boss Somkiat'
          })
        });
      }
    });

    await page.route('https://demo-web-playwright.vercel.app/api/requests?status=pending', route =>
      route.fulfill({
        status: 200,
        contentType: 'application/json',
        body: JSON.stringify([
          {
            id: 3,
            owner: 'alice',
            type: 'personal',
            startDate: '2027-01-10',
            endDate: '2027-01-10',
            reason: 'Visa appointment',
            status: 'pending',
            ownerName: 'Alice Wonder 222'
          },
          {
            id: 4,
            owner: 'bob',
            type: 'annual',
            startDate: '2027-02-01',
            endDate: '2027-02-05',
            reason: 'Family trip to Chiang Mai',
            status: 'pending',
            ownerName: 'Bob Builder'
          },
          {
            id: 5,
            owner: 'charlie',
            type: 'sick',
            startDate: '2027-03-01',
            endDate: '2027-03-03',
            reason: 'Flu',
            status: 'pending',
            ownerName: 'Charlie Chaplin'
          }
        ])
      })
    );

    page.route('https://demo-web-playwright.vercel.app/api/config', route =>
      route.fulfill({
        status: 200,
        contentType: 'application/json',
        body: JSON.stringify({
          env: 'local'
        })
      })
    );


    await page.goto('/');
  });

  test('Mocking with Network Requests', async ({ page }) => {
    // Check rediect to login.html and page is ready for login
    await expect(page).toHaveURL('/login.html');
    await expect(page.getByRole('textbox', { name: 'Username' })).toBeVisible();

    // Fill in login credentials and submit the form
    await page.getByRole('textbox', { name: 'Username' }).click();
    await page.getByRole('textbox', { name: 'Username' }).fill('admin');
    await page.getByRole('textbox', { name: 'Password' }).click();
    await page.getByRole('textbox', { name: 'Password' }).fill('admin123');
    await page.getByRole('button', { name: 'Sign in' }).click();

    // Check text in page = My leave requests
    const myLeaveRequestsHeading = await page.locator('h1');
    await expect(myLeaveRequestsHeading).toHaveText('My leave requests');

    // Check url admin.html-
    await page.goto('/admin.html');
    await expect(page).toHaveURL('/admin.html');
    // Check text in page element <h1>Pending approvals</h1> = Pending approvals
    const heading = await page.locator('h1');
    await expect(heading).toHaveText('Pending approvals');
    // Check if the table of pending approvals is visible #content > table > caption
    const tableCaption = await page.locator('#content > table > caption');
    await expect(tableCaption).toHaveText('3 pending request(s)');
    await expect(tableCaption).toBeVisible();
    // List of pending approvals in tr => #content > table > tbody > tr:nth-child(1)
    const firstRow = await page.locator('#content > table > tbody > tr:nth-child(1)');
    await expect(firstRow).toBeVisible();
  });

});
```