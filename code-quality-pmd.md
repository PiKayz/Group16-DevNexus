# Code Quality and Static Analysis Using PMD

## Han Htal Sein (Scrum Master) — Documentation Improvements

PMD documentation analysis shows a reduction from 107 to 4 reported violations, representing 103 fewer violations (96.26%). Both screenshots show 16 scanned files using one rule set.

### Screenshot evidence

**Before**

![PMD before — han-htal-sein](assets/pmd/han-htal-sein-before.webp)

**After**

![PMD after — han-htal-sein](assets/pmd/han-htal-sein-after.webp)

### Before and after

| PMD documentation rule | Before | After | Reduction |
| --- | ---: | ---: | ---: |
| CommentRequired | 99 | 4 | 95 |
| CommentSize | 8 | 0 | 8 |
| **Total** | **107** | **4** | **103** |

### Remaining violations

- `PopulationTotalsTest.ReportCall`
- `PopulationTotalsTest.ReportCall.run()`
- `WorldDatabaseIT.SqlAction`
- `WorldDatabaseIT.SqlAction.run()`

### Result

This contribution improves reported documentation compliance and supports readability, maintainability and team collaboration. All eight CommentSize warnings and 95 of the 99 CommentRequired warnings are no longer reported. The exact code changes and functional test results have not been independently verified.


## Khine Zaw Hein — NullAssignment

PMD static analysis identified a medium-priority `NullAssignment` violation in the `disconnect()` method of `Main.java` (originally line 256, column 23). The rule flags explicit assignments of `null` outside variable declarations as a potential code smell.

### Screenshot evidence

**Before**

![PMD before — khine-zaw-hein](assets/pmd/khine-zaw-hein-before.webp)

**After**

![PMD after — khine-zaw-hein](assets/pmd/khine-zaw-hein-after.webp)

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

## Win Aung — Design Improvements

The before-and-after screenshots show a reduction in reported PMD design violations from 25 to 7 (18 fewer violations, or 72%). The after scan covered 16 files using one rule set.

### Screenshot evidence

**Before**

![PMD before — win-aung](assets/pmd/win-aung-before.webp)

**After**

![PMD after — win-aung](assets/pmd/win-aung-after.webp)

### Before and after

| PMD design rule | Before | After | Reduction |
| --- | ---: | ---: | ---: |
| AvoidDeeplyNestedIfStmts | 1 | 0 | 1 |
| CyclomaticComplexity | 3 | 0 | 3 |
| SignatureDeclareThrowsException | 14 | 0 | 14 |
| TooManyMethods | 7 | 7 | 0 |
| **Total** | **25** | **7** | **18** |

### Result

The nested conditional warning in `PopulationTotals.printTotal()`, three complexity warnings in report tests, and fourteen generic exception declaration warnings are no longer reported in the after screenshot. Seven `TooManyMethods` warnings remain in `CityReports`, `Main`, `CityReportsTest`, `CountryReportsTest`, `MainTest`, `PopulationBreakdownsTest`, and `PopulationTotalsTest`.

The screenshots demonstrate a reduction in reported design violations. The exact refactoring, consistency of scan settings, and functional test results have not been independently verified.

## Htet Aung Lin — Error-Prone Improvements

PMD identified a medium-priority `AvoidLiteralsInIfCondition` warning in `CityReportsTest.java`, in `verifyTopCityBindings()` at line 166, column 23 before the change.

### Screenshot evidence

**Before**

![PMD before — Htet Aung Lin](assets/pmd/htet-aung-lin-before.webp)

**After**

![PMD after — Htet Aung Lin](assets/pmd/htet-aung-lin-after.webp)

### Before and after

| PMD metric | Before | After |
| --- | ---: | ---: |
| AvoidLiteralsInIfCondition | 1 | 0 |
| Error-prone violations | 36 | 35 |
| Code style violations | 282 | 283 |
| Documentation violations | 107 | 108 |
| Suppressed violations | 7 | 7 |

### Code improvement

Before:

```java
if (number == 12)
```

After:

```java
if (number == TOP_N_CITIES_IN_WORLD_REPORT)
```

### Result

Replacing the hard-coded literal with a descriptive constant improves readability and maintainability and eliminates the targeted warning. The screenshots also show one additional code style warning and one additional documentation warning. The after screenshot does not show the overall violation count, and functional test results have not been independently verified.

## Htet Aung Shine — Country Reports Code Quality Improvements

PMD analysis of `CountryReports.java` shows a reduction from 58 to 18 reported violations, representing 40 fewer violations (68.97%). Both screenshots show one scanned file using eight rule sets.

### Screenshot evidence

**Before**

![PMD before — Htet Aung Shine](assets/pmd/htet-aung-shine-before.webp)

**After**

![PMD after — Htet Aung Shine](assets/pmd/htet-aung-shine-after.webp)

### Before and after

| PMD category | Before | After | Reduction |
| --- | ---: | ---: | ---: |
| Best practices | 20 | 10 | 10 |
| Code style | 30 | 8 | 22 |
| Documentation | 3 | 0 | 3 |
| Error-prone | 1 | 0 | 1 |
| Performance | 4 | 0 | 4 |
| **Total** | **58** | **18** | **40** |

### Result

The before screenshot reports `SystemPrintln` warnings and code style issues including `LocalVariableCouldBeFinal` and `MethodArgumentCouldBeFinal`. The after screenshot shows final method parameters and use of an output stream (`out.println()`). Documentation, error-prone and performance violations are no longer reported. Ten best-practice and eight code style violations remain. These results support improved readability and maintainability. The exact full refactoring, scan configuration consistency and functional test results have not been independently verified.

## Hein Phyo — Error-Prone Violation Management

PMD error-prone analysis shows a reduction in active warnings from 36 to 8 (77.78%), with 28 warnings suppressed by annotation. Both scans covered 16 files using one rule set.

### Screenshot evidence

**Before**

![PMD before — Hein Phyo](assets/pmd/hein-phyo-before.webp)

**After**

![PMD after — Hein Phyo](assets/pmd/hein-phyo-after.webp)

### Before and after

| PMD rule | Before | After (active) |
| --- | ---: | ---: |
| AssignmentInOperand | 2 | 2 |
| AvoidAccessibilityAlteration | 2 | 0 |
| AvoidDuplicateLiterals | 18 | 5 |
| AvoidLiteralsInIfCondition | 1 | 0 |
| CloseResource | 12 | 0 |
| NullAssignment | 1 | 1 |
| **Total active violations** | **36** | **8** |
| Suppressed violations | 0 | 28 |

### Result

The after screenshot reports 28 violations suppressed by annotation and eight remaining active warnings. Suppression reduces visible warnings but does not itself resolve underlying defects. Suppressions should be justified and reviewed, particularly for resource management and accessibility alteration. The exact annotations, their justification, and functional test results have not been independently verified.
