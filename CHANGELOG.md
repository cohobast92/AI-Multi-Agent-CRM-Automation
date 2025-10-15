# Changelog


## 2025-05-21
- Add integration tests for the new export endpoint

## 2025-05-21
- Clean up the deprecated alias and point callers to the new name

## 2025-05-22
- Improve performance by caching the result of the expensive lookup

## 2025-05-26
- Improve logging so we can trace requests through the pipeline in production

## 2025-05-26
- Implement basic rate limiting to avoid overwhelming the downstream service

## 2025-05-30
- Simplify the auth flow by using a single token source

## 2025-06-02
- Improve test coverage for the helpers module to above 90%

## 2025-06-03
- Implement a small in-memory cache for the config to avoid re-reading

## 2025-06-04
- Support loading config from multiple files with later overriding earlier

## 2025-06-04
- Clean up the TODO comments that were already addressed

## 2025-06-05
- Add a unit test for the edge case when the list is empty

## 2025-06-06
- Clean up unused imports and fix formatting to match the project style guide

## 2025-06-11
- Adjust buffer size for the stream reader to reduce memory usage

## 2025-06-11
- Remove obsolete workaround now that the upstream bug is fixed

## 2025-06-12
- Remove the feature flag now that the feature is fully rolled out

## 2025-06-16
- Improve the error recovery when the database connection is lost

## 2025-06-17
- Remove the deprecated wrapper and use the library API directly

## 2025-06-17
- Update the example config with all available options and comments

## 2025-06-18
- Simplify error messages so they are actionable for the end user

## 2025-06-20
- Correct the docstring to match the actual behavior of the function

## 2025-06-20
- Adjust timeout and retry settings based on production observations

## 2025-06-23
- Fix issue where empty input was not validated before passing to the parser

## 2025-06-26
- Remove deprecated CLI flag and update docs to use the new option

## 2025-06-30
- Fix incorrect type hint that was causing mypy to fail in CI

## 2025-06-30
- Implement a small in-memory cache for the config to avoid re-reading

## 2025-06-30
- Refactor the helper to accept an optional callback for progress

## 2025-07-01
- Bump version to 1.2.0 and add changelog entry for the new features

## 2025-07-02
- Clean up the deprecated alias and point callers to the new name

## 2025-07-02
- Bump the tool version and update the pre-commit hook config

## 2025-07-03
- Implement basic rate limiting to avoid overwhelming the downstream service

## 2025-07-04
- Clean up unused imports and fix formatting to match the project style guide

## 2025-07-04
- Fix race condition in the cache that could return stale data under load

## 2025-07-10
- Remove deprecated CLI flag and update docs to use the new option

## 2025-07-10
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2025-07-14
- Implement a simple metrics endpoint for Prometheus scraping

## 2025-07-14
- Adjust log level for noisy messages that were filling the logs

## 2025-07-14
- Bump the tool version and update the pre-commit hook config

## 2025-07-15
- Fix incorrect type hint that was causing mypy to fail in CI

## 2025-07-15
- Clean up the formatting and run the linter on the changed files

## 2025-07-16
- Bump the tool version and update the pre-commit hook config

## 2025-07-16
- Clean up the commented-out code that was left from debugging

## 2025-07-21
- Clean up the test fixtures and move shared data to a single file

## 2025-07-28
- Refactor exports so the public API is clearer and easier to use

## 2025-07-29
- Add a smoke test that runs in CI to catch obvious regressions

## 2025-07-29
- Support loading config from multiple files with later overriding earlier

## 2025-08-01
- Clean up leftover code from the previous implementation

## 2025-08-04
- Add a smoke test that runs in CI to catch obvious regressions

## 2025-08-04
- Simplify the config validation by using a declarative schema

## 2025-08-08
- Remove redundant check that was already covered by the validator

## 2025-08-08
- Add a comment explaining why we disable the linter on this line

## 2025-08-12
- Adjust the threshold so we only log when it's actually an issue

## 2025-08-12
- Simplify the validation flow by reusing the same schema

## 2025-08-15
- Improve the default config so it works out of the box for dev

## 2025-08-18
- Support both relative and absolute paths for the config file

## 2025-08-19
- Implement basic rate limiting to avoid overwhelming the downstream service

## 2025-08-19
- Support both relative and absolute paths for the config file

## 2025-08-25
- Update the deployment docs with the new environment variables

## 2025-08-25
- Refactor the parser to use a proper state machine instead of regex

## 2025-08-25
- Clean up the TODO comments that were already addressed

## 2025-08-26
- Simplify the config merge logic so overrides are predictable

## 2025-08-26
- Clean up the formatting and run the linter on the changed files

## 2025-08-26
- Adjust the pool size to match the actual concurrency we need

## 2025-08-26
- Adjust buffer size for the stream reader to reduce memory usage

## 2025-08-28
- Correct the formula used for calculating the backoff delay

## 2025-08-28
- Implement a simple metrics endpoint for Prometheus scraping

## 2025-09-01
- Implement a small in-memory cache for the config to avoid re-reading

## 2025-09-02
- Correct the default value for the feature flag in production

## 2025-09-02
- Update the example config with all available options and comments

## 2025-09-02
- Simplify error messages so they are actionable for the end user

## 2025-09-02
- Improve the startup time by lazy-loading the heavy modules

## 2025-09-03
- Improve test coverage for the helpers module to above 90%

## 2025-09-09
- Implement request ID propagation for better tracing across services

## 2025-09-11
- Handle the duplicate key case by merging the values instead of failing

## 2025-09-12
- Update the API docs with the new query parameters and examples

## 2025-09-16
- Update documentation to reflect the new API and usage examples

## 2025-09-16
- Improve the startup time by lazy-loading the heavy modules

## 2025-09-22
- Add a comment explaining why we disable the linter on this line

## 2025-09-22
- Fix the encoding issue when reading config files with non-ASCII

## 2025-09-24
- Add a note in the README about the breaking change in 2.0

## 2025-09-30
- Simplify error messages so they are actionable for the end user

## 2025-10-02
- Simplify the validation flow by reusing the same schema

## 2025-10-06
- Clean up leftover code from the previous implementation

## 2025-10-14
- Remove obsolete workaround now that the upstream bug is fixed

## 2025-10-15
- Support loading config from multiple files with later overriding earlier
