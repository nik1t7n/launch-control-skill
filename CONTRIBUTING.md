# contributing

keep the skill small and practical.

## guidelines

- put core instructions in `SKILL.md`.
- add `references/` only when the content is too long for `SKILL.md`.
- do not add scripts unless a repeated command needs deterministic execution.
- prefer concrete shipping workflow over agent-framework theory.
- keep frontmatter limited to `name` and `description`.

## checks

before opening a pr:

```bash
test -f SKILL.md
npx -y skills add . --skill launch-control --list
```
