
---
name: update-dependencies
description: >
  Analyze and safely update project dependencies.
  Use when maintaining dependencies, updating packages,
  resolving outdated packages or addressing dependency
  security vulnerabilities.
---

# Update Dependencies

## Objective

Keep project dependencies up to date while preserving
application functionality, stability and security.

## Workflow

1. Identify the project's technology stack and package manager.
2. Inspect dependency manifests and lock files.
3. Identify outdated dependencies.
4. Check for known security vulnerabilities.
5. Review release notes and potential breaking changes.
6. Apply compatible patch and minor updates.
7. Request approval before applying major updates.
8. Update dependency manifests and lock files.
9. Run the application build.
10. Run existing automated tests.
11. Review changes using git diff.
12. Generate a dependency update report.

## Constraints

- Respect existing project conventions.
- Preserve existing application functionality.
- Do not introduce unnecessary dependencies.
- Do not modify unrelated application code.
- Do not disable or remove failing tests.
- Do not expose credentials or secrets.
- Do not commit or push changes without user approval.

## Error Handling

If an update introduces a build or test failure:

- Identify the affected dependency.
- Investigate the cause.
- Revert the affected update if necessary.
- Report unresolved issues to the user.

## Output

Provide a summary containing:

- Package manager
- Updated dependencies
- Previous and new versions
- Resolved security vulnerabilities
- Potential breaking changes
- Build and test results
- Remaining outdated dependencies
- Recommended follow-up actions
