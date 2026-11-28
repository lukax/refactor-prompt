# Refactor Prompt

A reusable [refactoring prompt](architecture.md) for coding agents. Use it when a business rule lives in several places or a change crosses too many module boundaries. The goal is to simplify the design in small, verified commits while preserving behavior and external contracts.

## Use it with any coding agent

Open the agent in the repository you want to refactor. Paste the [prompt](architecture.md) into the session, or attach the file and ask: **“Apply this refactoring goal to the current repository.”** The prompt calls for an isolated Git worktree and a separate commit for each verified batch.

To keep a local copy you can reference across projects:

```sh
git clone https://github.com/lukax/refactor-prompt.git ~/repos/refactor-prompt
```

## omp

From the repository you want to refactor, start a fresh interactive session with the prompt as its goal. This requires goal mode (`goal.enabled`).

```sh
omp --goal "$(cat ~/repos/refactor-prompt/architecture.md)"
```

If omp is already open in the target repository, enter this in the session instead:

```text
/goal Read ~/repos/refactor-prompt/architecture.md and apply it to the current repository.
```

## Claude Code

From the repository you want to refactor, pass the prompt as the opening message. The shell reads the file, so Claude Code does not need access to the prompt repository.

```sh
claude "$(cat ~/repos/refactor-prompt/architecture.md)"
```

Already in a Claude Code session? Paste the contents of [architecture.md](architecture.md) directly into the session. No `CLAUDE.md` change is needed; the instructions apply only to this conversation.

## Codex CLI

From the repository you want to refactor, start Codex in a new Git worktree with the prompt as its opening message:

```sh
codex --worktree "$(cat ~/repos/refactor-prompt/architecture.md)"
```

If Codex is already open in the target repository, paste the contents of [architecture.md](architecture.md) into the session. No `AGENTS.md` change is needed.

## Contributing

Use [Conventional Commits](conventional-commits.md) for changes to this repository.
