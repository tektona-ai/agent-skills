# Git: repositories and credentials

Read this to clone a repo in a sandbox: register the repository, add it to the sandbox, and add a git credential so a private clone authenticates.

## Commands

| Task | Command |
|---|---|
| List repositories | `tektona git-repository ls` (old name `tektona repository`, alias `repo`) `[--default] [-o json]` |
| Register a repository | `tektona git-repository create --url <clone-url> [--name <n>] [--default-branch <b>] [--default]` |
| Show a repository | `tektona git-repository get <name-url-or-id>` |
| Change a repository (unset flags keep their value) | `tektona git-repository update <name-url-or-id> [--name <n>] [--url <u>] [--default-branch <b>] [--default]` |
| Remove a repository | `tektona git-repository rm <name-url-or-id>` |
| List git credentials | `tektona git-credential ls` (alias `gitcred`) `[--scope all\|project\|personal]` |
| Create a git credential (token via stdin) | `tektona git-credential create --name <slug> --display-name <label> --forge github\|gitlab\|forgejo\|gitea\|codeberg --scope project\|personal --repo <url-name-or-id>` |
| Update a git credential (token via stdin if piped, else kept) | `tektona git-credential update <name> --scope ... [--display-name <l>] [--forge ...] [--repo <url-name-or-id>]` |
| Delete a git credential | `tektona git-credential rm <name> --scope ...` |

## Clone a private repo

A sandbox reaches only the repositories that are **added** to it. Tektona does
not clone them: it gives git access, and you run `git clone` yourself. A clone
of a registered repository that is not added fails with the command that adds it.

```sh
# add at create (=fetch gives fetch only; the default is push)
tektona sandbox create <template> --git-repository api --git-repository docs=fetch
# or add to an existing sandbox
tektona sandbox git-repository add "$ID" api
tektona ssh "$ID" -- 'git clone https://github.com/acme/api.git'
```

Always clone over **HTTPS**, never SSH (`git@…` / `ssh://` URLs do not
authenticate). Private clones **authenticate automatically** — Tektona injects
your personal git credential for the repo, else the project one, at the egress
boundary, so the token never enters the sandbox and you pass nothing in the URL.
If a clone fails with an auth error, no credential covers that repo. Wiring one up
is **three steps, in order** — register the repo in the project, add a
credential that unlocks it, and add the repo to the sandbox:

```sh
# 1. register the repo (once per project); --name defaults to the URL's last segment
tektona git-repository create --url https://github.com/acme/api

# 2. add a credential that unlocks it (token read from stdin)
gh auth token | tektona git-credential create --name acme-bot \
  --display-name "Acme bot" --forge github --scope project --repo https://github.com/acme/api

# 3. add it to the sandbox
tektona sandbox git-repository add "$ID" api
```

`git-credential create --repo` only *references* a repo already registered in the
project — it can't create one. If it errors `no repository matches …`, you skipped
step 1: run `tektona git-repository create --url <clone-url>` first, then retry.
List what's registered with `tektona git-repository ls`.

Fix a registered repo with `tektona git-repository update` — never `rm` + `create`,
which strips the repo from every credential that covers it. The default repo set
is append-only: `--default` adds a repo to it, and only `rm` takes one out.

Only the name is unique in a project, so two repos can hold the same URL. If a
command errors `N repositories match …`, pass the repo's id (from
`tektona git-repository ls -o json`) instead of the URL.

A credential has an immutable `--name` (the handle it's addressed by) plus a
`--display-name` label; the token is read from stdin. Rotate it live with
`tektona git-credential update <name> --scope ...` (token from stdin if piped,
else kept) — the change applies to running sandboxes and new ones. Only deviate
from HTTPS/auto-auth if the user explicitly asks.
