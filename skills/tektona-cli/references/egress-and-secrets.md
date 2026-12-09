# Secrets and sandbox egress

A secret value never enters the sandbox: the egress gateway injects it.
`tektona sandbox egress decisions` shows what the gateway decided for a sandbox.

## Contents

- Commands
- Which policies a sandbox gets
- Secrets
- AWS: a signature, not a header
- TLS trust
- Manifests as code

## Commands

| Task | Command |
|---|---|
| Latest gateway decisions | `tektona sandbox egress decisions <sandbox> [--limit N]`: the latest refusals, with policy, revision and code; `--follow` prints each decision, allowed or refused, from now on |
| Egress block of a sandbox | `tektona sandbox egress get <sandbox> > egress.yaml`, edit, then `tektona sandbox egress apply <sandbox> -f egress.yaml` |
| Test a request before a change | `tektona egress simulate <url\|git fetch <repo>\|tcp host:port\|dns name> [--egress-file egress.yaml] [--draft policy.yaml]`; exit status 2 = refused, 0 = allowed, 1 = error |
| Policies, sets, guardrails (admins) | `tektona egress policy\|policy-set ls\|get\|rm\|history`; `tektona egress guardrail get\|history\|stats`; `tektona egress apply -f <file> --reason <text>` |
| Refusals waiting for an admin | `tektona egress approval ls [--sandbox <sandbox>]`; `approval reject <number> --reason <text>` |
| Repositories of a sandbox | `tektona sandbox git-repository ls\|add\|rm <sandbox> [<ref>[=fetch\|push]]...` (alias `git-repo`) |
| Set a secret (upsert; value via stdin) | `tektona secret set <key> [--scope project\|personal\|org] [--projects all\|<p,...>] [--destination host:443]...` |
| Hosts that a secret refused | `tektona secret pending`; `pending confirm <key> [<host:port>...] --scope <s>` |
| Set an AWS credential (secret key via stdin) | `tektona secret set <key> --type aws --aws-access-key-id AKIA...` (both halves rotate together) |
| Set a Basic credential (password via stdin) | `tektona secret set <key> --type basic --username <name>` (both halves rotate together) |
| List secrets (keys only) | `tektona secret ls [folder] [--query TEXT] [--scope all\|project\|personal\|org]` |
| Delete a secret | `tektona secret rm <full-key> [--scope ...]` |
| List, rotate or retire sealing keys | `tektona project sealing-key ls\|rotate\|retire <keyId>` (alias `sk`); `tektona org sealing-key ...` for the org key. Rotate and retire need admin |

## Which policies a sandbox gets

A sandbox gets the `default` lists of its org and project and the policies of
its template. The guardrails of the platform, the org and the project always apply.
A policy only opens hosts; a guardrail only takes access away.

```sh
tektona sandbox create go-dev                                   # default lists + template policies
tektona sandbox create go-dev --egress-policy jira --egress-policy-set frontend-agent
tektona sandbox create go-dev --no-default-egress-policies --no-template-egress-policies
tektona sandbox create go-dev --git-repository app --git-repository docs=fetch
```

A template names policies, never a set, in `spec.sandbox.egressPolicies` and
`spec.build.egressPolicies` (no `default` list applies to a build).

## Secrets

Stored material referenced by key, never echoed back:

```sh
tektona secret set anthropic <<<"$KEY"   # upsert from STDIN; default --scope project
tektona secret set my-tok --scope personal <<<"$TOK"   # only your sandboxes
tektona secret set org-key --scope org   <<<"$KEY"     # shared across the org
tektona secret set payments/live/api-key <<<"$KEY"   # a key in the folder payments/live
tektona secret ls                        # NAME / TYPE / SCOPE / UPDATED — values are NEVER shown
tektona secret ls payments/live          # one folder level; a folder prints as name/
tektona secret ls --query live           # every key containing "live", any depth, full keys
tektona secret ls --scope personal       # filter: all|project|personal|org
tektona secret rm anthropic              # default --scope project
tektona secret rm payments/live/api-key  # set and rm always take the full key
```

A `/` in a key names a folder: segments of `[a-z0-9][a-z0-9_-]*`, at most 256
characters in all. Folders are implicit — a folder exists while a secret lies in
it — and there is no folder rename or delete. To move a secret, set the new key,
change everything that names the old key, then `rm` the old one. A reference names the full key:
`payments/live/api-key` or `project:payments/live/api-key`.

