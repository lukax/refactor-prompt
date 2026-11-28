# Conventional Commits

Write each commit subject as `type: summary` or `type(scope): summary`. Use a short imperative summary (“add”, not “added”). Include a scope only when it helps a reader locate the change.

Choose the type by what changed:

- `feat`: add a capability, such as a new reusable prompt.
- `fix`: correct behavior that did not work as intended.
- `refactor`: change the structure without adding a feature or fixing a bug.
- `docs`: change instructions or examples, not the behavior they describe.
- `test`: add or correct tests without changing the behavior under test.
- `chore`: maintain repository tooling or configuration.

For example, `docs: add Codex CLI usage instructions` describes a README change; `feat: add architecture refactoring playbook` describes the prompt itself. If the reason for a change is not clear from the subject, explain it in a body after a blank line.

For a breaking change, put `!` before the colon or add a `BREAKING CHANGE:` footer. Use the footer when readers need migration instructions:

```text
refactor!: rename architecture-refactor.md to architecture.md

BREAKING CHANGE: Update scripts that load architecture-refactor.md to load architecture.md instead.
```

Reference: [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).
