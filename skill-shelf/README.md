# Skill shelf

Third-party skills, agents and commands kept in this repo but not loaded. Anything in
`.claude/skills`, `.claude/agents` or `.claude/commands` loads into every session on this repo,
so the big packs live here instead (moved 26 Dec 2026).

| Folder | Holds |
| --- | --- |
| `skills/` | 394 skills: ECC (314), CLI-Anything (71), mem0 (6), `vercel-react-native-skills`, `vercel-react-view-transitions`, `writing-guidelines` |
| `agents/` | ECC's 71 agents |
| `commands/` | ECC's 86 commands |

ECC's support files (scripts, hooks, rules) stay in `.claude/ecc/`, so ECC items still find
them once copied back. Nothing in `.claude/ecc/` loads on its own.

## Find one

The index is `plugins/oro-skills/skills/shelf/local.tsv` (type, name, description, path). The
`shelf` skill searches it along with the five indexed collections, so asking for a skill
that isn't loaded is enough. By hand:

```bash
grep -i "keyword" plugins/oro-skills/skills/shelf/local.tsv | cut -c1-200
```

## Use one

Copy it back for the session that needs it, then delete it afterwards unless you want to keep it:

```bash
cp -r skill-shelf/skills/tdd-workflow .claude/skills/
cp skill-shelf/agents/code-reviewer.md .claude/agents/
cp skill-shelf/commands/ecc-plan.md .claude/commands/
```

To keep one loaded for good, move it with `git mv` on a branch and open a PR. Licenses and
upstream commits are in `.claude/THIRD_PARTY_SKILLS.md`.
