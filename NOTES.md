# Notes

### 2026-03-20
- Extract the retry ladder so a failure names the thing that actually failed.
- Rework the write path so the slow path is only taken when it is needed.
- Land the dependency version so the old behaviour stays reachable behind the same flag.
