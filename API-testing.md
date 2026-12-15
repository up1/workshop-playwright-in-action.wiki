# API testing
* https://playwright.dev/docs/api-testing

## Workshop
* https://github.com/up1/demo-api-playwright
* https://demo-api-playwright.vercel.app/api/posts
* https://demo-api-playwright.vercel.app/doc
* https://demo-api-playwright.vercel.app/doc/openapi.yaml

## Mocking server and Intercepts request fixture ?

Approach | Best For | Intercepts request fixture?
-- | -- | --
page.route() | Frontend E2E tests mocking backend calls | No (Browser only)
MSW (msw/node) | Pure JS/TS API tests mocking external APIs | Yes
Local Server / WireMock/ Stubby / Postman Mock Server | Multi-language tests or mocking third-party services | Yes

