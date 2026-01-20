# Claude Code Skills Collection

A curated collection of custom skills for [Claude Code](https://claude.com/claude-code), ready to share with friends and colleagues.

## What are Skills?

Skills are specialized instructions that extend Claude Code's capabilities for specific tasks. They're activated using the `/skill-name` command and provide Claude with context-specific guidance on how to handle particular workflows.

## Available Skills

### ralph-wiggum-optimizer
Convert user prompts into optimized Ralph Wiggum loop prompts for Claude Code. Helps structure tasks for iterative AI development with clear completion criteria and self-correction patterns.

**Usage**: `/ralph-wiggum-optimizer`

## Installation

### Option 1: Clone and Link (Recommended)

```bash
# Clone this repository
git clone https://github.com/yourusername/claude-skillz.git

# Link individual skills to your Claude Code skills directory
# On macOS/Linux:
ln -s "$(pwd)/claude-skillz/skills/ralph-wiggum-optimizer" ~/Library/Application\ Support/Claude/skills/
```

### Option 2: Manual Copy

1. Navigate to your Claude Code skills directory:
   - macOS: `~/Library/Application Support/Claude/skills/`
   - Linux: `~/.config/Claude/skills/`
   - Windows: `%APPDATA%\Claude\skills\`

2. Copy the skill directories from `skills/` into your Claude skills directory

3. Restart Claude Code or reload skills

## Adding New Skills

### Step 1: Create the Skill Directory

Create a new directory under `skills/` with your skill name:

```bash
cd skills
mkdir my-awesome-skill
cd my-awesome-skill
```

### Step 2: Create SKILL.md

Every skill needs a `SKILL.md` file with frontmatter metadata and instructions:

```markdown
---
name: my-awesome-skill
description: Brief description of what your skill does and when to use it. Include trigger phrases that Claude should recognize.
---

# Skill Title

Your skill instructions go here. Be clear and specific about:
- What the skill does
- When to use it
- Step-by-step workflows
- Expected outputs
- Examples

## Key Principles

List important guidelines...

## Usage Examples

Show concrete examples...
```

### Step 3: Frontmatter Guidelines

The frontmatter (between `---` markers) is crucial:

- **name**: Must match the directory name (kebab-case)
- **description**: Should include:
  - What the skill does
  - When to use it
  - Trigger phrases (e.g., "Use when user says 'optimize this'")
  - Key capabilities

### Step 4: Test Your Skill

1. Link or copy your skill to Claude's skills directory
2. Reload Claude Code
3. Test by invoking `/my-awesome-skill`
4. Iterate on the instructions based on results

### Step 5: Share Back

Once your skill works well:

1. Commit to your fork
2. Submit a pull request to share with others
3. Include examples of the skill in action

## Skill Structure

```
skills/
├── skill-name/
│   └── SKILL.md          # Required: Skill definition and instructions
└── another-skill/
    ├── SKILL.md          # Required
    └── examples/         # Optional: Supporting files
        └── template.txt
```

## Best Practices

1. **Clear Triggers**: Include specific phrases that should activate your skill
2. **Concrete Examples**: Show before/after transformations
3. **Step-by-Step**: Break complex workflows into numbered steps
4. **Success Criteria**: Define what "done" looks like
5. **Escape Hatches**: Include guidance for when things go wrong
6. **Test Thoroughly**: Verify your skill works across different scenarios

## Skill Ideas

Some ideas for skills you could create:

- Code review checklist
- API documentation generator
- Test case generator for specific frameworks
- Commit message formatter
- Database migration helper
- Performance optimization guide
- Security audit checklist
- Architecture decision record (ADR) creator

## Contributing

1. Fork this repository
2. Create your skill in the `skills/` directory
3. Test it thoroughly
4. Submit a pull request with:
   - Skill name and description
   - Use cases and examples
   - Any special requirements

## License

This collection is shared freely. Individual skills may have their own licenses.

## Resources

- [Claude Code Documentation](https://docs.anthropic.com/claude-code)
- [Skill Development Guide](https://docs.anthropic.com/claude-code/skills)
