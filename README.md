# Codex CLI with Claude Skills Integration

This project demonstrates how to integrate Anthropic's Claude Skills with Codex CLI using a project-specific setup with local skills.

## Project Structure

```
codex-skills-project/
├── AGENTS.md              # Agent configuration for Codex
├── list-skills            # Enumerator script (executable)
├── README.md              # This file
└── skills/                # Local skills directory
    ├── frontend-design/
    │   └── SKILL.md
    ├── pdf/
    │   └── SKILL.md
    └── web-artifacts-builder/
        └── SKILL.md
```

## How It Works

### 1. Skills Discovery

The `list-skills` script enumerates all available skills by reading only the YAML frontmatter from each SKILL.md file:

```bash
./list-skills
```

Output:
```json
[
  {
    "name": "frontend-design",
    "description": "Create distinctive, production-grade frontend interfaces...",
    "path": "/home/ubuntu/codex-skills-project/skills/frontend-design/SKILL.md"
  },
  ...
]
```

### 2. Progressive Loading

- The enumerator keeps context efficient by loading only metadata
- Full skill documentation (SKILL.md body) is loaded on-demand when needed
- This prevents context bloat while maintaining discoverability

### 3. Agent Configuration

The `AGENTS.md` file instructs Codex how to:
1. Discover available skills using `./list-skills`
2. Remember the list of available skills
3. Load full skill documentation when a task matches a skill's purpose
4. Apply the skill's guidelines to complete the task

## Using the Skills

### Example: Frontend Design

If you ask Codex to "Create a beautiful landing page for my startup":

1. Codex recognizes this matches the `frontend-design` skill
2. It reads the full `skills/frontend-design/SKILL.md` file
3. It follows the skill's guidelines on:
   - Design thinking and aesthetic direction
   - Typography and color choices
   - Motion and spatial composition
   - Avoiding generic AI aesthetics
4. It creates a distinctive, production-grade interface

### Example: PDF Creation

If you ask Codex to "Create a PDF with a centered title":

1. Codex recognizes this matches the `pdf` skill
2. It reads the full `skills/pdf/SKILL.md` file
3. It uses appropriate Python libraries (reportlab, fpdf2, etc.)
4. It generates the PDF programmatically

### Example: Web Artifacts

If you ask Codex to "Build an interactive calculator":

1. Codex recognizes this matches the `web-artifacts-builder` skill
2. It reads the full `skills/web-artifacts-builder/SKILL.md` file
3. It creates a self-contained HTML/CSS/JavaScript application
4. It follows best practices for interactivity and UX

## Adding New Skills

To add a new skill to this project:

1. Create a new directory under `skills/`:
   ```bash
   mkdir skills/my-new-skill
   ```

2. Create a `SKILL.md` file with YAML frontmatter:
   ```markdown
   ---
   name: my-new-skill
   description: Clear description of what this skill does and when to use it
   ---

   # My New Skill

   [Add your instructions, guidelines, and examples here]
   ```

3. Run `./list-skills` to verify it's discovered:
   ```bash
   ./list-skills
   ```

## Key Features

✅ **Project-Specific**: Skills are local to this project, not global  
✅ **Progressive Discovery**: Skills are discovered lazily, not all at once  
✅ **Efficient Context**: Only relevant skill documentation is loaded  
✅ **No Lock-in**: Works with any agent that respects the Claude Skills format  
✅ **Easy Updates**: Add or modify skills without changing the enumerator  
✅ **Vendor-Agnostic**: The format is independent of any specific tool  

## Compatibility

This setup works with:
- **Codex CLI**: The primary use case
- **Other AI agents**: Any agent that can run scripts and read files
- **Anthropic's Claude Skills**: Can use skills from the official Anthropic repository

## Using Skills from Anthropic's Repository

You can copy skills directly from the [Anthropic skills repository](https://github.com/anthropics/skills):

```bash
# Clone a specific skill from Anthropic's repo
git clone https://github.com/anthropics/skills.git temp-skills
cp -r temp-skills/skills/frontend-design skills/
rm -rf temp-skills
```

The `list-skills` enumerator will automatically discover and catalog them.

## Environment Variables

You can override the skills directory using the `CODEX_SKILLS_DIR` environment variable:

```bash
CODEX_SKILLS_DIR=/path/to/other/skills ./list-skills
```

If not set, it defaults to the `skills/` directory in the current working directory.

## Technical Details

### The list-skills Script

The enumerator is a single Python script with inline dependencies:

- Uses `python-frontmatter` to parse YAML frontmatter
- Uses `pyyaml` for YAML handling
- Outputs minimal JSON with name, description, and path
- Runs via `uv` for portability

### SKILL.md Format

Each skill follows a simple format:

```markdown
---
name: skill-name
description: What this skill does and when to use it
allowed-tools: [optional list of tools]
---

# Skill Title

[Markdown instructions, guidelines, examples, and best practices]
```

The YAML frontmatter is required and must include `name` and `description`.

## Next Steps

1. **Test the setup**: Run `./list-skills` to verify skills are discovered
2. **Add more skills**: Copy skills from Anthropic's repository or create your own
3. **Configure Codex**: Point Codex to this project and use the AGENTS.md configuration
4. **Iterate**: Modify skills and AGENTS.md as needed for your workflow

## Resources

- [Anthropic Skills Repository](https://github.com/anthropics/skills)
- [Claude Skills Documentation](https://claude.ai/docs/skills)
- [Robert Glaser's Article on Claude Skills in Codex](https://www.robert-glaser.de/claude-skills-in-codex-cli/)

## License

This project setup is provided as-is. Individual skills may have their own licenses (see LICENSE.txt files in each skill directory).
