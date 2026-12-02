# Decisions

## 2026-09-30: Plugin wrapper for directory submission; release zip layout frozen

**Decision.** This repository is also a Claude plugin. The manifest sits at `.claude-plugin/plugin.json` and the skill lives at `skills/wp-security-audit/`. The wrapper exists so the skill can be submitted to Anthropic's plugin directory, which doesn't accept standalone skills. The skill's content didn't change, apart from one added instruction: confirm the user owns or is authorized to audit the site before any check.

**Constraint.** The layout inside the GitHub release zip (`wp-security-audit.zip`) must never change. The public install command on macronimous.com downloads that file and unzips it straight into `~/.claude/skills/`, and the skill's README tells users to upload the same zip to Claude. Both depend on this exact layout:

```
wp-security-audit/
  SKILL.md
  README.md
  references/
  assets/
```

Build release zips with the `git archive` command in CONTRIBUTING.md, which assembles that layout from `skills/wp-security-audit/`. Don't zip the folder any other way.

**Consequence.** There are two READMEs. The root `README.md` is the plugin directory's listing text, so it has to name every external service the skill contacts and what it sends. `skills/wp-security-audit/README.md` is the first-time-user walkthrough that ships inside the zip. If the skill ever starts contacting a new service, update the table in the root README in the same change.

## 2026-10-06: Icon inside .claude-plugin/; contributor rules moved to .claude/ (the .claude/ part is superseded, see 2026-12-02)

**Decision.** The directory icon (a 1024x1024 image of the shield mark from the tool page) lives inside `.claude-plugin/`. This relaxes the earlier rule that only the manifest goes inside `.claude-plugin/`, because that path is the portal's default and passes strict validation with no warnings. The contributor rules file moved from `CLAUDE.md` at the root to `.claude/CLAUDE.md`: the validator warns about a root CLAUDE.md in a plugin, and Claude Code still reads it from `.claude/`.

**Rule that follows.** Don't write out the file path of an image (icon, logo) in docs or notes. The directory's scanner treats any text that names an image file as something that might run it, and adds a review finding. Name an image's path only where the skill genuinely needs it, as SKILL.md does for the report logo.

## 2026-12-02: No environment-variable lookalikes in skill text

**Decision.** The directory's automatic check refused v1.2.0 because a grep pattern named the PHP server-variables array with a wildcard key. Read beside the skill's SSH use, the check took it as a plugin reading the installer's credentials and sending them off the machine. It wasn't, but the check can't tell a search pattern from code. The pattern now matches the header key instead, with identical results.

**Rule that follows.** In SKILL.md and references, don't write PHP superglobals that carry environment values, or shell lookups of environment variables, as literal code. Match on the key or value being hunted instead, and test that the new pattern finds the same files.

## 2026-12-02: The plugin ships only allowed file types

**Decision.** The directory refused v1.2.1 because unverified organizations may ship only Markdown, text, JSON, YAML, and images. The build script and the `.claude/` rules file were removed. Release zips are now built with the one-line `git archive` command in CONTRIBUTING.md, which produces the same zip. Contributor rules live in CONTRIBUTING.md; the maintainer's own working rules for Claude Code moved to his private notes, which aren't committed.

**Rule that follows.** Check every new file's type against that list before committing it. If the repository ever needs scripts or Claude Code config again, move the plugin into a subfolder and submit that folder instead.
