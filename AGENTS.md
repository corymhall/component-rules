# AGENTS.md

Guidance for AI agents working with this repository.

## Repository Overview

Pulumi AWS best-practices skills for Claude Code and claude.ai. Provides rules and patterns for configuring AWS infrastructure with Pulumi TypeScript.

## Structure

```
skills/
  pulumi-aws/
    SKILL.md            # Entry point with domain index
    _template.md        # Template for new rules
    rds/                # RDS/Aurora rules
    s3/                 # S3 rules (planned)
    iam/                # IAM rules (planned)
```

## Adding a New Rule

1. Choose the appropriate domain directory (or create one)
2. Copy `_template.md` to `{domain}/{rule-name}.md`
3. Fill in the rule following the template structure
4. Update SKILL.md domain index if adding a new domain

## Rule Format

- First paragraph is the summary (no "Summary" header needed)
- Keep rules concise; Claude already knows AWS/Pulumi basics
- Include Pulumi TypeScript examples
- See `_template.md` for the full structure

### Tone: guidance over validation

Rules should help the agent make good choices, not just flag bad ones:

- **Do**: "How to configure X", "Choosing between A and B", decision tables
- **Don't**: "Error if...", "Warn if...", validation checklists

Frame rules as answers to "how do I do this correctly?" rather than "what mistakes should I catch?" If a user requests something unsupported, the rule should help the agent explain why and suggest alternatives.

## Adding a New Domain

1. Create directory: `skills/pulumi-aws/{domain}/`
2. Add entry to SKILL.md under "## Domains"
3. Add at least one rule file

## Best Practices for Context Efficiency

Skills are loaded on-demand — only the skill name and description are loaded at startup. The full `SKILL.md` loads into context only when the agent decides the skill is relevant. To minimize context usage:

- **Keep SKILL.md under 500 lines** — put detailed rules in domain subdirectories
- **Write specific descriptions** — helps the agent know exactly when to activate the skill
- **Use progressive disclosure** — SKILL.md references domain files that get read only when needed
- **File references work one level deep** — link directly from SKILL.md to rule files
- **Don't explain basics** — Claude knows what AWS, Pulumi, S3, IAM, etc. are

## Installation

**Claude Code (local):**
```bash
cp -r skills/pulumi-aws ~/.claude/skills/
```

**Claude Code (project):**
```bash
cp -r skills/pulumi-aws .claude/skills/
```

**claude.ai:**
Add SKILL.md and relevant domain files to project knowledge.
