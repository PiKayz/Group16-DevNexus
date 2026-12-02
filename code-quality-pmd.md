# Code Quality and Static Analysis Using PMD

## Khine Zaw Hein — NullAssignment

PMD static analysis identified a medium-priority `NullAssignment` violation in the `disconnect()` method of `Main.java` (originally line 256, column 23). The rule flags explicit assignments of `null` outside variable declarations as a potential code smell.

### Before and after

| PMD metric | Before | After |
| --- | ---: | ---: |
| Total violations | 697 | 696 |
| Error-prone violations | 36 | 35 |
| NullAssignment violations | 1 | 0 |
| Best practices | 259 | 259 |
| Code style | 282 | 282 |
| Documentation | 107 | 107 |
| Multithreading | 4 | 4 |
| Performance | 9 | 9 |
| Suppressed violations | 7 | 7 |

### Result

The before-and-after PMD screenshots show that the `NullAssignment` warning was eliminated, reducing the total violation count by one without changing the other reported categories or the suppression count. This demonstrates a targeted improvement in static code quality. The screenshots do not establish the exact code change or confirm that functional tests passed.
