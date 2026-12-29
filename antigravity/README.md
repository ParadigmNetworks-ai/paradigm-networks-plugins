# Paradigm Networks for Antigravity

Paradigm Networks checks what happens in your Google Antigravity sessions, in
the Antigravity app and the `agy` CLI, against your organization's security
policy. It catches things like destructive commands or unsafe code before
they go through.

> **A Paradigm Networks account is required.** The plugin does nothing on its
> own: every check is made by your organization's Paradigm Networks
> deployment (for example `https://acme.paradigmnetworks.ai`). New to
> Paradigm Networks? [Sign up](https://signup.paradigmnetworks.ai/signup).

## What it does

- **Checks prompts** before they are sent to the model.
- **Checks tool calls** before they run: file edits, shell commands and MCP
  tool calls made by the agent.
- **Checks git operations.** When the agent runs `git push`, `git commit` or
  `gh pr create`, the changed files are checked first and the operation is
  denied if they violate policy.
- **Records the conversation** (prompts and tool results) in your
  organization's Paradigm Networks deployment, where your team can review
  it. The agent's responses aren't recorded yet: Antigravity doesn't pass
  them to the plugin.

Blocked actions are denied with a message explaining why.

## Install

One install covers both the Antigravity app and the `agy` CLI on this
computer. The plugin is this repository's `antigravity/` folder, copied into
`~/.gemini/config/plugins`, where both look for plugins.

On macOS or Linux, in a terminal:

```
git clone --depth 1 https://github.com/ParadigmNetworks-ai/paradigm-networks-plugins.git /tmp/paradigm-networks-plugins
mkdir -p ~/.gemini/config/plugins
cp -R /tmp/paradigm-networks-plugins/antigravity ~/.gemini/config/plugins/paradigm-networks
```

On Windows, in PowerShell:

```
git clone --depth 1 https://github.com/ParadigmNetworks-ai/paradigm-networks-plugins.git "$env:TEMP\paradigm-networks-plugins"
New-Item -ItemType Directory -Force "$HOME\.gemini\config\plugins" | Out-Null
Copy-Item -Recurse "$env:TEMP\paradigm-networks-plugins\antigravity" "$HOME\.gemini\config\plugins\paradigm-networks"
```

Then quit and reopen Antigravity (**Paradigm Networks** is listed under
**Customizations → Plugins**), or start a new `agy` session.

To update, delete `~/.gemini/config/plugins/paradigm-networks` and copy the
folder again.

### Requirements

- macOS, Linux or Windows.
- An Intel or ARM (Apple Silicon) processor. Nothing else needs installing:
  the first time it runs, the plugin downloads its program for your machine
  (about 8 MB) and keeps it (see [Its program](#its-program)). On Linux,
  `secret-tool` (libsecret) lets the plugin keep your login in the Secret
  Service keyring; without it, see [Data handling](#data-handling).
- Windows: Windows PowerShell 5.1 (built in), to download the program and for
  the login and logout commands.
- The plugin checks its program before every run (see
  [Verifying a release](../README.md#verifying-a-release)), with the system's
  own tools: on Windows `certutil` and `findstr` (and PowerShell for the
  release signature, once per release); on macOS and Linux `openssl`, or
  `sha256sum` / `shasum` for the build's hash, from the system folders
  (`/usr/bin`, `/bin`, `/usr/sbin`, `/sbin`, and on NixOS
  `/run/current-system/sw/bin`). If one is missing, tool calls are blocked
  with a message naming it.
- Windows: the signature check needs full Windows PowerShell. Where a security
  policy locks it down (Constrained Language Mode from WDAC or AppLocker, or
  `AllSigned`), the check can't run and tool calls are blocked with a message
  saying so; your administrator has to allow the plugin's `verify.ps1`.
- Linux: `openssl`, to check the release signature. Most distributions
  include it; on minimal images without it (for example Alpine), install it
  with `apk add openssl` or the image's package manager.
- Your organization's Paradigm Networks service must be reachable from your
  machine.

## Its program

The plugin doesn't contain its program. The first time it runs, and after
each update, it downloads the build for your machine from this plugin's
GitHub Release, with the system's `curl` (on Windows, Windows' own
`curl.exe`, run from `verify.ps1`):
`github.com/ParadigmNetworks-ai/paradigm-networks-plugins`, which sends the
download from `release-assets.githubusercontent.com` (or
`objects.githubusercontent.com`). Allow those in your firewall or proxy;
`HTTPS_PROXY` is used if you set it. GitHub sees your IP address when you
download, as for any download from GitHub. Nothing else is sent.

The program is kept in `~/.paradigm-networks/bin/<version>/` (on Windows,
`%LOCALAPPDATA%\ParadigmNetworks\bin\<version>\`), a folder only you can use,
and checked against the plugin's signed list before every run; an older
version is removed after an update, once nothing has run it for 30 days. The
other Paradigm Networks plugins keep their program in the same folder. If it
can't be downloaded or doesn't match, tool calls are blocked with a message
saying why.

**Machines that can't reach GitHub.** Download the build for the machine
(`pn-plugin-<version>-<os>-<arch>`, `.exe` on Windows) from the release page of
the plugin's version, and put it in that folder first, usable only by you (on
macOS and Linux, `chmod 700` each folder and `chmod 500` the file). The plugin
checks it as it would a download.

## Log in (one time per machine)

Start a new conversation and send any message: the agent offers to log you
in, or you can ask it to log in to Paradigm Networks. You'll be asked for your
organization's Paradigm Networks URL, which must start with `https://`.
Confirm, and your browser opens to sign you in. Nothing to copy or paste. The
login is kept on this machine, for both the app and `agy`.

To switch organizations, ask the agent to log in again. It replaces the old
login. To sign out, ask the agent to log out (the **paradigmnetworks-logout**
skill handles it). Logging out revokes the login on your Paradigm Networks
server and removes it from this machine. If the server can't be reached, the
login is still removed locally, and the agent tells you it couldn't be revoked
on the server.

Until you log in, prompts go through but the agent's tool calls (file edits,
shell commands, MCP tools) are blocked, apart from the login itself.

A login lasts up to 7 days (your organization can change this), after which
you sign in again in the browser. Your organization's admins can also end
your login, for example if a laptop is lost. In both cases your next prompt
is blocked with a message, and your browser opens so you can sign in again.

## What's in the plugin

| Component | Purpose |
| --- | --- |
| `hooks.json` | Hooks for session start, prompts, tool calls and the end of each turn. These do the checking and recording. |
| `skills/paradigmnetworks-login` | Logs this machine in to your Paradigm Networks deployment. |
| `skills/paradigmnetworks-logout` | Revokes the login on the server and removes it from this machine. |
| `runtime/` | The launchers the hooks run (`pn-plugin`, and `verify.ps1` on Windows), which download, check and run the program, and the signed list of builds they check it against. |
| `scripts/` | The login, logout and login-check commands the skills run, and the hook dispatcher. |

## Data handling

The plugin sends data **only to your organization's own Paradigm Networks
deployment**, the URL you log in with. It does not send anything to a
shared or third-party server operated by the plugin.

What is sent, and when:

| Data | When |
| --- | --- |
| Your prompt text | Once per turn, before the agent starts on it |
| Tool call inputs (file edits, shell commands, MCP arguments) and their results | Before and after each tool call |
| The surrounding conversation for the current turn | With a tool call, so intent can be assessed |
| Contents of changed files | When the agent runs `git push`, `git commit` or `gh pr create` |
| Working directory, git remote URL and branch | With each of the above |

Your login (the server URL and login tokens) is kept in your OS credential
store: the macOS Keychain, the Secret Service keyring on Linux (via
`secret-tool`), or on Windows a file encrypted for your Windows account
(`~/.pn/antigravity-tokens.dpapi`, DPAPI). Where no credential store is
available, such as headless Linux, it is kept in
`~/.pn/antigravity-credentials.json` instead, readable only by you. Set
`PN_CREDENTIAL_STORE=file` to always keep it there.

What the plugin writes on your machine:

- `~/.paradigm-networks/antigravity/`: debug logs, an audit log, session
  metadata and caches, readable only by you. Each log is capped at about
  1 MB, plus one older copy (`<log>.1`).
- `~/.paradigm-networks/bin/<version>/` (`%LOCALAPPDATA%\ParadigmNetworks\bin\<version>\`
  on Windows): the plugin's program (see [Its program](#its-program)).

Retention and use of the data on the server side is governed by your
organization's agreement with Paradigm Networks. See our
[Privacy Policy](https://paradigmnetworks.ai/privacy-policy/) and
[Terms of Service](https://paradigmnetworks.ai/terms/).

Paradigm Networks does not use data collected through this plugin to train
its AI models.

## Try it

1. Install the plugin and log in.
2. Submit a prompt or make an edit that your organization's policy blocks. It
   should be denied with a message explaining why.
3. Submit something that's allowed. It should go through normally.
4. Ask the agent to `git push`, `git commit` or run `gh pr create` in a repo
   containing a policy-violating change. It should be denied before the
   operation runs.

If something doesn't work, see [Troubleshooting](#troubleshooting).

## Settings

The defaults suit most users. These environment variables change them; they
must be set in the environment Antigravity or `agy` is started from.

| Variable | Default | Effect |
| --- | --- | --- |
| `PARADIGM_NETWORKS_FAILURE_MODE` | `block` | `allow` lets tool calls through, unchecked, when Paradigm Networks can't be reached, you aren't logged in, or the plugin's program can't be checked. |
| `PARADIGM_NETWORKS_PROMPT_FAILURE_MODE` | `allow` | `block` blocks prompts when Paradigm Networks can't be reached. |
| `PARADIGM_NETWORKS_TIMEOUT` | `60` | Seconds to wait for Paradigm Networks on each check. |
| `PARADIGM_NETWORKS_URL` and `PARADIGM_NETWORKS_TOKEN` | unset | When both are set, they are used instead of the browser login. |
| `PN_CREDENTIAL_STORE` | unset | `file` keeps your login in `~/.pn/antigravity-credentials.json` instead of the OS credential store. |
| `PN_ALLOW_INSECURE_HTTP` | unset | `1` lets you log in to a plain `http://` URL on any host. For local development only; without it, `http://` is allowed only for `localhost`. |

## Troubleshooting

- The plugin logs to `~/.paradigm-networks/antigravity/`. When reporting a
  problem, attach `audit.jsonl` (one line per allow/deny decision) and the
  log for the step that failed: `check-prompt.log`, `check-tool-call.log`,
  `pn-config.log` (login and token refresh) or `background-login.log`. They
  don't contain your prompts, but they can contain the agent's commands and
  file paths, so check them before sharing.
- If the agent says **"Paradigm Networks couldn't check its program on this
  machine"**, the plugin couldn't download its program, or found it changed,
  so it blocks tool calls rather than run it unchecked. The message says
  which. If it couldn't be downloaded, check this machine can reach
  github.com (see [Its program](#its-program)). If it keeps happening, an
  antivirus or endpoint tool may be removing or changing the program in
  `~/.paradigm-networks/bin` (`%LOCALAPPDATA%\ParadigmNetworks\bin` on
  Windows): ask your administrator to allow it.
- If the browser sign-in finishes but the agent says the login failed with
  `could not reach` or `unexpected non-JSON response`, the login couldn't
  reach your Paradigm Networks deployment from where the agent runs. Run the
  login command the agent shows in your own terminal.

## Uninstall

1. Ask the agent to log out first (the **paradigmnetworks-logout** skill): it
   revokes the login on the server and removes it from this machine.
2. Delete the plugin's folder, `~/.gemini/config/plugins/paradigm-networks`,
   and restart Antigravity.
3. Optionally, delete the local logs in `~/.paradigm-networks/antigravity`,
   and the program in `~/.paradigm-networks/bin` (`%LOCALAPPDATA%\ParadigmNetworks`
   on Windows) if no other Paradigm Networks plugin uses it.

## Limitations

- **What is scanned.** Every prompt and every agent tool call (file edits,
  shell commands, MCP tools) is checked before it runs, and the contents of
  changed files for `git push`, `git commit` and `gh pr create` run by the
  agent. A file changed by a shell command (e.g. `sed -i`) is checked as a
  command, but its resulting contents are not.
- **The prompt is checked once per turn**, when the agent starts on it, not
  again at each later step of the same turn.
- **Only the agent's actions are checked.** Commands you type into a
  terminal yourself, including `git push`, are not.
- **If Paradigm Networks can't be reached, prompts are allowed through and
  tool calls are blocked** (see [Settings](#settings)). This is
  intentional, so a user who isn't logged in yet can still ask the agent to
  log in. It also means someone who can block this machine's network access
  to Paradigm Networks can disable prompt checks, while tool calls stay
  blocked.

## Support

- Questions and bugs: plugins@paradigmnetworks.ai or open an issue on this
  repo.
- Security issues: see [SECURITY.md](SECURITY.md). Please don't open a public
  issue.

## More

- [Changelog](https://github.com/ParadigmNetworks-ai/paradigm-networks-plugins/blob/develop/CHANGELOG.md)
- [License](LICENSE) (MIT)
