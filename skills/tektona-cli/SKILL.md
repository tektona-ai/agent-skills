---
name: tektona-cli
description: Use when the user drives Tektona from a shell, or runs `tektona` / `tektonactl`. Covers remote sandboxes (create, SSH, VNC, preview URLs, file copy, fork), sandbox templates (build from an image, build steps, tags, versions, org templates, build logs), processes inside a sandbox (background servers, logs, autostart), sandbox lifecycle (auto-pause, auto-delete), CPU, memory and disk use and spikes (`tektona sandbox stats`), sharing and ownership, orgs, projects and roles, and egress, with egress policies, the egress settings of orgs and projects, repositories added to a sandbox, and credentials injected at the egress boundary (secrets, git credentials). For Tektona from TypeScript or JavaScript code, use the `tektona-typescript-sdk` skill instead.
---

# Tektona CLI

Tektona runs isolated cloud sandboxes for AI agents. A sandbox is a full
Linux VM (Ubuntu LTS with systemd) that starts from a **template**.
`tektona` drives sandboxes from outside: create, SSH, VNC, preview URLs, file
copy, fork, pause. Inside a sandbox, `tektonactl` drives the desktop and
processes — load the `tektonactl` skill for that. From TypeScript code, load
`tektona-typescript-sdk` instead.

## What you can do, and where to read

| Task | Read |
|---|---|
| Install, authenticate, set org/project context, pass the context to SDK code (`tektona env`), manage orgs, projects, roles | [references/setup.md](references/setup.md) |
| Pick a template, build one from an image or a manifest, share with the org, tags, versions, build logs | [references/templates.md](references/templates.md) |
| Create, wait, desktop/VNC, screenshot, fork, tags, pause/resume, lifecycle, sharing, ownership, CPU/memory/disk use and spikes | [references/sandboxes.md](references/sandboxes.md) |
| SSH, run commands and background processes, copy files, port forward, preview URLs | [references/files-and-processes.md](references/files-and-processes.md) |
| Clone private repos: register a repository, add it to the sandbox, add a git credential | [references/git.md](references/git.md) |
| Secrets, egress policies, egress settings, the policies of a sandbox, AWS signing | [references/egress-and-secrets.md](references/egress-and-secrets.md) |
| Manage your project with checked-in configs (Tektona as code): create a sealed secret file (`manifest init secret`), change its value (`manifest seal <file>`), plan, apply and export YAML manifests with `tektona manifest` | [references/egress-and-secrets.md#manifests-as-code](references/egress-and-secrets.md#manifests-as-code) |

Read the reference for the task before you run commands that are not shown
here. Every command takes `-o json` for machine-readable output and `--help`.

## Quick start

```sh
tektona api-key set < key.txt            # or TEKTONA_API_KEY; never the key in an argument
tektona ctx set <org>/<project>           # or TEKTONA_ORG / TEKTONA_PROJECT
ID=$(tektona sandbox create tektona/desktop -o json | jq -r .id)   # waits until running
tektona ssh "$ID" -- uname -a             # one-shot command
tektona sandbox process run "$ID" -d --name web -- npm start       # background process
tektona sandbox preview "$ID" 3000 --open # share an HTTP port
tektona vnc "$ID" --start-desktop --browser                        # see the desktop
tektona sandbox delete "$ID" -y
```

## Secrets where possible, everything else in ENV

> **Anything sensitive → a `tektona secret` + an `inject` rule of an egress policy.
> Everything else → `--env KEY=VAL`.**

An `--env` value is **visible inside the sandbox**, so agent code can read and
leak it. A secret is injected as an HTTP header at the egress boundary and
**never enters the sandbox**. Reserve `--env` for non-secret config (model
names, base URLs, feature flags) and for a value a tool needs raw for non-HTTP
use:

```sh
# SECRET — never enters the sandbox; injected at the egress boundary
tektona secret set anthropic <<<"$ANTHROPIC_API_KEY" --destination api.anthropic.com:443
cat > anthropic.yaml <<'EOF'
apiVersion: tektona.ai/v1
kind: EgressPolicy
metadata: { name: anthropic }
spec:
  endpoints:
    - hosts: [api.anthropic.com]
      protocols: [https]
      access: allow
      inject:
        - headers: { x-api-key: "${secret:anthropic}" }
EOF
tektona egress-policy create anthropic -f anthropic.yaml --attach default  # every new sandbox gets it
# Old egress model (`tektona project egress get -o json`): use
#   tektona egress-policy create anthropic --hosts api.anthropic.com --protocols https --header 'x-api-key=${secret:anthropic}'

# ENV — non-secret config, visible in-box
tektona sandbox create tektona/desktop --env ANTHROPIC_MODEL=claude-sonnet-4-5
#   NOT: --env ANTHROPIC_API_KEY=...   ← that would expose the key in the box
```

Secret folders, AWS, policy files, TLS trust and a rule that does not fire:
[references/egress-and-secrets.md](references/egress-and-secrets.md).

## Rules that bite

- **Use `tektona/desktop` unless the user names another template.** Use
  `tektona/sandbox-base` for headless work (CI, servers, batch jobs). A
  sandbox starts from a template, never an image: to use an image, run
  `tektona template create <name> --image <ref>` first.
- **The desktop does not start by itself**, also on `tektona/desktop`. Use
  `tektona vnc <id> --start-desktop` or `tektona sandbox desktop start <id>`.
- **Set the context first.** Most "not found" errors are a wrong org or
  project, not a missing resource. `tektona ctx show` names the source of each
  value.
- **Give SDK code the CLI's context with `tektona env -- <command>`.** For
  example `tektona env -- npm start`. It sets `TEKTONA_API_KEY`,
  `TEKTONA_API_URL`, `TEKTONA_ORG` and `TEKTONA_PROJECT` for that command only
  and prints nothing. Use it, not `eval "$(tektona env)"`: each tool call
  often starts a new shell, so an earlier `eval` is gone. Never print the API
  key or copy it into a file or chat.
- **Pass every input as a flag.** Agents take the non-interactive path, so
  nothing prompts. `tektona login` only prompts; use `api-key set` and
  `ctx set`.
- **Check the egress policies before you expect egress.** A sandbox reaches
  only what its policies allow. Pass `--egress-policy tektona/open` at create
  when you need open egress, or find a policy with `tektona egress-policy ls`.
  `tektona/open` reaches every public host, so code in the sandbox can send
  data anywhere. `tektona sandbox egress test <sandbox> <url>` shows why a
  request is refused.
- **Address a live sandbox by name or its full 26-character ULID.** A name needs the current org and project. Use the ID for a broken or deleted sandbox. A prefix is rejected.
- **`sandbox ls` shows only your own sandboxes.** Add `--scope all` before you
  conclude that a sandbox is gone.
- **Silent compute looks idle.** A sandbox hibernates after 15 minutes without
  traffic that crosses its boundary. Before a long, network-silent job, pass
  `--auto-pause never` or run the job with `process run --prevent-auto-pause`.
- **Move files with `tektona sandbox cp`**, not `scp -O` and not an editor
  over SSH.
- **Read `tektona sandbox limits` before you ask for more than** 2 cores,
  2 GiB or 10 GiB. A value outside the limit is refused, not reduced.

## When NOT to use this skill

- Building or modifying the Tektona platform itself (control plane, runner,
  proto definitions). That is repository code, not CLI usage.
- Programmatic access from production services — use `@tektona/sdk` (the
  `tektona-typescript-sdk` skill) or the platform HTTP API.
