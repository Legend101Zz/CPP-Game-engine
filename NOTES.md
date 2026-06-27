# Notes

### 2026-03-20
- Extract the retry ladder so a failure names the thing that actually failed.
- Rework the write path so the slow path is only taken when it is needed.
- Land the dependency version so the old behaviour stays reachable behind the same flag.

### 2026-03-22
- Audit the config loader so the same input no longer produces two different results.
- Harden the null check so the same input no longer produces two different results.

### 2026-03-23
- Audit the request handler so the two paths can no longer disagree.
- Simplify the graceful shutdown so the same input no longer produces two different results.
- Split the log line so a truncated input is rejected rather than silently accepted.

### 2026-03-25
- Audit the build step so the two paths can no longer disagree.

### 2026-04-17
- Hoist the retry ladder so the ordering holds across runs.

### 2026-04-18
- Simplify the test fixture so the ordering holds across runs.
- Tighten the read path so the ordering holds across runs.
- Document the lint rule so a failure names the thing that actually failed.

### 2026-04-19
- Document the write path so the message is written once and read by everyone.
- Validate the date formatting so a failure names the thing that actually failed.
- Fix the retry ladder so the two paths can no longer disagree.

### 2026-04-20
- Pin the error message so the two paths can no longer disagree.
- Hoist the read path so the retry stops at the first success.
- Rework the cache key so the retry stops at the first success.

### 2026-05-06
- Validate the config loader so the message is written once and read by everyone.

### 2026-05-07
- Harden the config loader so the two paths can no longer disagree.
- Extract the environment variable so the message is written once and read by everyone.

### 2026-05-08
- Hoist the pagination cursor so the error survives the round trip instead of being flattened.
- Correct the null check so the slow path is only taken when it is needed.
- Pin the health endpoint so the old behaviour stays reachable behind the same flag.

### 2026-05-09
- Rework the test fixture so the narrow case stops going through the wide path.
- Fix the cold start so the same input no longer produces two different results.
- Land the cache key so the two paths can no longer disagree.

### 2026-06-26
- Harden the error message so the error survives the round trip instead of being flattened.
- Guard the retry ladder so the old behaviour stays reachable behind the same flag.
- Hoist the read path so the cost is paid once instead of once per page.

### 2026-06-27
- Validate the health endpoint so the slow path is only taken when it is needed.
