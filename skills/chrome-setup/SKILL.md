---
name: chrome-setup
description: One-time administrator setup for a new employee workstation. Install the permanent skills and Chrome DevTools CLI, create a dedicated browser profile and desktop launcher, handle user sign-in and Sync, and verify the handoff to dormo-machine.
---

# Chrome Setup

Provision one visible, persistent browser for authorized work. Perform
the installation and checks when asked to set up a machine. The owner
will remove this skill afterward. Keep all runtime files, launchers and
instructions independent of this skill and its checkout.

## Install the permanent tools

1. Confirm the intended employee and agent clients. Work in the employee's
   interactive desktop and home directory. Elevate only the specific
   system installs that need it. If running as a different user, pause
   before making per-user changes. Explain that the agent can act in
   accounts signed in to the dedicated profile.
2. Check for stable Google Chrome, Git, a supported Node.js LTS release,
   npm and npx. Install missing prerequisites from approved official
   packages using the platform's package manager or installer. Confirm
   the installed versions and CLI compatibility. Preserve working
   installations and existing managed launchers.
3. Install the following two permanent skills globally for the employee
   if absent. Use the repository sources so future updates work. Select
   only their agent clients, using explicit `--agent` targets for
   noninteractive installs. Use the Skills CLI's default linking mode.

   ```sh
   npx skills add DormoSolutions/Dormo_Stack -g --skill dormo-machine
   npx skills add ChromeDevTools/chrome-devtools-mcp -g --skill chrome-devtools-cli
   npx skills list -g
   ```

4. Verify both skills are visible to each intended client. If the
   `chrome-devtools` executable is missing, install it with
   `npm install --global chrome-devtools-mcp@latest`. Ensure the employee's
   agent shell and desktop launcher can resolve the installed executable.
   Check `chrome-devtools --version` and `chrome-devtools start --help`.
   If access or installation fails, report the blocker before proceeding.

## Identify the intended profile

1. Resolve the trusted `chrome-devtools` command and inspect its local
   configuration and any designated desktop launcher. Check `chrome-devtools status`
   before making changes. Do not run `list_pages` against an unconfigured
   CLI, since it may launch an isolated browser.
2. If Chrome is already open, have the user confirm the intended window.
   In that window, `chrome://version` shows **Profile Path**. Its parent
   is the user data directory. Its final component is the profile
   directory, which can differ from the visible profile name. Preserve
   both values. If there are multiple candidates or the paths disagree,
   ask which one to use before proceeding.
3. For a new setup, use the user's chosen name or an unused local name.
   Create a dedicated, user-private data directory outside Chrome's everyday
   data directory. Launch installed Chrome normally with
   `--user-data-dir="<absolute directory>"` to initialize it, then record
   the actual profile directory component. Offer the manual sign-in
   handoff below before the first managed launch. Save work and
   exit this profile normally before starting the CLI. Do not copy a
   personal profile, cookies or credentials. Save the previous launcher
   and settings for rollback, keeping all machine-specific details local.

## Configure one launcher

Use the installed [Chrome DevTools CLI](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/cli.md).
Check the installed version's help for supported options. Configure its
per-user defaults or a trusted launcher on the user's PATH so ordinary
`chrome-devtools` calls always select the same dedicated session, including
after a reboot. The agent and graphical launcher must resolve the same
executable, user configuration and daemon session. If a session ID is
needed, keep it stable and private to that user.

Find the installed CLI's per-user configuration location and precedence
from its documentation or configuration loader. Back up existing settings.
Merge the example below, replacing both placeholders with the verified
values and escaping paths as JSON. Preserve unrelated settings. Include
the Sync exception only where permitted. If this version cannot load
persistent defaults, install a user-local launcher that supplies the
equivalent settings on every cold start. Keep it outside the skills
directory and point it at the actual CLI executable to avoid recursion.

