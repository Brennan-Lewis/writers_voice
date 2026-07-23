# Writer's Voice

Portable, open-source Agent Skills for turning AI-assisted drafts into writing that sounds more like you.

AI can make a first draft faster, but its default language and sentence patterns can flatten the writer's voice. This package makes the final editing pass repeatable:

1. `humanize-writing` removes formulaic AI-writing patterns while preserving meaning, facts, and attribution.
2. `default-business-casual` applies a direct, practical, gender-neutral professional voice.
3. `default-business-casual-pipeline` runs those skills in that order and verifies the result against the source.

The included voice works out of the box. It is also designed to be copied and adapted into a voice skill based on your own writing.

## Quick start

Install all three directories under `skills/`, then ask your agent:

> Use default-business-casual-pipeline to revise this draft. Preserve the facts and intent, remove generic AI-writing patterns, and apply the default business-casual voice.

Provide the draft, intended audience, desired outcome, and anything that must remain unchanged.

## Make the voice your own

`default-business-casual` is a useful starting point, not a universal definition of good writing.

To create a personal voice:

1. Copy `skills/default-business-casual/` to a new hyphenated folder such as `skills/your-writing-voice/`.
2. Change the `name` and `description` in `SKILL.md`.
3. Replace the generic voice rules with patterns from writing you actually like: sentence rhythm, vocabulary, paragraph shape, directness, transitions, and recurring edits.
4. Remove private names, facts, and accidental verbal tics from any examples.
5. Update the pipeline's required skill and second-stage instructions to point to the new voice.
6. Validate both skills with your agent platform's Agent Skills validator.

The most useful input is often the difference between an agent's draft and the version you edited yourself. Repeated changes reveal more about your voice than a list of adjectives.

## Package layout

```text
skills/
├── humanize-writing/
├── default-business-casual/
└── default-business-casual-pipeline/
adapters/
└── chatgpt-instructions.md
package.yaml
```

Each skill follows the Agent Skills convention: a directory containing a `SKILL.md` with `name` and `description` frontmatter. The package contains no executable code, network calls, environment variables, or credentials.

## Install by platform

### Codex

Copy or link each directory under `skills/` into `~/.codex/skills/`.

### Claude Code

Copy or link each directory under `skills/` into `~/.claude/skills/` for personal use or `.claude/skills/` for one project.

For claude.ai or the Claude API, zip and upload each skill directory using the product's custom-skill flow.

### Hermes

Add this repository as a skills tap, or copy the skill directories into a user skills category.

### OpenClaw

Copy the skill directories into `~/.openclaw/skills/` or a workspace skills directory.

### ChatGPT

Add the component `SKILL.md` files as knowledge in a Project or custom GPT, then paste [adapters/chatgpt-instructions.md](adapters/chatgpt-instructions.md) into its instructions.

## Project boundaries

- Treat AI-writing patterns as editing heuristics, not proof of authorship.
- Never promise that a rewrite is human-authored, undetectable, or able to pass an AI detector.
- Preserve facts, citations, commitments, uncertainty, and authorship boundaries.
- Do not invent personal experiences or opinions to make a draft seem more human.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the skill requirements and pull-request checklist.

Useful contributions include better editing heuristics, portable platform adapters, clearer documentation, and new generic voice skills that others can adapt.

## License and attribution

The package's original material is available under the [MIT License](LICENSE).

`humanize-writing` is adapted from Siqi Chen's MIT-licensed `blader/humanizer` project and later Hermes/Codex adaptations. The original license is preserved in that skill's directory.

## Platform references

- [Claude Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [Claude Code skills](https://code.claude.com/docs/en/slash-commands)
- [Hermes skills guide](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/guides/work-with-skills.md)
- [OpenClaw skills guide](https://github.com/openclaw/openclaw/blob/main/docs/tools/skills.md)
- [GPTs in ChatGPT](https://help.openai.com/en/articles/8554407-gpts-in-chatgpt)
- [Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)