`set` is an upsert: a new key is created, an existing one has its value rotated
in place, live on running sandboxes within seconds and with no recreate.

Scopes run `personal` (only sandboxes you own) → `project` (everyone on the
project) → `org` (every project in the org). A bare `KEY` reference resolves
most-specific-first, so a personal value shadows a shared one with no policy change.
A sandbox uses an org secret only when the secret lists its project:
`tektona secret set <key> --scope org --projects all|shop,billing`, or later
`tektona secret projects <key> all|shop,billing|""` (keeps the value). Every
secret needs destinations.

## AWS: a signature, not a header

An AWS API accepts no static header. It authenticates a request with a SigV4
signature computed over that request's own method, host, path, query and body,
so the value that authenticates one request is wrong for the next. No stored
string can stand in for it, and `--header` cannot reach AWS.

The proxy computes the signature at the egress boundary. The credential never
enters the sandbox.

### Store the credential

An AWS credential has two halves, and they are one credential:

```sh
printf '%s' "$AWS_SECRET_ACCESS_KEY" | \
  tektona secret set aws-logs --scope project \
    --type aws --aws-access-key-id AKIA...
```

The access key id is not secret — it travels in cleartext in every signed
request — so Tektona checks its shape before saving. The secret access key is
the confidential half and is read from stdin.

Both halves rotate together. A rotation names the new key id **and** the new
secret access key; naming only one is refused, because a mismatched pair fails
at AWS and not here.

Use a long-lived key (`AKIA`). A temporary credential (`ASIA`) also needs a
session token, which Tektona does not carry, so it is refused at save time.

## TLS trust

The proxy rewrites a header inside an HTTPS request, so it terminates TLS for
that host. The sandbox trusts the proxy CA at boot: the CA lands at
`/etc/tektona/ca.pem`, goes into the distro trust store, and is exported as
`SSL_CERT_FILE`, `NODE_EXTRA_CA_CERTS`, `REQUESTS_CA_BUNDLE`, `GIT_SSL_CAINFO`,
`CURL_CA_BUNDLE`, `AWS_CA_BUNDLE`, `CLOUDSDK_CORE_CUSTOM_CA_CERTS_FILE` and
`DENO_CERT`. Client-specific stores add it too:

- Java: `/etc/tektona/java-truststore.p12` in `JAVA_TOOL_OPTIONS`, or the
  `cacerts` of `ca-certificates-java`.
- Google Chrome and Chromium: a managed browser policy
  (`/etc/opt/chrome/policies/managed/tektona-ca.json` and the same file under
  `/etc/chromium/`).
- Firefox: `/etc/firefox/policies/policies.json`, only if the image has none.
- Electron apps (VS Code, Slack): `~/.pki/nssdb` of the desktop user, when the
  desktop starts and the image has `certutil` (`libnss3-tools`).

A client with yet another trust store fails the handshake. A JVM with its own
`-Djavax.net.ssl.trustStore` and any certificate-pinning client are the common
cases. Import the CA explicitly:

```sh
tektona ssh <id> -- tektonactl ca cert            # print the live CA, then import it
```

## Manifests as code

Manage your project with checked-in configs: keep sealed secrets in YAML in git.
Apply the files with `tektona manifest apply`. Write commented starter files with
`tektona manifest init`. Aliases: `i` for `init`, `import` for `apply`.

Secrets in a manifest:

```sh
# Create: seal a value from stdin into a new document (./payments-stripe.secret.tektona.yaml)
printf %s "$VALUE" | tektona manifest init secret payments/stripe --no-input [--scope org|project|personal] [--type aws --aws-access-key-id AKIA…]
# Create into a shared file: the path - prints the document, >> appends it
printf %s "$VALUE" | tektona manifest init secret deploy/token --no-input --scope org - >> secrets.tektona.yaml
# Change the value of a document in a file; the name is optional when the file holds one Secret
printf %s "$VALUE" | tektona manifest seal secrets.tektona.yaml payments/stripe --no-input [--scope …] [--aws-access-key-id AKIA…]
git diff
tektona manifest apply -f secrets.tektona.yaml
```

