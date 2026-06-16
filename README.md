# launch control

launch control is a tiny agent loop for shipping real code from a plan.

it keeps the executor agent in a simple loop: plan, block, pr, reviewer, real validation, merge, repeat.

the point is not to build a giant harness. the point is to stop drift. write the plan once, treat it as the contract, then make every implementation block prove itself before it lands.

## why this exists

everyone is talking about agent loops now. useful, but also weirdly intimidating: it can feel like you need a whole multi-agent platform before you can do serious work.

launch control is the smaller version that worked for me in a real build:

- one written plan as the source of truth
- one executor agent doing the work
- one independent reviewer checking each pr
- real tests and real integrations as evidence
- merge only after the block proves itself

minimal enough to use today. strict enough to keep the agent in the lane.

## install

install everywhere the `skills` cli can target:

```bash
npx -y skills add nik1t7n/launch-control-skill --all
```

install only for common coding agents:

```bash
npx -y skills add nik1t7n/launch-control-skill \
  -a codex \
  -a claude-code \
  -a gemini-cli \
  -a antigravity \
  -a opencode \
  -a cursor \
  -y
```

install for one agent:

```bash
npx -y skills add nik1t7n/launch-control-skill -a codex -y
```

the repository is a root skill bundle, so no subpath is required.

## use

ask your agent to use `launch-control` when you are:

- implementing from a spec or product plan
- turning a large task into pr-sized blocks
- worried about agent drift
- using subagents as reviewers
- enforcing real validation before merge
- trying to ship without building a heavy custom harness

example:

```text
use $launch-control to implement this backend plan.
create one pr per logical block, send each pr to a reviewer, and do not merge until the reviewer approves.
```

## how it works

launch control gives the agent a small operating system:

1. write or load the plan
2. extract acceptance criteria and stop conditions
3. implement one logical block
4. open a pr with real validation evidence
5. send the pr to an independent reviewer
6. fix only what the reviewer rejects
7. merge, return to main, continue
8. run a final completion audit before calling the project done

## structure

```text
.
├── SKILL.md
└── agents/openai.yaml
```

no scripts or assets are included because this skill is a compact workflow, not an automation package.

## compatibility

the skill uses the open `SKILL.md` format and is installable through the `skills` cli.

tested targets:

- codex: `codex`
- claude code: `claude-code`
- gemini cli: `gemini-cli`
- antigravity: `antigravity`
- opencode: `opencode`
- cursor: `cursor`
- universal agent directory: `.agents/skills`

## license

mit
