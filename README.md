Main Status [![Main Build](https://github.com/PiKayz/Group16-DevNexus/actions/workflows/main.yml/badge.svg?branch=main)](https://github.com/PiKayz/Group16-DevNexus/actions/workflows/main.yml?query=branch%3Amain)
[![Coverage (main)](https://codecov.io/gh/PiKayz/Group16-DevNexus/branch/main/graph/badge.svg)](https://app.codecov.io/github/PiKayz/Group16-DevNexus/tree/main)

Develop Status [![Develop Build](https://img.shields.io/github/actions/workflow/status/PiKayz/Group16-DevNexus/main.yml?branch=develop&label=build)](https://github.com/PiKayz/Group16-DevNexus/actions/workflows/main.yml)

License [![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg?style=flat-square)](https://opensource.org/licenses/Apache-2.0) [![Code Quality](https://img.shields.io/badge/Code%20Quality-PMD-brightgreen?style=flat-square)](code-quality-pmd.md)

Release [![Releases](https://img.shields.io/github/release/PiKayz/Group16-DevNexus/all.svg?style=flat-square)](https://github.com/PiKayz/Group16-DevNexus/releases)

# Group16-DevNexus

A Java population reporting application for the SET09803 DevOps coursework, using the MySQL World database, Maven, Docker Compose and GitHub Actions.

**Project documentation:** [Code of Conduct](CODE_OF_CONDUCT.md) · [Contributing](CONTRIBUTING.md) · [Code Quality (PMD)](code-quality-pmd.md)

## Code Quality

See the [PMD code quality report](code-quality-pmd.md) for team contributions, before-and-after static analysis results, screenshot evidence and outstanding warnings. See [Contributing](CONTRIBUTING.md#code-quality-and-static-analysis) for the review workflow.

## Team members

| Student ID | Member | GitHub username | Role / report responsibility |
|---|---|---|---|
| 40870407 | Htet Aung Shine | htetaungshine572005-pixel | Country reports 1–6 |
| 40870386 | Htet Aung Lin | 40870386-HtetAungLin | City reports 7–11 |
| 40870385 | Khaine Zaw Hein | KhaineZawHein | Product Owner; population totals 26–31 |
| 40870405 | Hein Phyo | Fineshit-fys | Capital city reports 17–22 |
| 40870397 | Win Aung | wina23490-spec | Top-N city reports 12–16; language report 32 |
| 40870404 | Han Htal Sein | PiKayz | Scrum Master; repository coordination; population breakdowns 23–25 and database integration |

## Group Contribution

Group name: **Group16-DevNexus**

| Student ID | Member | Code Review 1 (%) | Code Review 2 (%) |
|---|---|---:|---:|
| 40870407 | Htet Aung Shine | 16.67 | 16.40 |
| 40870386 | Htet Aung Lin | 16.67 | 16.40 |
| 40870385 | Khaine Zaw Hein | 16.67 | 16.40 |
| 40870405 | Hein Phyo | 16.67 | 16.40 |
| 40870397 | Win Aung | 16.66 | 16.40 |
| 40870404 | Han Htal Sein | 16.66 | 18.00 |
| **Total** | | **100.00** | **100.00** |

Code Review 1 uses an equal split of 100 / 6 per member, with 0.01% rounding adjustments to total exactly 100%. Code Review 2 records the team-approved contribution percentages, totaling 100.00%.

## Report integration status

The integrated report implementation is merged into `main` and published in [release v1.0.0](https://github.com/PiKayz/Group16-DevNexus/releases/tag/v1.0.0). The [release CI workflow](https://github.com/PiKayz/Group16-DevNexus/actions/runs/46963408522) completed successfully on 2 December 2026 (UTC). Its integration test log confirms execution of Reports 1–32 against the MySQL World database.

| Category | Reports executed in integration CI | Count |
|---|---|---:|
| Country | 1–6 | 6 |
| City | 7–16 | 10 |
| Capital city | 17–22 | 6 |
| Population breakdown | 23–25 | 3 |
| Population totals | 26–31 | 6 |
| Language | 32 | 1 |
| **Total** | **1–32** | **32** |

**Implemented and executed: 32 of 32 reports (100%).** The release CI recorded 83 unit tests and 89 full-suite tests (including 6 integration tests), with zero failures, errors or skipped tests. This confirms execution and passing automated assertions, not independent acceptance of every individual coursework requirement.

## Sprint schedule

| Sprint | Start date | End date |
|---|---|---|
| Sprint 1 | 08 October 2026 | 11 October 2026 |
| Sprint 2 | 12 October 2026 | 14 October 2026 |
| Sprint 3 | 15 October 2026 | 31 October 2026 |
| Sprint 4 | 01 November 2026 | 20 November 2026 |

## Collaboration

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for team expectations and fair enforcement. Work on assigned feature branches, open pull requests to `develop`, obtain a peer review and pass CI before merge. Han Htal Sein coordinates final repository merges.
