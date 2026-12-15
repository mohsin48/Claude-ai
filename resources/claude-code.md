# Claude Code

Claude Code is Anthropic's agentic coding tool. It can help explore a codebase, explain code, edit files, run commands, and support software development workflows.

## Start here

- [Claude Code overview](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Install Claude Code](https://docs.anthropic.com/en/docs/claude-code/setup)
- [Common workflows](https://docs.anthropic.com/en/docs/claude-code/common-workflows)
- [Settings](https://docs.anthropic.com/en/docs/claude-code/settings)
- [Best practices](https://www.anthropic.com/engineering/claude-code-best-practices)
- [GitHub repository](https://github.com/anthropics/claude-code)

## Useful official projects

- [Claude Code](https://github.com/anthropics/claude-code)
- [Claude Code GitHub Action](https://github.com/anthropics/claude-code-base-action)
- [Claude Agent SDK for TypeScript](https://github.com/anthropics/claude-agent-sdk-typescript)

## Example workflow

1. Open a project directory and start Claude Code using the official installation instructions.
2. Ask Claude to inspect the repository and summarize its architecture before making changes.
3. Describe one focused task and any constraints or files it should avoid.
4. Review the proposed changes and inspect the diff.
5. Run tests and checks before committing.

## Example prompts

**Understand a project**

> Inspect this repository. Explain its architecture, main entry points, dependencies, and how to run its tests. Do not modify any files.

**Plan a feature**

> I want to add [feature]. First inspect the existing code and propose a step-by-step implementation plan. Do not edit files until I approve the plan.

**Review changes**

> Review my current changes for bugs, security issues, regressions, and missing tests. Prioritize actionable findings and do not modify files.

## Safety

Claude Code can run commands and modify files. Read proposed actions, avoid granting unnecessary permissions, and keep backups or version control in place.