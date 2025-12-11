# Contributing

Contributions are welcome! Here's how to contribute to this project.

## Adding New Skills

### 1. Create a Skill Directory

```bash
mkdir -p skills/your-skill-name
```

### 2. Create SKILL.md

Create a `SKILL.md` file with proper YAML frontmatter:

```markdown
---
name: your-skill-name
description: Clear, concise description of what this skill does and when to use it
allowed-tools: [optional, list, of, tools]
---

# Your Skill Name

## Overview

Detailed explanation of the skill's purpose and capabilities.

## When to Use This Skill

Describe the scenarios where this skill is most useful.

## Guidelines

- Guideline 1
- Guideline 2
- Guideline 3

## Examples

Example usage and patterns.

## Best Practices

Best practices for using this skill effectively.
```

### 3. Verify Your Skill

```bash
./list-skills
```

Your skill should appear in the output.

### 4. Submit a Pull Request

- Fork this repository
- Create a feature branch: `git checkout -b add-skill-name`
- Add your skill directory and files
- Commit: `git commit -am 'Add skill-name skill'`
- Push: `git push origin add-skill-name`
- Open a Pull Request

## Guidelines for Skills

### SKILL.md Requirements

- Must have valid YAML frontmatter with `name` and `description`
- `name` should be lowercase with hyphens (e.g., `my-skill`)
- `description` should be clear and concise (1-2 sentences)
- Markdown content should be well-organized with clear sections
- Include examples and best practices

### Skill Quality Standards

- Skills should be self-contained and focused on a specific task
- Include clear guidelines and best practices
- Provide examples of when and how to use the skill
- Avoid generic or overly broad skill definitions
- Test your skill to ensure it works as intended

### Documentation

- Clear, professional writing
- Well-organized sections
- Practical examples
- Best practices and guidelines
- Links to relevant resources

## Improving Existing Skills

If you find a skill that could be improved:

1. Fork the repository
2. Create a branch: `git checkout -b improve-skill-name`
3. Make your improvements
4. Test with `./list-skills`
5. Submit a Pull Request with a clear description of changes

## Reporting Issues

Found a problem? Please open an issue with:

- Clear description of the issue
- Steps to reproduce (if applicable)
- Expected vs. actual behavior
- Your environment (OS, Python version, etc.)

## Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Help others learn and improve
- Focus on the work, not the person

## Questions?

Feel free to open an issue or discussion if you have questions about contributing.

Thank you for helping improve this project!
