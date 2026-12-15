# Claude Skills, Agents and Plugins

Resources for extending Claude workflows with reusable instructions, specialized capabilities, and agentic applications.

## Official resources

- [Anthropic Agent Skills repository](https://github.com/anthropics/skills)
- [Claude Code plugins repository](https://github.com/anthropics/claude-plugins-official)
- [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Claude Agent SDK documentation](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/sdk)
- [Claude Cookbook](https://github.com/anthropics/claude-cookbooks)

## Concepts

- **Skills:** Reusable instructions and supporting files that help Claude perform a class of tasks consistently.
- **Agents:** Systems that use a model, tools, and a loop to work toward a goal.
- **Plugins:** Packaged extensions that can add commands, agents, skills, and integrations to a workflow.

## Good practices

1. Keep each skill focused on a clear task.
2. Write instructions that are specific, testable, and easy to follow.
3. Document required tools, permissions, and dependencies.
4. Do not include API keys, passwords, or other secrets.
5. Test skills and plugins in a safe environment before using them on important work.
6. Review any actions an agent proposes to take.