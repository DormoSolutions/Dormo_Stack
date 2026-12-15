# Dormo Stack

Choose one or more agent skills for your workstation or project.

| Skill | When to use it | Requires |
| --- | --- | --- |
| [`dormo-machine`](skills/dormo-machine/SKILL.md) | Check workstation resources, preserve Git authorship, handle credentials and reuse the managed browser. | [Machine setup](#machine-setup) |
| [`chrome-setup`](skills/chrome-setup/SKILL.md) | One-time workstation provisioning by the administrator. Remove after verification. | [Machine setup](#machine-setup) |
| [`dormo-web`](skills/dormo-web/SKILL.md) | Start every frontend task with Modern Web Guidance and build type-safe contracts from validation schemas. | [Two web skills](#web-setup) |
| [`dormo-data-science`](skills/dormo-data-science/SKILL.md) | Reproduce Python environments, check for updates and advisories, and migrate deprecated APIs. | [uv](#data-science-setup) |

## Choose your skills

In a terminal with Node.js and npm, run the [Skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add DormoSolutions/Dormo_Stack
```

Use the arrow keys to move, **Space** to select each skill and **Enter** to
confirm. Choose the agents and installation scope. Complete the setup below
for the skills you selected. The picker installs the Dormo instructions only.

When running through an agent or script, the CLI may skip the picker and
install everything. Use explicit names to limit the selection. For example,
to install just the machine and web skills for your user account, run

```sh
npx skills add DormoSolutions/Dormo_Stack -g --skill dormo-machine dormo-web
```

Use `-p` for a project or `-g` for all your projects. Use the same scope and
agent for the required skills. To preview the choices without installing,
run `npx skills add DormoSolutions/Dormo_Stack --list`.

### Machine setup

For a new computer, install the temporary setup skill and invoke
`$chrome-setup` in the employee's desktop session. If Node.js, npm or Git
is missing, install those prerequisites before using the Skills CLI.

```sh
npx skills add DormoSolutions/Dormo_Stack -g --skill chrome-setup
```

The setup agent installs Chrome, the [DevTools CLI](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/cli.md)
and two permanent skills, `dormo-machine` and `chrome-devtools-cli`. It
configures the desktop shortcut and CLI to share one persistent profile
on Linux, macOS or Windows. Profile names and paths stay local.

After testing, the administrator can remove just the setup skill.
Check that both permanent skills remain available.

```sh
npx skills remove chrome-setup -g
npx skills list -g
```

For routine instruction updates after changes land on the default branch,
employees run `npx skills update -g dormo-machine`. This refreshes the
skill without changing their browser configuration or reinstalling setup.

### Web setup

Install both required skills.

```sh
npx skills add GoogleChrome/modern-web-guidance --skill modern-web-guidance
npx skills add DormoSolutions/validation-driven-development --skill validation-driven-development
```

### Data science setup

[Install uv](https://docs.astral.sh/uv/getting-started/installation/) and
check `uv --version`. The skill uses [uv's lockfile workflow](https://docs.astral.sh/uv/concepts/projects/sync/)
and checks whether `uv audit` is available. It recommends a regular review
cadence. Installing a skill does not schedule jobs or update your projects.

## Make the rules apply consistently

For workstation-wide behavior, keep one standing instruction in the
agent's user-level `AGENTS.md` or equivalent. Remove older browser routing
instructions that conflict with the managed launcher.

```markdown
- At the start of every session, load and follow $dormo-machine.
```

Invoke other skills by name or add the relevant lines to the project's
`AGENTS.md`.

```markdown
- Use $dormo-web for web development. Always run $modern-web-guidance first
  on frontend tasks. Use $validation-driven-development before defining
  validation or data contracts.
- Use $dormo-data-science for Python data work and dependency reviews.
```
