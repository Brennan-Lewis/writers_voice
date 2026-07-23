# Contributing

Contributions that make the package clearer, more portable, or more useful are welcome.

## Good contribution areas

- Improve editing heuristics without turning them into authorship claims.
- Add or correct installation guidance for Agent Skills-compatible platforms.
- Improve the generic business-casual voice.
- Contribute a new generic voice skill that other people can adapt.
- Add small, reproducible examples that demonstrate a specific improvement.

Do not contribute private writing samples, proprietary material, secrets, personal data, or text you do not have permission to publish under the MIT License.

## Skill requirements

- Use lowercase letters, numbers, and hyphens for skill and folder names.
- Keep each `SKILL.md` focused and under 500 lines.
- Include only `name` and `description` in portable YAML frontmatter.
- State what the skill does and when it should trigger in `description`.
- Write instructions in imperative form.
- Put detailed supporting material in `references/` and link it directly from `SKILL.md`.
- Preserve meaning, facts, citations, commitments, uncertainty, and authorship boundaries.
- Do not claim to detect authorship or guarantee that text can evade an AI detector.
- Preserve third-party licenses and attribution.

## Pull requests

1. Fork the repository and create a focused branch.
2. Make one coherent change.
3. Validate every changed skill with an Agent Skills validator.
4. Check that examples contain no private or proprietary information.
5. Explain what changed, why it helps, and how you tested it in the pull request.

By contributing, you agree that your contribution may be distributed under this repository's MIT License.
