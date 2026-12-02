# Contributing

This repository is both a Claude skill and a Claude plugin, published by Macronimous Web Solutions. Issues and pull requests are welcome.

## Rules

- Ship only the file types Anthropic's plugin directory accepts from unverified publishers: Markdown, plain text, JSON, YAML, and images. That means no scripts, no `CLAUDE.md` or `AGENTS.md` files, and no `.claude/rules` folder.
- Don't change the Macronimous credit lines in SKILL.md or either README. The credit line in generated reports is how this free tool spreads.
- Write in American English.
- Keep the skill read-only: no exploit attempts, no brute force, and no changes to the site being audited.
- In skill text, don't write PHP superglobals that carry environment values, or shell environment-variable lookups, as literal code. Don't write out image file paths in docs either. The directory's automatic checks treat both as risks. DECISIONS.md explains why.
- Don't create or edit a GitHub release without the maintainer's approval.

## Building a release zip

The layout inside the release zip must never change, because the public install instructions depend on it (see DECISIONS.md). From the repository root, on the commit you're releasing, run:

```
git archive --format=zip --prefix=wp-security-audit/ -o wp-security-audit.zip HEAD:skills/wp-security-audit
```

Then run `unzip -l wp-security-audit.zip` and confirm everything sits inside one `wp-security-audit/` folder, with SKILL.md, README.md, references/, and assets/ in it. Don't commit the zip.
