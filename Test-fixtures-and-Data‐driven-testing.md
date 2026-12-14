# Test fixtures and Data-driven testing
* https://playwright.dev/docs/test-fixtures

## Comparison and when to use 

Feature | Test Fixtures | Data-Driven Loops
-- | -- | --
Primary Goal | Reusable setup, teardown, and dependencies | Testing multiple inputs against one workflow
Best Used For | Page objects, DB connections, auth states | Form validations, search queries, role matrices
Execution | Runs once per test that requests it | Generates a separate test case per data item

