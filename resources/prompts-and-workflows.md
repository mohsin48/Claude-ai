# Claude Prompts and Workflows

These starter prompts are designed to be adapted. Replace bracketed text with your own context.

## 1. Learn a topic

```text
Act as a patient tutor. Teach me [topic] from beginner to intermediate level.
Start by checking what I already know. Explain one concept at a time,
use practical examples, and give me a short exercise after each lesson.
```

## 2. Research with source discipline

```text
Research [topic] using the sources I provide. Separate verified facts,
reasonable interpretations, and unknowns. Cite the source for each
important claim. Do not invent sources or fill gaps with guesses.
```

## 3. Improve writing

```text
Rewrite the text below for [audience]. Preserve the original meaning
and important details. Make it clear, natural, and concise.
Return the revised version first, followed by a short list of major changes.

Text:
[Paste text]
```

## 4. Review code

```text
Review the code below for correctness, security, performance, and
maintainability. Identify concrete issues, explain their impact, and
suggest fixes. Do not rewrite the entire file unless necessary.

Code:
[Paste code]
```

## 5. Plan a project

```text
Help me plan [project]. First clarify the goal and constraints.
Then produce an MVP scope, milestones, technical choices, risks,
and a testing checklist. Distinguish must-have features from later ideas.
```

## 6. Summarize a document

```text
Summarize the document for [audience]. Include the main argument,
key facts, decisions, risks, and open questions. Do not add information
that is not present in the document. Mention uncertainty where needed.

Document:
[Paste or attach document]
```

## Prompting checklist

- State the task clearly.
- Provide relevant background and source material.
- Specify constraints and what Claude should avoid.
- Define the expected format and level of detail.
- Include examples when the desired output is subjective.
- Ask Claude to identify uncertainty instead of guessing.

## Official prompt resources

- [Anthropic prompt engineering guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Anthropic prompt library](https://docs.anthropic.com/en/prompt-library/library)
- [Interactive prompt engineering tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)