# Assertion
* https://playwright.dev/docs/test-assertions
  * Auto-retrying assertions
  * Non-retrying assertions



## Comparison: Assertion Retries vs. Runner retryStrategy
Feature | expect.poll() | expect.toPass() | retryStrategy (immediate / deferred / isolated)
-- | -- | -- | --
Level | Inside a test (single assertion) | Inside a test (code block) | Test runner level (playwright.config.ts)
What Gets Retried | A single function returning a value | A block of UI actions and assertions | The entire failed test in a brand-new worker process
Execution Timing | Retries inline at intervals (100ms–1000ms) until timeout | Retries inline at intervals (100ms–1000ms) until timeout | Controlled by queue scheduling (immediate, deferred, or isolated)
Best Use Case | Waiting for an API response, DB record, or background job state | Retrying a flaky multi-step UI interaction (e.g., click + assert) | Managing CI execution order, timeouts, and worker resource contention


## Deep Dive: Choosing the [Right retryStrategy](https://playwright.dev/docs/test-retries#retry-strategy)

Strategy | How It Schedules the Retry | Ideal Use Case | Trade-off
-- | -- | -- | --
'immediate' (Default) | Spawns a new worker and retries the failed test before running the remaining unrun tests in that file. | Getting fast feedback on flaky tests during normal runs. | A persistently failing test burns all retry attempts upfront, delaying the first run of subsequent tests.
'deferred' | Pushes the retry to the end of the queue after all unrun tests have had their first attempt. | Time-boxed CI jobs where every test must get at least one execution attempt before the job times out. | You find out later in the run whether a flaky test ultimately passed.
'isolated' | Waits until all other tests finish, then runs retries one at a time with zero parallelism. | Resource-heavy tests that fail due to CPU/memory spikes or concurrency collisions when other workers run simultaneously. | Significantly increases total test suite duration since retries cannot run in parallel.



trategy | How It Schedules the Retry | Ideal Use Case | Trade-off
-- | -- | -- | --
'immediate' (Default) | Spawns a new worker and retries the failed test before running the remaining unrun tests in that file. | Getting fast feedback on flaky tests during normal runs. | A persistently failing test burns all retry attempts upfront, delaying the first run of subsequent tests.
'deferred' | Pushes the retry to the end of the queue after all unrun tests have had their first attempt. | Time-boxed CI jobs where every test must get at least one execution attempt before the job times out. | You find out later in the run whether a flaky test ultimately passed.
'isolated' | Waits until all other tests finish, then runs retries one at a time with zero parallelism. | Resource-heavy tests that fail due to CPU/memory spikes or concurrency collisions when other workers run simultaneously. | Significantly increases total test suite duration since retries cannot run in parallel.


trategy | How It Schedules the Retry | Ideal Use Case | Trade-off
-- | -- | -- | --
'immediate' (Default) | Spawns a new worker and retries the failed test before running the remaining unrun tests in that file. | Getting fast feedback on flaky tests during normal runs. | A persistently failing test burns all retry attempts upfront, delaying the first run of subsequent tests.
'deferred' | Pushes the retry to the end of the queue after all unrun tests have had their first attempt. | Time-boxed CI jobs where every test must get at least one execution attempt before the job times out. | You find out later in the run whether a flaky test ultimately passed.
'isolated' | Waits until all other tests finish, then runs retries one at a time with zero parallelism. | Resource-heavy tests that fail due to CPU/memory spikes or concurrency collisions when other workers run simultaneously. | Significantly increases total test suite duration since retries cannot run in parallel.


trategy | How It Schedules the Retry | Ideal Use Case | Trade-off
-- | -- | -- | --
'immediate' (Default) | Spawns a new worker and retries the failed test before running the remaining unrun tests in that file. | Getting fast feedback on flaky tests during normal runs. | A persistently failing test burns all retry attempts upfront, delaying the first run of subsequent tests.
'deferred' | Pushes the retry to the end of the queue after all unrun tests have had their first attempt. | **Time-boxed** CI jobs where every test must get at least one execution attempt before the job times out. | You find out later in the run whether a flaky test ultimately passed.
'isolated' | Waits until all other tests finish, then runs retries one at a time with zero parallelism. | **Resource-heavy** tests that fail due to CPU/memory spikes or concurrency collisions when other workers run simultaneously. | Significantly increases total test suite duration since retries cannot run in parallel.