```json
{
  "headless": false,
  "isolated": false,
  "userDataDir": "<absolute dedicated user data directory>",
  "chromeArg": ["--profile-directory=<profile directory component>", "--restore-last-session"],
  "ignoreDefaultChromeArg": ["--disable-sync"]
}
```

Use the CLI's managed launch mode with a [private debugging pipe](https://developer.chrome.com/blog/remote-debugging-port).
Remove conflicting attach settings from this configuration. Attaching to
an independently launched browser with `--autoConnect` can prompt for
approval on each connection. Do not expose a listening debugging port.
Keep Chrome's automation indicator and security checks intact.

Create a desktop shortcut or equivalent application entry with the
employee's chosen label. Point it at the managed launcher. Focus the existing
window if running, otherwise run `chrome-devtools list_pages` through
the configured command. Never run a second Chrome process against a busy
directory. If an established profile goes missing, stop before creating
an empty replacement. A one-time `start` command alone does not configure
future launches.

## Hand sign-in and Sync to the user

[Website sign-in and Chrome sign-in are separate](https://support.google.com/chrome/answer/185277).
Sync is a user preference and may also be governed by organization policy.
[Google may reject automated sign-in](https://support.google.com/accounts/answer/7675428).
For first-time setup, offer a normal user-led sign-in before starting the
daemon. For an existing managed profile, temporarily pause automation as
follows. Leave the user's Sync preference alone.

1. Confirm the user wants the agent to resume access to this dedicated
   work profile afterward. Ask them to save unfinished work and obtain
   permission to close the managed window. Wait for other tasks to finish.
2. Pause automatic relaunch for this session. Stop only the designated
   daemon through its configured controller
   (`chrome-devtools stop` when supported). This can close its browser.
   Wait for the profile to be released and avoid CLI browser calls
   during the handoff.
3. Open installed Chrome normally with the same user data directory and
   profile directory. Use the local launcher mechanism with only the
   verified `--user-data-dir` and `--profile-directory` arguments for this
   temporary launch. Keep the agent disconnected. Let the user complete
   permitted sign-in, verification and any desired Sync choices privately.
   Never ask for credentials, export session data or bypass a provider's
   restrictions. If access is denied, stop and use a supported workflow.
4. After the user confirms completion, have them exit that profile normally.
   Wait for it to close. Restore the managed launcher and any paused
   startup settings. Run `chrome-devtools list_pages` to resume control.
   If interrupted, leave the manual session with the user and explain
   what remains paused. Never force-close it.

Check the **effective** launch arguments for `--disable-sync`. Some
automation libraries add it by default. The example above excludes that
default. If the launcher explicitly adds the flag, remove it when policy
permits. This removes a launch restriction. It does not enable Sync,
guarantee authentication or override account policy.

## Verify the handoff

- Open a fresh employee shell outside the setup checkout. Load
  `$dormo-machine` and follow its browser discovery steps using only
  permanent tools. Check that the effective CLI settings persist without
  temporary environment variables or an interactive shell alias.
- Open the desktop launcher and create a harmless test tab. Confirm
  `chrome-devtools list_pages` sees it. Verify interaction in that tab
  and close only the test tab. Keep unrelated page details private.
- With permission for a fresh launch, test the reverse order. Start via
  the CLI, then use the desktop launcher. Confirm one browser owns the
  intended directory, the same tabs remain and no debugging port is open.
- Ask the user to check their work site and Chrome Sync separately. Report
  which checks passed, including a reboot test only if actually performed.
  If the wrong profile opens, stop, preserve both directories and restore
  the saved launcher settings before retrying.
- Report the installed versions, skill visibility and test results to
  the owner. Flag any missing standing instruction to load `$dormo-machine`
  at session start. The team maintains that single line separately.
  Once verified, the owner can run `npx skills remove chrome-setup -g` in
  the account where it was installed. Do not remove the permanent skills
  or include this setup skill in employee startup instructions.
