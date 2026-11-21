# Egress: the gate and the treatment

Two independent controls shape a sandbox's outbound traffic.

- **Egress network policy** — the **gate**: which hosts a sandbox may reach at
  all (`egress-network-policy`, alias `np`).
- **Egress proxy profile** — the **treatment**: a bundle of **rules**, each
  matching a host and changing each matching HTTPS request: a header, basic
  auth or an AWS signature, built from a secret (`egress-proxy-profile`,
  aliases `epp` / `egress-proxy` / `egress-profile`).

The treatment never widens the gate. If the policy does not already allow the
host, the rule is inert. Pair them: a gate that reaches `api.anthropic.com`, and
a treatment that injects your key there.

## Contents

- Commands
- Reference grammar
- Secrets
- Treatments and their inject rules
- AWS: a signature, not a header
- Attaching a treatment
- TLS trust
- Proving a rule works
- Manifests as code

## Commands

| Task | Command |
|---|---|
| Show egress network policies | `tektona egress-network-policy ls [--scope project\|org\|system]` (alias `np`). One list: project, org (`org/<name>`), then system (`tektona/<name>`) policies. To create or edit a policy, use `tektona manifest apply` ([Manifests as code](#manifests-as-code)) |
| Inspect an egress network policy | `tektona egress-network-policy info <name>` (`org/<name>`, `tektona/<name>`, `project/<name>` for the project only, or a bare name for the project, then the org) |
| Default egress network policy | `tektona egress-network-policy default --set <name>` |
| Default egress proxy profile | `tektona egress-proxy-profile default [--set <name>\|org/<name>\|inherit\|none] [--scope org\|project]` |
| Set a secret (upsert; value via stdin) | `tektona secret set <key> [--scope project\|personal\|org]` (creates, or updates the value in place) |
| Set an AWS credential (secret key via stdin) | `tektona secret set <key> --type aws --aws-access-key-id AKIA...` (both halves rotate together) |
| Set a Basic credential (password via stdin) | `tektona secret set <key> --type basic --username <name>` (both halves rotate together) |
| List secrets (keys only) | `tektona secret ls [folder] [--query TEXT] [--scope all\|project\|personal\|org]` (one folder level; `--query` searches every depth) |
| Delete a secret | `tektona secret rm <full-key> [--scope ...]` |
| List, rotate or retire sealing keys | `tektona project sealing-key ls\|rotate\|retire <keyId>` (alias `sk`; project key: project + personal secrets); `tektona org sealing-key ...` for the org key. Rotate and retire need admin |
| List egress proxy profiles | `tektona egress-proxy-profile ls [--scope project\|org]` (alias `epp`). One list: project profiles, then org profiles (`org/<name>`). `--scope` keeps one group |
| Show an egress proxy profile and its rules | `tektona egress-proxy-profile show <name>` (`org/<name>` for an org profile; a bare name finds the project profile first) |
| Create an egress proxy profile | `tektona egress-proxy-profile create <name> [--scope project\|org]` (empty; add rules with `rule add`) |
| Rename an egress proxy profile | `tektona egress-proxy-profile update <name> --display-name <text> [--scope project\|org]` |
| Org rules (`--scope org`) | Each secret in an org rule must use `org:KEY`. The CLI and the API refuse a bare key, `shared:`, `project:` and `personal:`. |
| Add an inject rule | `tektona egress-proxy-profile rule add <name> --host <domain> --header 'NAME=TEMPLATE' [--port <port>]... [--scope project\|org]` (default port 443) |
| Replace an inject rule | `tektona egress-proxy-profile rule update <name> <rule-id> --host <domain> --header 'NAME=TEMPLATE' [--scope project\|org]` (same flags as `rule add`) |
| Add a Basic auth rule from a basic secret | `tektona egress-proxy-profile rule add <name> --host <domain> --basic-secret <key> [--scope project\|org]` (combines with `--header`) |
| Add an AWS signing rule | `tektona egress-proxy-profile rule add <name> --host <domain> --aws-region <region> --aws-service <svc> --aws-secret <key> [--scope project\|org]` (one rule per service) |
| Remove an inject rule | `tektona egress-proxy-profile rule rm <name> <rule-id> [--scope project\|org]` (rule ids from `show`) |
| Attach or switch the egress proxy profile of a sandbox | `tektona sandbox egress-proxy-profile set <id> <profile>` |
| Detach the egress proxy profile of a sandbox | `tektona sandbox egress-proxy-profile unset <id>` |
| Delete an egress proxy profile | `tektona egress-proxy-profile rm <name> [--scope project\|org]` |

## Reference grammar

Both `--egress-network-policy` and `--egress-proxy-profile` take a **scope
keyword** prefix, not an org or project name:

- `tektona/<name>` — system (Tektona-provided). Gates have these (`tektona/dev`,
  `tektona/open`); treatments have none, so `tektona/<name>` is reported as "no
  system egress proxy profiles exist".
- `org/<name>` — the sandbox's org.
- `project/<name>` — the sandbox's project.
- `<name>` (bare) — **strict alias for `project/<name>`**. A bare name is always
  the project scope; use `org/<name>` for an org resource. There is no hidden org
  fallback.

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
change every rule that names the old key, then `rm` the old one. A reference names the full key:
`${secret:payments/live/api-key}` or `${secret:project:payments/live/api-key}`.

`set` is an upsert: a new key is created, an existing one has its value rotated
in place, live on running sandboxes within seconds and with no recreate.

Scopes run `personal` (only sandboxes you own) → `project` (everyone on the
project) → `org` (every project in the org). A `${secret:KEY}` reference resolves
most-specific-first, so a personal value shadows a shared one with no rule change.

## Treatments and their inject rules

```sh
tektona egress-proxy-profile create team-defaults
tektona egress-proxy-profile default --set team-defaults   # make it the project default
tektona egress-proxy-profile rule add team-defaults \
  --host api.anthropic.com --header 'x-api-key=${secret:anthropic}'  # inject a header
tektona egress-proxy-profile rule add team-defaults \
  --host api.example.com   --header 'Authorization=Bearer ${secret:my-tok}'
tektona egress-proxy-profile ls                  # NAME / SCOPE / DEFAULT / RULES, project first, then org
tektona egress-proxy-profile show team-defaults  # the profile and its rules (with rule ids)
tektona egress-proxy-profile rule rm team-defaults <rule-id>  # remove one rule (id from show)
tektona egress-proxy-profile rm team-defaults
```

`rule add` requires `--host <domain>` and at least one repeatable
`--header 'NAME=TEMPLATE'`; a template references a secret as `${secret:KEY}`.
The value is resolved just-in-time at the proxy and **never enters the sandbox**.
Optional `--path <prefix>` scopes a rule to a path prefix.

A rule injects on port 443 by default. For an HTTPS service on another port,
list **every** port with the repeatable `--port`. A rule with only `--port 7443`
no longer injects on 443, so add `--port 443` too when the host serves both:

```sh
tektona egress-proxy-profile rule add team-defaults \
  --host registry.corp.example --port 443 --port 7443 \
  --header 'Authorization=Bearer ${secret:registry}'
```

`--port` works on every rule, AWS signing rules too. Injection needs TLS: the
API refuses port 80, so a secret never goes over plain HTTP. It also refuses
25, 53, 465, 587 and 6667, because sandbox traffic on those ports never reaches
the proxy. `show` lists the ports of each rule. HTTP/3 on a port other than 443
carries no credential, so turn HTTP/3 off for such a host.

A rule **overwrites** a header the sandbox already set. Put a placeholder in the
sandbox's own config and keep the real value in the secret.

## AWS: a signature, not a header

An AWS API accepts no static header. It authenticates a request with a SigV4
signature computed over that request's own method, host, path, query and body,
so the value that authenticates one request is wrong for the next. No stored
string can stand in for it, and `--header` cannot reach AWS.

A rule that names a region and a service makes the proxy compute the signature
at the egress boundary. The credential never enters the sandbox.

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

### Bind the host

```sh
tektona egress-proxy-profile rule add aws \
  --host '*.es.amazonaws.com' \
  --aws-region eu-central-1 --aws-service es \
  --aws-secret aws-logs
```

`--aws-service` is the AWS service name in the signing scope: `es` for
OpenSearch, or `s3`, `dynamodb`, `sqs`, `sts`, `bedrock`. It is not decoration —
the service string is an input to the derived signing key, so a wrong one
produces `SignatureDoesNotMatch`, and it cannot be guessed from the hostname
(`bedrock-runtime.…` signs as `bedrock`).

**One rule per service.** The service is per-request cryptographic input, so
five AWS services are five rules even when they share a credential and a region.
The IAM policy on the credential decides what each may actually do.

### What your code still needs

Most AWS SDKs refuse to build a request with no credentials configured, so give
them AWS's published example pair. The proxy replaces the whole signature, so
that value never reaches AWS:

```sh
export AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
export AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

Keep the real region and endpoint in your code. The proxy corrects the
signature, not the address.

### Things that bite

- **The gate is separate.** A signing rule does not make the host reachable. The
  egress network policy must allow it too, or the request is denied even though
  a rule matches.
- **S3 has two host shapes.** Virtual-hosted is `<bucket>.s3.<region>.amazonaws.com`,
  path-style is `s3.<region>.amazonaws.com`. A rule binds one host, so cover the
  shape your SDK uses.
- **Avoid `*.amazonaws.com`.** It reaches every AWS host, including buckets other
  accounts own.
- **A body up to 10 MiB** is signed whole; a larger one is signed per chunk as it
  streams, up to the 5 GiB AWS accepts in one request. Your tool must send a
  `Content-Length`.

### Proving it works

`sts:GetCallerIdentity` needs no AWS resource and no IAM permission, and its
reply names the caller. Run it from the sandbox with the example keys above: an
ARN in the response is proof the proxy signed the request, because the sandbox
never held the real credential.

```sh
tektona ssh <id> -- "curl -sS -X POST https://sts.eu-central-1.amazonaws.com/ \
  -H 'Accept: application/json' -d 'Action=GetCallerIdentity&Version=2011-06-15'"
```

`InvalidClientTokenId` means the rule never fired and the placeholder reached
AWS. `SignatureDoesNotMatch` means the rule fired but the region or service is
wrong for that endpoint.

## Attaching a treatment

At create time (the project default, else the org default, applies automatically otherwise):

```sh
tektona sandbox create tektona/desktop --egress-proxy-profile team-defaults
#   --egress-proxy is the short alias of --egress-proxy-profile
```

On an **existing** sandbox — no recreate needed. The change is confirmed active on
the sandbox's node before the command returns. The sandbox must be running, so
resume a paused one first:

```sh
tektona sandbox egress-proxy-profile set <sandbox_id> team-defaults   # attach, or switch
tektona sandbox egress-proxy-profile unset <sandbox_id>               # detach — injection stops; the gate stays
#   aliases: `sandbox epp`, `sandbox egress-proxy`
```

**Runtime mutability.** Editing a gate or a treatment takes effect on
already-running sandboxes within a few seconds, because the proxy re-resolves
rules and secrets on a short cache TTL. A changed policy, a swapped profile, or a
rotated secret all land with no recreate and no pause/resume.

## TLS trust

A rule rewrites a header inside an HTTPS request, so the proxy terminates TLS for
that host. The sandbox trusts the proxy CA at boot: the CA lands at
`/etc/tektona/ca.pem`, goes into the distro trust store, and is exported as
`SSL_CERT_FILE`, `NODE_EXTRA_CA_CERTS`, `REQUESTS_CA_BUNDLE`, `GIT_SSL_CAINFO`
and `CURL_CA_BUNDLE`. curl, git, Python `requests`, Go and Node (including
`fetch`) work with no image change.

A runtime with its own trust store ignores those variables and fails the
handshake. The JVM, a certifi bundle used without `SSL_CERT_FILE`, and any
certificate-pinning client are the common cases. Import the CA explicitly:

```sh
tektona ssh <id> -- tektonactl ca cert            # print the live CA, then import it
```

## Proving a rule works

Call an endpoint that **requires** auth, and send a deliberately wrong key. It
succeeds through the gate and fails from your laptop. An unauthenticated endpoint
answers 200 either way, so it proves nothing.

## Manifests as code

Manage your project with checked-in configs: keep egress proxy profiles, egress
network policies and sealed secrets in YAML in git. Apply the files with
`tektona manifest apply`. Write live state to files with `tektona manifest export`.
Write commented starter files with `tektona manifest init`. Keep secrets in git as
sealed `Secret` documents. Aliases: `i` for `init`, `import` for `apply`, `ex` for `export`.

```sh
tektona manifest init egress-proxy-profile models         # ./models.egress-proxy-profile.tektona.yaml; short: tektona manifest i epp|enp <name>; no login
tektona manifest export --scope project --dir egress/     # --scope org|project|all; one file per resource: <name>.<scope>.egress-proxy-profile.yaml
tektona manifest apply -f egress/ --dry-run            # plan: create/update/delete/unchanged per resource, and each rule change
tektona manifest apply -f egress/ [--prune]            # --prune deletes what the files do not name (see below)
```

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
personal document is an error: apply your own files only. `export` does not write secrets.
**One org document makes `--prune` act on the whole org.** An org `Secret` document makes it
delete every generic and aws org secret that the input does not name. An org profile or policy
document does the same for the org profiles or policies. Other projects use them too. Keep the
org documents in one file or directory, and prune them only from there.

`-f` takes a file, a directory (recursive) or `-` for stdin. Each document has
`apiVersion: tektona.ai/v1`, `kind` (`EgressProxyProfile` or `EgressNetworkPolicy`),
`metadata` (`name`, `scope` as `org` or `project`) and `spec`. Keys use camelCase.
A rule holds `domainPattern`, `pathMatch`, `ports` and a `recipe` of ops
(target `header` with block `header`, target `basic` with block `basic`, target `aws_sigv4` with block `awsSigv4`). A rule names secrets and never holds a value.
A profile has no `spec.default`, and `apply` refuses it. Set the default egress proxy profile with `tektona egress-proxy-profile default --set`. `export --dir` does not delete old files.
Org profiles take rules and a display name, and an org Owner or Admin manages them. Each secret in a rule of an org profile must use `org:KEY`. The API and `apply` refuse a bare key, `shared:`, `project:` and `personal:`.
Without `--prune`, `apply` never deletes a profile or a policy. It makes the rules of a named profile match the file, so it can delete or replace a rule. With `--prune`, `apply` also deletes the resources the files do not name. Prune detaches a profile from every sandbox that uses it, so those sandboxes lose credential injection. Prune blocks all egress of every sandbox that uses a pruned policy.
A text field keeps the text as you write it, quoted or not: `010`, `1.0` and `yes` stay text. Write ports as plain decimal numbers. A null list item and a tag other than `!!str` are errors.
An empty or missing list removes the live entries. A dry run lists them.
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
tektona manifest apply --no-input -f egress/ -f secrets.tektona.yaml --dry-run
tektona manifest apply --no-input -f egress/ -f secrets.tektona.yaml --yes
```

- Name each file or directory with `-f`. Do not use `-f .`: it reads every YAML file of the
  repository, and a file that is not a manifest (a CI config, for example) stops the run.
- Run `--dry-run` first, and stop the job when the plan is wrong. Without `--yes`, a plan with a
  change stops the whole run in CI, with no change.
- Add `--prune` only when a person reviewed the dry run of that prune.
- The key needs project admin for project documents and profiles, writer for personal
  documents, and org Owner or Admin for org documents and org profiles.
