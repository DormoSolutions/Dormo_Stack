---
name: dormo-machine
description: Use at the start of each session and before workstation tasks to size parallel work, preserve Git authorship, handle project credentials and reuse approved Chrome sessions. Use for browser setup, local CDP discovery, automation, screenshots and debugging.
---

# Dormo Machine

## Size work to the machine

At session startup, use the operating system's read-only resource monitors
to check available CPU capacity, memory, disk space and current workload.
Account for existing work when deciding
how many authorized subagents, builds, tests and watchers to run at once.
Leave enough headroom for the machine to stay responsive. When unsure,
run fewer jobs in parallel.

## Preserve Git authorship

Use the configured Git user's identity for authorized commits and pushes.
Never add the agent as an author or co-author. Mention the agent only in
dedicated agent notes if the repository maintains them.

## Handle project credentials

When a task needs credentials, list the repository's `.env.*` filenames
without displaying their contents. Look for the appropriate local or
developer-specific file and confirm the target account and environment.
Use the project's usual secret loader to supply only the credentials needed
for authorized tests, tools, deployment monitoring, log inspection or
questions about a deployed environment. Never print or commit secret values,
include them in reports, or send them to unrelated services.

## Connect to Chrome

Use **only** `$chrome-devtools-cli` and the `chrome-devtools` CLI for all
browser work, including public sites, local testing, screenshots, debugging
and signed-in tasks. Keep profile names, service names and ports local.

1. Prefer the workstation's configured agent browser. Check its service or
   launcher and start it if needed. With the CLI configured for that browser,
   run `chrome-devtools list_pages`. If it connects, proceed to the task.
2. Use the current operating system's tools to discover local Chrome DevTools Protocol (CDP) ports and ask the user to choose if the approved session is unclear.
3. For a new CLI connection, replace `<url>` with the selected loopback URL
   in `chrome-devtools start --browserUrl "<url>"`. Verify the endpoint
   with `chrome-devtools list_pages`. Leave any active shared daemon alone.
   If the connection fails, check the service and launcher settings. Never
   open a second browser against a running profile or silently switch profiles.

## Share signed-in sessions safely

- Reuse the designated agent profile and its existing sign-ins where sharing
  is authorized. Use a dedicated work account and keep personal email,
  two-factor authentication and account recovery on the user's own device.
- Open a separate tab per task with `chrome-devtools new_page "<url>"`.
  Record the page ID and pass it explicitly to subsequent commands. Verify
  the target and account before making changes. Keep cookies, credentials
  and unrelated page details private.
- If sign-in is needed, leave the tab open for the user to take over through
  the workstation's approved access method. Let them complete personal
  verification on their own device.
- Close only your temporary tabs. Preserve shared sign-ins and browser data
  unless explicitly asked to sign out or clear them. If you started the
  browser and nobody else is using it, stop it through the same launcher.
  Never stop or restart a shared CLI daemon while another task is active.
