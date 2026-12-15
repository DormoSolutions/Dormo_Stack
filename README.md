# Dormo Stack

Choose one or more agent skills for your workstation or project.

| Skill | When to use it | Requires |
| --- | --- | --- |
| [`dormo-machine`](skills/dormo-machine/SKILL.md) | Plan parallel work, preserve Git authorship, handle credentials and choose an approved Chrome session. | [Chrome DevTools CLI](#machine-setup) |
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

Install the browser skill and, if missing, the CLI executable.

```sh
npx skills add ChromeDevTools/chrome-devtools-mcp --skill chrome-devtools-cli
npm install --global chrome-devtools-mcp@latest
```

The machine skill includes the workstation rules for Linux, Windows and
macOS. No separate machine instructions file is required. Follow the
[connection steps](skills/dormo-machine/SKILL.md#connect-to-chrome)
to select and verify the approved session. Keep browser
configuration local and follow [Chrome's guidance on dedicated debugging profiles](https://developer.chrome.com/blog/remote-debugging-port).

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

Invoke a skill by name, for example `$dormo-data-science`. For standing
instructions, add the relevant lines to your project's `AGENTS.md` so the
agent knows which skills to load even when a prompt omits their names.

```markdown
- Before each task, use $dormo-machine.
  For browser work, use only $chrome-devtools-cli.
- Use $dormo-web for web development. Always run $modern-web-guidance first
  on frontend tasks. Use $validation-driven-development before defining
  validation or data contracts.
- Use $dormo-data-science for Python data work and dependency reviews.
```
