# Pulumi AWS Skills

Skills for AI coding agents that provide best practices for AWS infrastructure with Pulumi TypeScript.

## Skills

### pulumi-aws

AWS infrastructure patterns and constraints for Pulumi TypeScript. Covers:

- **RDS** - Aurora Serverless v2 capacity, engine support, promotion tiers, mixed provisioned/serverless clusters
- **S3** - Encryption, versioning, lifecycle rules *(coming soon)*
- **IAM** - Least privilege, trust policies, policy boundaries *(coming soon)*

The skill activates when writing Pulumi code for AWS resources, helping you avoid common misconfigurations and follow AWS best practices.

## Installation

**Claude Code (user-level):**
```bash
cp -r skills/pulumi-aws ~/.claude/skills/
```

**Claude Code (project-level):**
```bash
cp -r skills/pulumi-aws .claude/skills/
```

**claude.ai:**
Add `skills/pulumi-aws/SKILL.md` and relevant domain files to project knowledge.

## Usage

Once installed, the skill activates automatically when you're working with AWS resources in Pulumi. You can also invoke it directly:

```
/pulumi-aws
```

## Contributing

See [AGENTS.md](AGENTS.md) for guidance on adding new rules or domains.

## License

MIT
