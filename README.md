<div align="center">

# Awesome Claude AI

**A curated collection of Claude AI tools, models, prompts, workflows, integrations, and learning resources.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Anthropic](https://img.shields.io/badge/Powered%20by-Anthropic-191919)](https://www.anthropic.com/)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

*Discover useful resources and build better workflows with Claude.*

</div>

---

## Contents

- [About](#about)
- [Claude at a glance](#claude-at-a-glance)
- [Official Claude products](#official-claude-products)
- [Models and API](#models-and-api)
- [Claude Code](#claude-code)
- [Skills, agents and plugins](#skills-agents-and-plugins)
- [MCP and integrations](#mcp-and-integrations)
- [Prompts and workflows](#prompts-and-workflows)
- [Learning resources](#learning-resources)
- [Community projects](#community-projects)
- [Responsible use](#responsible-use)
- [Contributing](#contributing)

## About

Awesome Claude AI is a community-maintained list of useful resources for **Claude**, the AI assistant and family of models developed by [Anthropic](https://www.anthropic.com/).

The goal is to make it easier for beginners, developers, creators, and teams to discover reliable Claude resources in one place. The collection covers the Claude chat experience, API development, Claude Code, agent skills, MCP servers, prompts, and practical tutorials.

> This is an independent community resource. It is not affiliated with, endorsed by, or maintained by Anthropic.

## Claude at a glance

- **Claude chat:** Write, brainstorm, analyze, learn, and work with documents at [claude.ai](https://claude.ai/).
- **Claude API:** Build Claude-powered applications with the [Anthropic API](https://docs.anthropic.com/).
- **Claude Code:** Work with an agentic coding tool in your terminal and development workflow.
- **Tool connections:** Connect Claude-compatible tools and data sources using the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/).
- **Customization:** Extend workflows with skills, agents, and plugins.

## Official Claude products

| Resource | Description |
| --- | --- |
| [Claude](https://claude.ai/) | Chat with Claude. |
| [Anthropic](https://www.anthropic.com/) | Company, research, and product information. |
| [Claude plans](https://claude.com/pricing) | Current plan and feature information. |
| [Claude Help Center](https://support.claude.com/) | Product help and account guidance. |
| [Claude for Desktop](https://claude.com/download) | Desktop app and downloads. |
| [Anthropic Console](https://console.anthropic.com/) | Manage API access and development. |
| [Anthropic API docs](https://docs.anthropic.com/) | API documentation and guides. |

More links: [Official resources](resources/official.md).

## Models and API

- [Models overview](https://docs.anthropic.com/en/docs/about-claude/models/overview) — current model families and selection guidance.
- [API getting started](https://docs.anthropic.com/en/docs/get-started) — make your first API request.
- [API reference](https://docs.anthropic.com/en/api) — endpoints and parameters.
- [Prompt engineering](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) — improve the quality and consistency of responses.
- [Tool use](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/overview) — let Claude interact with external tools.
- [Vision](https://docs.anthropic.com/en/docs/build-with-claude/vision) — work with image inputs.
- [Anthropic Cookbook](https://github.com/anthropics/claude-cookbooks) — practical examples and notebooks.

**Tip:** Model names, availability, context limits, and pricing can change. Always check Anthropic's official model and pricing pages before choosing a model for production.

## Claude Code

Claude Code helps developers understand and modify codebases, work with files, run development tasks, and automate parts of their coding workflow.

- [Claude Code product page](https://claude.com/product/claude-code)
- [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Claude Code GitHub repository](https://github.com/anthropics/claude-code)
- [Claude Code best practices](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Official Claude Code action](https://github.com/anthropics/claude-code-base-action)

See the [Claude Code guide](resources/claude-code.md) for setup topics and workflow ideas.

## Skills, agents and plugins

- [Anthropic Agent Skills](https://github.com/anthropics/skills) — examples and resources for agent skills.
- [Official Claude Code plugins](https://github.com/anthropics/claude-plugins-official) — Anthropic-managed plugin directory.
- [Claude Agent SDK for TypeScript](https://github.com/anthropics/claude-agent-sdk-typescript) — build agentic applications with TypeScript.
- [Claude Agent SDK for Python](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/sdk) — SDK documentation and examples.

Explore the [skills and agents section](resources/skills-and-agents.md).

## MCP and integrations

The [Model Context Protocol](https://modelcontextprotocol.io/) is an open protocol for connecting AI applications to external tools and data.

- [MCP documentation](https://modelcontextprotocol.io/docs)
- [MCP specification](https://modelcontextprotocol.io/specification)
- [MCP servers repository](https://github.com/modelcontextprotocol/servers)
- [Anthropic MCP introduction](https://www.anthropic.com/news/model-context-protocol)
- [Claude integrations help](https://support.claude.com/)

Read the [MCP and integrations guide](resources/mcp-and-integrations.md). Review permissions and understand what data a server can access before connecting it.

## Prompts and workflows

A good prompt gives Claude a clear goal, relevant context, constraints, and an expected output format.

- [Anthropic prompt engineering guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Interactive prompt engineering tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [Anthropic prompt library](https://docs.anthropic.com/en/prompt-library/library)
- [Prompt collection](resources/prompts-and-workflows.md)

## Learning resources

- [Anthropic documentation](https://docs.anthropic.com/)
- [Anthropic courses](https://anthropic.skilljar.com/)
- [Anthropic research](https://www.anthropic.com/research)
- [Claude Cookbook](https://github.com/anthropics/claude-cookbooks)
- [Prompt engineering tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [MCP documentation](https://modelcontextprotocol.io/docs)

## Community projects

Useful open-source projects from the wider ecosystem:

| Project | What it offers |
| --- | --- |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | Open-source AI software development agent. |
| [Cline](https://github.com/cline/cline) | AI coding assistant for the editor. |
| [Continue](https://github.com/continuedev/continue) | Open-source AI code assistant for IDEs. |
| [MCP servers](https://github.com/modelcontextprotocol/servers) | Example MCP servers and integrations. |

Community projects are independent and may change ownership, features, or maintenance status. Check each project's documentation and license before use.

## Responsible use

- Never paste passwords, private keys, API secrets, or confidential data into a prompt.
- Review generated code before running it, especially commands that modify files or systems.
- Check tool and MCP permissions before granting access to accounts or local files.
- Verify important facts, citations, calculations, and generated outputs.
- Follow Anthropic's terms, usage policies, and the licenses of third-party projects.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request.

If you find a broken link, outdated resource, or useful Claude project, open an issue or submit a pull request.

---

<div align="center">

**Built for the Claude community.**

If this list helps you, consider giving the repository a ⭐

</div>