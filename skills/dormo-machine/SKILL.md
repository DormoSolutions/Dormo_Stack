---
name: dormo-machine
description: Use at session start and before workstation tasks to check resources, preserve Git authorship, handle project credentials and reuse the approved persistent Chrome session for browser actions, testing, screenshots and debugging.
---

# Dormo Machine

## Size work to the machine

At session startup, use the operating system's read-only resource monitors
to check CPU load, available memory, free disk space, uptime and current
workload. Start with one heavy job and keep watchers to a minimum. Increase
parallelism only when there is headroom. Delegate only when explicitly
requested by the user or applicable instructions.

## Preserve Git authorship

Use the configured Git user's identity for authorized commits and pushes.
Never add the agent as an author or co-author. Mention the agent only in
dedicated agent notes if the repository maintains them.

## Handle project credentials

When a task needs credentials, list the repository's `.env*` filenames
without displaying their contents. Look for the appropriate local or
developer-specific file and confirm the target account and environment.
Use the project's usual secret loader to supply only the credentials needed
for authorized tests, tools, deployment monitoring, log inspection or
questions about a deployed environment. Never print or commit secret values,
include them in reports, or send them to unrelated services.

## Connect to Chrome

For browser actions, use `$chrome-devtools-cli` with the workstation's
provisioned `chrome-devtools` command. The launcher selects the current
user's dedicated profile and daemon. The daemon owns the private Chrome
pipe. Profile names, paths and session IDs stay local.

1. Resolve `chrome-devtools` in the current user's shell. Check that it
   resolves to the trusted workstation launcher or a CLI with a persistent
   user configuration. Inspect only the relevant launcher settings if
   necessary. A package on PATH alone is insufficient. An unconfigured
   CLI can create a temporary browser on the first tool call.
2. Run `chrome-devtools status` through that command. Check its reported
   state, since a stopped daemon can still return a successful exit code.
   If the running session conflicts with the configured target, stop.
3. Run `chrome-devtools list_pages` through the same command. This reuses
   the daemon or starts the configured browser on demand. Keep using the
   same controller for the whole task. Never issue `start` to test a
   running session because it can restart the daemon.
4. If the controller is missing, ambiguous, unconfigured or fails, stop
   browser work and report the failed check to the workstation owner.
   Never guess a profile, scan ports or pipes, try another daemon,
   install a replacement or launch a fallback browser.

## Share signed-in sessions safely

- Reuse the designated agent profile and its existing sign-ins where sharing
  is authorized. Use a dedicated work account and keep personal email,
  two-factor authentication and account recovery on the user's own device.
- Open a separate tab per task with `chrome-devtools new_page "<url>"`.
  Record the page ID and pass it explicitly to subsequent commands. Verify
  the target and account before making changes. Keep cookies, credentials,
  session identifiers and unrelated page details private.
- Once connected, prefer relevant site-provided WebMCP tools in that tab.
  Use accessibility snapshots, DOM interaction or screenshots as needed.
- For sign-in, CAPTCHA, MFA or final verification, leave the relevant tab
  selected and pause. Let the user take over locally or through their
  approved remote desktop. Never request passwords or codes in chat.
  Confirm the intended account and page before resuming.
- Close only your temporary tabs. Leave the shared daemon, browser and
  sign-ins intact, even if this task started them. Get explicit permission
  before stopping or restarting the browser or clearing its data.
