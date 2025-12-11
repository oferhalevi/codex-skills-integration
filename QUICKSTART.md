# Quick Start Guide

Get up and running with Codex CLI and Claude Skills in 5 minutes.

## 1. Verify the Setup

Check that everything is in place:

```bash
cd /home/ubuntu/codex-skills-project
ls -la
```

You should see:
- `AGENTS.md` - Agent configuration
- `list-skills` - Enumerator script (executable)
- `skills/` - Directory with skill definitions
- `README.md` - Full documentation

## 2. Discover Available Skills

Run the enumerator to see all available skills:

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
  {
    "name": "pdf",
    "description": "Comprehensive PDF manipulation toolkit...",
    "path": "/home/ubuntu/codex-skills-project/skills/pdf/SKILL.md"
  },
  {
    "name": "web-artifacts-builder",
    "description": "Build interactive web applications...",
    "path": "/home/ubuntu/codex-skills-project/skills/web-artifacts-builder/SKILL.md"
  }
]
```

## 3. Examine a Skill

Read the full documentation for a skill:

```bash
cat skills/frontend-design/SKILL.md
```

This shows:
- Skill metadata (name, description)
- Detailed instructions and guidelines
- Best practices and examples
- When and how to use the skill

## 4. Add a New Skill

Create a new skill directory:

```bash
mkdir -p skills/my-skill
```

Create a `SKILL.md` file:

```bash
cat > skills/my-skill/SKILL.md << 'EOF'
---
name: my-skill
description: Brief description of what this skill does
---

# My Skill

Detailed instructions and guidelines go here.
EOF
```

Verify it's discovered:

```bash
./list-skills
```

## 5. Use with Codex

In your Codex CLI configuration or when starting a session, include the AGENTS.md file:

```bash
# Point Codex to this project's AGENTS.md
# The exact method depends on your Codex setup
```

Then tell Codex to use skills:

```
"Create a beautiful landing page for my startup"
```

Codex will:
1. Run `./list-skills` to see available skills
2. Recognize this matches `frontend-design`
3. Read `skills/frontend-design/SKILL.md`
4. Follow the skill's guidelines to create a distinctive design

## Common Tasks

### List all skills
```bash
./list-skills
```

### View a specific skill
```bash
cat skills/pdf/SKILL.md
```

### Add a skill from Anthropic's repository
```bash
# Download from GitHub
git clone https://github.com/anthropics/skills.git temp
cp -r temp/skills/algorithmic-art skills/
rm -rf temp

# Verify it's discovered
./list-skills
```

### Test the enumerator with a custom skills directory
```bash
CODEX_SKILLS_DIR=/path/to/other/skills ./list-skills
```

## Understanding the Flow

```
┌─────────────────────────────────────────────────────────────┐
│ User asks Codex to do something                             │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ Codex runs: ./list-skills                                   │
│ Gets: JSON array of skill metadata                          │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ Codex checks if request matches a skill                     │
│ If yes: Read full SKILL.md for that skill                   │
│ If no: Use standard capabilities                            │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ Codex follows the skill's guidelines                        │
│ Completes the task with enhanced capabilities              │
└─────────────────────────────────────────────────────────────┘
```

## Troubleshooting

### `./list-skills` command not found
Make sure the script is executable:
```bash
chmod +x list-skills
```

### No skills are discovered
Check that:
1. Skills are in the `skills/` directory
2. Each skill has a `SKILL.md` file
3. The SKILL.md has proper YAML frontmatter with `name` and `description`

Example of proper frontmatter:
```yaml
---
name: skill-name
description: What this skill does
---
```

### Python dependencies not found
The `list-skills` script uses `uv` to manage dependencies. Make sure `uv` is installed:
```bash
which uv
```

If not installed, install it:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Next Steps

1. Read the full [README.md](README.md) for comprehensive documentation
2. Explore skills in the [Anthropic repository](https://github.com/anthropics/skills)
3. Create custom skills tailored to your workflow
4. Integrate with your Codex CLI setup

## Key Concepts

- **Skills**: Self-contained directories with a SKILL.md file
- **SKILL.md**: Markdown file with YAML frontmatter and instructions
- **list-skills**: Enumerator that discovers skills by reading metadata only
- **Progressive Loading**: Full skill content loaded on-demand
- **AGENTS.md**: Configuration that tells Codex how to use skills

## More Information

- Full documentation: [README.md](README.md)
- Anthropic Skills: https://github.com/anthropics/skills
- Original article: https://www.robert-glaser.de/claude-skills-in-codex-cli/
