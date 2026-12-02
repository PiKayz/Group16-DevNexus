# Contributing to Group16-DevNexus

## Reporting a bug

Search [existing issues](https://github.com/PiKayz/Group16-DevNexus/issues) before opening a new one. Use the **Bug report** form and include the affected report number (1–32, or N/A), release tag or commit, environment, reproduction steps, expected output and actual output. Attach a short sanitized log excerpt when relevant. Never publish credentials, tokens or personal information.

## Tracking and resolving bugs

New bug reports receive the `bug` label. A team member reproduces the issue, links it to the relevant report or CI job, and assigns an owner. Track progress on the project's Kanban board and record each status change. Use the existing `duplicate`, `invalid` or `wontfix` label if closing an issue for one of those reasons, and explain the decision in the issue.

Fixes should use the team's branch and pull-request review process. Add a regression test where practical, run `mvn test`, and check the Docker Compose or integration test path affected by the bug. Link the pull request to the issue, and mark the issue Done once the fix is verified on the intended branch. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for team conduct.

## Code quality and static analysis

All contributors should review Java changes using PMD before requesting a merge into `develop`.

1. Work on the assigned feature branch and keep changes focused on the relevant issue.
2. Run PMD on affected Java files (for example, using the IDE PMD plugin). Record the scan scope and rule sets, and use comparable settings for before-and-after scans.
3. Address relevant warnings through refactoring, clear naming, documentation and safe resource handling. Justify any necessary suppression in the code or pull request; suppressed warnings must not be counted as fixed defects.
4. Run `mvn test` and any relevant integration tests. Check CI results and document any remaining warnings or test failures.
5. Update the [Code Quality (PMD) report](code-quality-pmd.md) with the contributor name, affected rules and files, before-and-after counts, explanation of the changes, remaining or suppressed warnings, and screenshot evidence where available. Store screenshots under `assets/pmd/` with descriptive filenames.
6. Open a pull request to `develop`, link relevant issues and evidence, obtain peer review and resolve outstanding review comments before merging. The Scrum Master coordinates final repository merges.

### Pull request checklist

- [ ] PMD results reviewed and relevant findings addressed or justified.
- [ ] Before-and-after evidence recorded when applicable.
- [ ] Unit tests and relevant integration tests run.
- [ ] CI checks pass and peer review is complete before merge.
