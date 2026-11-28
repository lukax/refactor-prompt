# Architecture Refactoring Playbook

A reusable [refactoring prompt](architecture-refactor.md) for coding agents. Use it when a business rule lives in several places or a change crosses too many module boundaries. The goal is to simplify the design in small, verified commits while preserving behavior and external contracts.

## Use it with any coding agent

Open the agent in the repository you want to refactor. Paste the [prompt](architecture-refactor.md) into the session, or attach the file and ask: **“Apply this refactoring goal to the current repository.”** The prompt calls for an isolated Git worktree and a separate commit for each verified batch.

To keep a local copy you can reference across projects:

```sh
git clone https://github.com/lukax/architecture-refactoring-playbook.git ~/repos/architecture-refactoring-playbook
```

## omp

From the repository you want to refactor, start a fresh interactive session with the playbook as its goal. This requires goal mode (`goal.enabled`).

```sh
omp --goal "$(cat ~/repos/architecture-refactoring-playbook/architecture-refactor.md)"
```

If omp is already open in the target repository, enter this in the session instead:

```text
/goal Read ~/repos/architecture-refactoring-playbook/architecture-refactor.md and apply it to the current repository.
```

## Claude Code

From the repository you want to refactor, pass the playbook as the opening message. The shell reads the file, so Claude Code does not need access to the playbook checkout.

```sh
claude "$(cat ~/repos/architecture-refactoring-playbook/architecture-refactor.md)"
```

Already in a Claude Code session? Paste the contents of [architecture-refactor.md](architecture-refactor.md) directly into the prompt. No `CLAUDE.md` change is needed; the playbook applies only to this conversation.
