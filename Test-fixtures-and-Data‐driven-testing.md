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


## Data-Driven Testing (Parameterized Tests)


