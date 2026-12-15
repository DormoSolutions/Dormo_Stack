---
name: dormo-machine
description: Apply local workstation instructions at task startup, size parallel work to available resources, and use the approved Chrome session for browser tasks. Use for machine setup, browser automation, localhost testing, screenshots, and debugging.
---

# Dormo Machine

## Start with the workstation

Read `~/.agents/AGENTS.md` if present. Follow its machine-specific overrides for
local tools, resource limits, browser startup and cleanup. If absent, continue
with the project's settings. Keep usernames, paths, service names, debugging
ports and account details local to the workstation.

Before parallel builds, tests or large jobs, check available CPU, memory, disk
and load. On Linux use `nproc`, `free -h`, `df -h .` and `uptime`. Account for
existing jobs and leave headroom. Use the project's credential mechanism and
keep secrets out of output, logs and version control.

For requested commits, preserve the configured Git identity and omit agent
co-author trailers. Use the project's agent notes for attribution if it
maintains them.

## Connect to Chrome

Use **only** `$chrome-devtools-cli` and its `chrome-devtools` command for all
browser work. If a prerequisite is missing, provide the relevant setup
command below. Do not switch drivers or launch a second Chrome against a
running profile.

```sh
npx skills add ChromeDevTools/chrome-devtools-mcp --skill chrome-devtools-cli
npm install --global chrome-devtools-mcp@latest
```

1. Use the machine's configured endpoint and startup procedure first. For a
   configured CLI, run `chrome-devtools list_pages`. If it fails, check the local
   service and configuration before starting anything else. Once connected,
   skip the remaining setup steps.
2. For an existing Chrome with a dynamically assigned debugging port, read the
   first line of `DevToolsActivePort` in its approved **user data directory**.
   Set `CHROME_USER_DATA_DIR` to that directory locally. In a POSIX shell run

   ```sh
   head -n 1 "${CHROME_USER_DATA_DIR:?Set the agent data directory}/DevToolsActivePort"
   ```

   If the file is missing or stale, check the local launch settings. A free
   port cannot identify a running browser.
3. Only when setting up a new browser, probe for an available loopback port
   with Node.js. Zero asks the OS to choose an unused port.

   ```sh
   node -e 'const s = require("node:net").createServer(); s.listen(0, "127.0.0.1", () => { console.log(s.address().port); s.close() })'
   ```

   The probe releases the port immediately. Configure the local launcher to
   bind it on loopback with a dedicated agent data directory. Retry if taken.
   Prefer having Chrome allocate its own port when the launcher supports it.
4. If the CLI needs an explicit endpoint and no shared daemon is running,
   set `CHROME_DEBUG_PORT` to the port **Chrome actually bound**, then run

   ```sh
   chrome-devtools start --browserUrl "http://127.0.0.1:${CHROME_DEBUG_PORT:?Set the active Chrome port}"
   chrome-devtools list_pages
   ```

## Share the session safely

Open a separate tab with `chrome-devtools new_page "<url>"`. Record its page ID,
pass it explicitly to subsequent commands and verify the page and account
before making changes. Keep cookies, credentials and unrelated tabs private.
Leave sign-in or personal verification to the user.

Close only your own temporary tabs. Preserve shared logins and browser data.
Leave shared daemons running. Stop a browser you started only if unused and
the workstation's cleanup instructions call for it.