A `Secret` document is `kind: Secret`, `metadata` (`name` = the secret key with `/` folders,
`scope` = `org`, `project` or `personal`) and `spec` (`type: generic` with block
`generic.sealedValue`, or `type: aws` with block `aws.accessKeyId` and `aws.sealedValue`).
The sealed value is safe in git. `init secret` refuses an existing file without `--force`.
Empty stdin writes a placeholder: run `tektona manifest seal <file>` before `apply`.
Sealing needs an API key. `init secret` and `seal` seal the value with the sealing key of the
active org (an `org` document) or the active project (a `project` or `personal` document).
`--org` and `--project` pick another org or project. Seal for the org and project that apply
the file. An org or project document sealed for another one stops apply. A personal one is skipped.
The path `-` prints a document that starts with `---`, so `>> file` keeps the file a valid
multi-document YAML file.
`apply` refuses the placeholder `sealedValue: REPLACE_WITH_THE_SEALED_VALUE` (and an empty
`sealedValue`) and stops the run before any change.
`seal <file> [name]` keeps the name, scope, type and access key id of the document and
replaces only `sealedValue`; comments and the other documents stay. Never use `seal` to
create a document: a name that is not in the file is an error. `--scope` picks between two
documents with the same name. `--aws-access-key-id` changes the key id of an `aws` secret with the value.
On a terminal, `init` shows a form and `seal` a picker and a hidden prompt. Agents: pass every
argument and flag, and use `--no-input`.
Apply plans secrets on the server: `create`, `update`, `unchanged`, `refused` (the stored
value is newer; `--allow-rollback` stores it) or `skipped` (a personal document that does not
open for you: another user's, or yours after a change).
An org or project document that does not open (renamed, wrong scope, retired key) stops apply before any change.
`apply` leaves a document with the same seal time as the stored value alone (`unchanged`), so
apply a whole file again after you change one document.
Use one source for each key: `secret set` or a manifest, not both. `secret set` gives the stored
value a new seal time, so the next `apply` of the older document reports `refused`.
`--prune` deletes generic and aws secrets that no document names, never one with a document,
and personal secrets only with `--include-personal`. With `--include-personal`, a skipped
personal document is an error: apply your own files only. 
**One org document makes `--prune` act on the whole org.** An org `Secret` document makes it
delete every generic and aws org secret that the input does not name. Other projects use them
too. Keep the org documents in one file or directory, and prune them only from there.

`-f` takes a file, a directory (recursive) or `-` for stdin. Each document has
`apiVersion: tektona.ai/v1`, `kind` (`Secret`), `metadata` and `spec`.
Keys use camelCase.
Without `--prune`, `apply` never deletes a resource.
With `--prune`, `apply` also deletes the resources the files do not name.
A text field keeps the text as you write it, quoted or not: `010`, `1.0` and `yes` stay text. A null list item and a tag other than `!!str` are errors.
The plan shows one row per resource.
`apply` skips `kind: SandboxTemplate` documents and prints one `skipped` line for each.
Before any create, update or delete, `apply` prints the plan and asks (default No). Without a
terminal, or with `--no-input`, the run stops before any change unless you pass `--yes` (`-y`).
A plan without a change does not ask.
Before you use `--prune`, check this list:
- Run `--dry-run` first and read every `delete` row and every `!` line.
- `-f` can repeat. Name every file that holds a resource you keep.
- `--prune` is an error after a skipped symlinked directory or a skipped template over 1 MiB.
- A document is at most 1 MiB, and an input is at most 8 MiB.
- `apply` refuses aliases, merge keys and null keys.

### Apply manifests in CI

```sh
# TEKTONA_API_KEY comes from the CI secret store. TEKTONA_ORG and TEKTONA_PROJECT
# (or --org and --project) pick the target.
export TEKTONA_ORG=acme-corp TEKTONA_PROJECT=backend
tektona manifest apply --no-input -f secrets.tektona.yaml --dry-run
tektona manifest apply --no-input -f secrets.tektona.yaml --yes
```

- Name each file or directory with `-f`. Do not use `-f .`: it reads every YAML file of the
  repository, and a file that is not a manifest (a CI config, for example) stops the run.
- Run `--dry-run` first, and stop the job when the plan is wrong. Without `--yes`, a plan with a
  change stops the whole run in CI, with no change.
- Add `--prune` only when a person reviewed the dry run of that prune.
- The key needs project admin for project documents, writer for personal
  documents, and org Owner or Admin for org documents.
