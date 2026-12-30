---
name: paradigmnetworks-login
description: Log this machine in to Paradigm Networks so Paradigm Networks security checks work. Use when Paradigm Networks isn't configured yet — e.g. the session started with a "Paradigm Networks is not configured" notice, or a tool call was blocked because Paradigm Networks is not logged in or the login has ended — or when the user explicitly asks to log in to Paradigm Networks, switch Paradigm Networks orgs, or re-authenticate.
---

# Paradigm Networks login

## When to use this

- The session started with context saying Paradigm Networks is not
  configured.
- A tool call was blocked with "Paradigm Networks is not logged in" or "Your
  Paradigm Networks login has ended".
- The user asks to log in, re-authenticate, or switch to a different Paradigm
  Networks organization.

## What not to do

- Don't invent, guess, or reuse a base URL from another project, example, or
  training data. The base URL (e.g. `https://acme.paradigmnetworks.ai`) is
  specific to the user's organization and **must come from the user**.
- Don't fabricate a successful login. Only report success once the login
  script actually exits `0`.
- Don't ask for or accept an access token directly — this is a browser login,
  not manual token entry.
- Don't loop the base-URL question more than once. Validate, correct at most
  one mistake, then move on (see step 3).

## Workflow

### 1. The scripts directory

At the start of the session Paradigm Networks put this installation's scripts
directory in your context, as

```
Paradigm Networks plugin scripts directory: <scripts-dir>
```

and a blocked tool call's message repeats the full login command. Use that
path exactly as given. **Never search for the scripts.**

This matters because **while Paradigm Networks is unconfigured, every tool
call except this login flow is blocked**: searching (`ls`, `find`, reading
other files) is blocked, so trying it is the one way to get stuck.

### 2. Check whether login is actually needed

Skip this if you already know login is missing (the session notice or a
blocked tool call said so). Otherwise run, with your shell command tool:

```bash
bash "<scripts-dir>/check-configured.sh"
```

On Windows, where the shell tool runs PowerShell:

```powershell
& "<scripts-dir>\check-configured.ps1"
```

Run it **exactly as shown and nothing else** — don't combine it with `cd`,
`&&`, `;`, or any other command, and don't add arguments. This standalone,
argument-free shape is what lets Paradigm Networks' own security scanning
recognize it and skip scanning it. **Don't hand-write your own
file-existence check** instead: the login is usually in the OS credential
store, with no file to find.

- `CONFIGURED` → tell the user they're already logged in and stop here.
- `NOT_CONFIGURED` → continue to step 3.

### 3. Get the base URL

Ask the user:

> What's your Paradigm Networks base URL? (e.g.
> https://acme.paradigmnetworks.ai). Don't have one yet? Sign up at
> https://signup.paradigmnetworks.ai/signup.

If they aren't sure, they likely don't have a Paradigm Networks account yet.
Point them to https://signup.paradigmnetworks.ai/signup, then stop and wait —
don't guess a URL or repeat the question in a loop.

Validate the answer: it should start with `https://` and include a host. If it
clearly doesn't, ask exactly one follow-up — for an `http://` URL, offer the
same URL with `https://`, since `login.sh` refuses plain `http://` for
anything but `localhost`. If it still doesn't parse after that, proceed
anyway: `login.sh` validates the URL itself and reports a clear error.

### 4. Run the login script

With your shell command tool:

```bash
bash "<scripts-dir>/login.sh" --base-url <the-base-url>
```

On Windows:

```powershell
& "$env:SystemRoot\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -ExecutionPolicy Bypass -File "<scripts-dir>\login.ps1" -BaseUrl <the-base-url>
```

Run this command **exactly as shown and nothing else** — don't combine it with
`cd`, `&&`, `;`, or any other command, and don't add extra flags. This
standalone shape is what lets Paradigm Networks' own security scanning
recognize it as the login step and skip scanning it.

The script opens the user's browser itself, falling back to copying the link
to their clipboard, then to printing it, and says which happened. Relay that
line to the user verbatim, and tell them to finish signing in in the browser.
It then waits, up to five minutes, until they have, and finishes. Don't try to
launch a browser yourself.

Each run generates a new URL, and every run listens on the same local port, so
a URL from an earlier run will not work. If you retry, relay only the newest
URL and tell the user not to use earlier ones.

### 5. Relay the outcome

**Judge the result from the script's own output and exit code**, not from what
the user says: the browser page appears before the script collects the token,
so it can show sign-in complete even when the login then fails.

- Exit `0` → Paradigm Networks is configured and its checks are active.
  Continue with what the user originally asked.
- Non-zero → quote the script's own `error:` line to the user. Don't replace
  it with your own guess unless that is what the script printed.
- If the error says the URL `must start with https://`, ask the user whether
  to use the same URL with `https://`, and run the login again with that.
  Never set `PN_ALLOW_INSECURE_HTTP` yourself: it is the user's own setting
  for local development.
- If the error says `could not reach` or `unexpected non-JSON response`, the
  script had no network access, likely the agent's command sandbox. Give the
  user the exact command from step 4 to run in their own terminal, and stop.
- Any other error (timeout, denied, state mismatch) → offer to retry with a
  fresh run, and remind the user to click through the new link within five
  minutes.
