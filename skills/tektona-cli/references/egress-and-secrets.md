# Egress policies and secrets

An **egress policy** says which hosts and networks a sandbox reaches, and which
credentials Tektona adds to its requests (`tektona egress-policy`). The
**egress settings** of the org and the project (`tektona org egress`,
`tektona project egress`) list the policies that each sandbox gets. A sandbox
without a policy reaches nothing. A secret value never enters the sandbox: the
egress gateway injects it.

**Two models.** `tektona project egress get -o json` prints `model`: `new` or
`old`. The policy file and the rules below describe the new model. An org of the
old model writes `extends`, `allow` and `deny`. There, `requests`, `inject` and
`git` go under an `https:` block. The CLI flags write the grammar of the org.

## Contents

- Commands
- A policy file
- Which policies a sandbox gets
- Secrets
- AWS: a signature, not a header
- TLS trust
- Proving a rule works
- Manifests as code

## Commands

| Task | Command |
|---|---|
| List policies | `tektona egress-policy ls [--scope project\|org\|system]`. Project, then org (`org/<name>`), then built-in (`tektona/<name>`). `ATTACH` = the list (`required`, `default`; `-` = no list) |
| Print a policy file | `tektona egress-policy get <name>` (`-o json` for the API form, with `conversion_note`) |
| Create from a file | `tektona egress-policy create [<name>\|org/<name>] -f dev.yaml [--attach required\|default]` |
| Create from flags | `tektona egress-policy create <name> --hosts <h,...> --protocols https [--ports ...] [--bearer <key>\|--basic <key>\|--header 'Name=${secret:KEY}'] [--attach ...]` |
| Add an entry or a git rule | `tektona egress-policy update <name> --hosts ... --protocols ...` or `--git-fetch github.com/acme/app` / `--git-push ...` / `--git '<host>/<path>=fetch,push,delete'` |
| Replace a policy | `tektona egress-policy update <name> -f <file>` or `tektona egress-policy apply [<name>] -f <file> --yes` |
| Check a save first | `--dry-run` on `create`, `update` and `apply`: runs every check at save and saves nothing |
| Rollout of a policy | `tektona egress-policy status <name>`: per sandbox `active`, `pending` or `stale` (org policy: org owner; project policy: project admin) |
| Delete a policy | `tektona egress-policy rm <name>`. New model: the effect stays as a deleted policy (publish an empty revision first to remove it). Old model: refused while something uses it |
| Restore a deleted policy (new model) | `tektona egress-policy restore <id\|deleted:<id>>` |
| Your egress changes (new model) | `tektona egress-policy notifications` |
| Migrate an org (org owner) | `tektona --org <org> org egress migrate --dry-run`, then `--apply --fingerprint <f>`; `--rollback` within 14 days |
| See, compare and roll back revisions | `tektona egress-policy history <name>`; `diff <name> [--from <n>] [--to <n>]` (default: the last change); `rollback <name> --to-revision <n>` (saves the old content as a new revision, after the checks at save) |
| Read the egress settings | `tektona project egress get` / `tektona org egress get` |
| Change a list | `tektona project egress add\|rm policies.default <policy>...`, `set policies.required <policy>...`, `unset <key>`; org entries take `--except-project <project>` (repeat) |
| Other settings keys | `allow_only` (old model only), `git.add_access` (`none\|fetch\|push`), `inline` (`off\|access\|own_credentials`), `member_hosts` |
| Sandbox blocks (new model) | `tektona sandbox egress add\|inject\|block <sandbox> <host>... --protocols ...` (`block --all-protocols`; `--require-ready`); `add --bearer` opens and injects a personal secret, `inject` injects only |
| Policies of a sandbox | `tektona sandbox egress ls <sandbox>` |
| Attach / detach on a sandbox | `tektona sandbox egress attach\|detach <sandbox> <policy>...` (applies in about 5 s) |
| Show the rules of a sandbox | `tektona sandbox egress inspect [<sandbox>] [--type network\|git\|dns\|inject] [--host <host>]` (`inject`: readiness of each secret item, new model); without a sandbox, a new sandbox of the project with the create flags (`--template`, `--egress-policy`, `--no-default-egress-policies`, repository flags) |
| Latest gateway decisions | `tektona sandbox egress decisions <sandbox> [--limit N]`: the latest refusals, with policy, revision and code; `--follow` prints each decision, allowed or refused, from now on |
| Test one request | `tektona sandbox egress test [<sandbox>] <url> [--method M] [--header 'N: v']`, or `git fetch\|push\|delete <host/owner/name> [<ref>]`, or `tcp\|udp <host>:<port>`; `--with`/`--without <policy>` for the test only. Sends no traffic |
| Check a file before the save | `tektona egress-policy test -f <file> [<request>] [--project <p>]` |
| Repositories of a sandbox | `tektona sandbox git-repository ls\|add\|rm <sandbox> [<ref>[=fetch\|push]]...` (alias `git-repo`); `rm --upgrade-set` removes the upgrade mark |
| Set a secret (upsert; value via stdin) | `tektona secret set <key> [--scope project\|personal\|org] [--projects all\|<p,...>] [--destination host:443]... \| [--for <policy>]` |
| Confirm an org secret (org admin) | `tektona secret confirm <key> [--yes]` |
| Hosts a policy wants and a secret refuses | `tektona secret pending`; `pending confirm <key> [<host:port>...] --scope <s>` |
| Set an AWS credential (secret key via stdin) | `tektona secret set <key> --type aws --aws-access-key-id AKIA...` (both halves rotate together) |
| Set a Basic credential (password via stdin) | `tektona secret set <key> --type basic --username <name>` (both halves rotate together) |
| List secrets (keys only) | `tektona secret ls [folder] [--query TEXT] [--scope all\|project\|personal\|org]` |
| Delete a secret | `tektona secret rm <full-key> [--scope ...]` |
| List, rotate or retire sealing keys | `tektona project sealing-key ls\|rotate\|retire <keyId>` (alias `sk`); `tektona org sealing-key ...` for the org key. Rotate and retire need admin |

`tektona egress-network-policy`, `tektona egress-proxy-profile`,
`tektona sandbox egress-proxy-profile` and the create flags
`--egress-network-policy`, `--egress-proxy-profile` and `--egress-proxy` no
longer exist. They fail and name the replacement.

A reference is a bare `<name>` (the project policy, then the org policy),
`project/<name>`, `org/<name>` or `tektona/<name>` (built-in: `tektona/dev`,
`tektona/open`). `tektona/open` reaches every public host on every protocol and
port, so code in the sandbox can send data anywhere.

## A policy file

```yaml
apiVersion: tektona.ai/v1
kind: EgressPolicy
metadata:
  name: dev                     # no scope in the file: the command picks it
  description: GitHub API, PyPI and the team database.
spec:
  include: [tektona/dev]        # optional, live and transitive
  endpoints:
    - hosts: [api.github.com]
      protocols: [https]        # required. https = port 443; http = port 80
      access: allow             # allow | block; without it the block opens nothing
      inject:
        - bearer: project:github-token          # Authorization: Bearer <value>
    - hosts: [pypi.org, files.pythonhosted.org]
      protocols: [https]
      access: allow
    - cidrs: [10.20.0.0/16]
      protocols: [tcp]
      ports: [5432]             # tcp and udp need ports
      access: allow
    - hosts: [github.com]
      protocols: [https]
      requests:
        - git:
            repos: [kubernetes/kubernetes]
            operations: [fetch]                    # fetch, push, delete
      access: allow
    - hosts: [gist.github.com]
      protocols: [http, https, tcp, udp]
      ports: ["*"]
      access: block
```

- `inject` forms: `bearer: KEY`, `basic: KEY` (a `basic` secret),
  `awsSigv4: { secret, region, service }` (an `aws` secret),
  `headers: { Name: "${secret:KEY}" }`. An item has no filter of its own: the
  block `requests` scope it. `required: true` or `optional: true`, never both.
  All headers of one item go together. `placeholder: { env, value }` gives the
  sandbox a variable whose text Tektona replaces. A `github_app` secret cannot be
  injected.
- Flags in the new model write blocks. `--methods`/`--paths` limit only their own
  block (the CLI warns); use `require.requests` in a file to limit a host.
  `update` adds blocks and changes none. `--extends` writes `include`.
- The secret needs `destinations`, or its value is never sent.
- `require`: `requests`, `git`, `identity: { secrets: ["org:x"] }`,
  `inspection: {}` in a block; `destinations`, `inspection`, `requests`, `git` at
  the top level. `require` opens nothing; traffic that cannot be checked is refused.
- Secret references: `KEY` (personal, then project, then org), `personal:KEY`,
  `project:KEY`, `org:KEY`, `shared:KEY` (project, then org).
- `protocols` lists `https`, `http`, `tcp`, `udp`; `"*"` is refused (422).
- A name that a `tcp` or `udp` entry covers (exact or `*.suffix` host) resolves
  to a bound address `198.18.x.y` in the sandbox; the gateway decides by the
  name. TLS and HTTP there must name the host. Tools with an SSRF guard can
  refuse it. `*` keeps real addresses. `tektona sandbox egress inspect --type dns`
  shows the binding of each name.
- `tektona/dev` is `https` and `http` only. Git over SSH needs its own policy:
  `{hosts: [github.com], protocols: [tcp], ports: [22]}`.
- `hosts` reach public addresses only. `privateCidrs: [<range>]` on a grant lets
  its names resolve into a private range.
- Git: a `requests` git item grants git for repositories; `require.git` limits it
  (use it to limit push). `push` changes branches only; `pushRefs` names other refs.
- `inspect: false` on a block: the client pins the certificate.
- A block always wins; requirements all apply. Conflicts across policies fail
  closed at runtime, and the impact report of a save shows them. A save never
  fails because of a consumer.
- ICMP is refused. A `tcp` grant passes TLS and HTTP unread.
- Request header conditions: `headers: { name: { present: false } }` or
  `{ values: [a, b] }`.

## Which policies a sandbox gets

The `required` policies, plus the `default` policies (unless
`--no-default-egress-policies`), plus each `--egress-policy <name>` (repeat):

```sh
tektona sandbox create go-dev                                   # required + default
tektona sandbox create go-dev --egress-policy tektona/open      # + tektona/open (every public host)
tektona sandbox create go-dev --no-default-egress-policies --egress-policy jira
tektona sandbox create go-dev --git-repository app --git-repository docs=fetch
```

A writer attaches every policy that the project can see: a project policy, an
org policy or a built-in one. `require.destinations` of a required policy limits
the hosts. A guardrail is a `required` policy with `access: block` or `require`.
`detach` refuses a `required` policy. A policy change reaches running sandboxes in about 5 seconds, with no recreate.

A template names the policies of its build sandbox in `spec.build.egressPolicies`
(no `default` policy applies there).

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
change every policy that names the old key, then `rm` the old one. A reference names the full key:
`payments/live/api-key` or `project:payments/live/api-key`.

`set` is an upsert: a new key is created, an existing one has its value rotated
in place, live on running sandboxes within seconds and with no recreate.

Scopes run `personal` (only sandboxes you own) → `project` (everyone on the
project) → `org` (every project in the org). A bare `KEY` reference resolves
most-specific-first, so a personal value shadows a shared one with no policy change.
A sandbox uses an org secret only when the secret lists its project:
`tektona secret set <key> --scope org --projects all|shop,billing`, or later
`tektona secret projects <key> all|shop,billing|""` (keeps the value). In the new
model an org secret also needs `--destination` and `tektona secret confirm`, and
every secret needs destinations (old model: optional, enforced when set).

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

An `inject` rule with `awsSigv4` in a policy file (no CLI flag writes it):

```yaml
    - hosts: [search-logs.eu-central-1.es.amazonaws.com]
      protocols: [https]
      access: allow
      inject:
        - awsSigv4: { secret: aws-logs, region: eu-central-1, service: es }
```

`service` is the AWS service name in the signing scope: `es` for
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

- **The grant opens the host, not the item.** Keep the host list narrow. (Old
  model: the entry that holds the rule allows the host.)
- **Presigned URLs and signed upload forms are refused** on a signed host. A
  `multipart/form-data` POST must be at most 10 MiB, in the standard form.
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

## TLS trust

A rule rewrites a header inside an HTTPS request, so the proxy terminates TLS for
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

## Proving a rule works

First run `tektona sandbox egress test <sandbox> <request>`: it shows each step
of the gateway for that request and sends no traffic. Then call an endpoint that **requires** auth, and send a deliberately wrong key. It
succeeds from the sandbox and fails from your laptop. An unauthenticated endpoint
answers 200 either way, so it proves nothing.

## Manifests as code

Manage your project with checked-in configs: keep egress policies and sealed
secrets in YAML in git. Apply the files with
`tektona manifest apply`. Write live state to files with `tektona manifest export`.
Write commented starter files with `tektona manifest init`. Keep secrets in git as
sealed `Secret` documents. Aliases: `i` for `init`, `import` for `apply`, `ex` for `export`.

```sh
tektona manifest init egress-policy dev                    # ./dev.egress-policy.tektona.yaml; short: tektona manifest i ep <name>; no login
tektona manifest export --scope all --dir egress/          # egress/<scope>/<name>.egress-policy.yaml, one directory per scope
tektona manifest apply -f egress/project/ --scope project --dry-run   # plan: create/update/delete/unchanged per resource
tektona manifest apply -f egress/org/ --scope org [--prune]           # --prune deletes what the files do not name (see below)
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
delete every generic and aws org secret that the input does not name. `--scope org` does the
same for the org policies. Other projects use them too. Keep the
org documents in one file or directory, and prune them only from there.

`-f` takes a file, a directory (recursive) or `-` for stdin. Each document has
`apiVersion: tektona.ai/v1`, `kind` (`EgressPolicy` or `Secret`), `metadata` and `spec`.
Keys use camelCase. An `EgressPolicy` document is a policy file and names no scope:
`apply --scope org|project` picks it (default `project`). A file in a directory named `org`
or `project` must match `--scope`. `export --dir` does not delete old files.
`apply` refuses the kinds `EgressNetworkPolicy` and `EgressProxyProfile`, which no longer exist:
run `tektona manifest export --scope all --dir <dir>` and commit the result in their place.
Without `--prune`, `apply` never deletes a policy, and an update replaces the whole policy.
With `--prune`, `apply` also deletes the resources the files do not name. The API refuses to
delete a policy that a sandbox holds, that a list names, or that another policy extends.
That is the old model. In the new model, the delete succeeds and leaves a deleted policy.
A text field keeps the text as you write it, quoted or not: `010`, `1.0` and `yes` stay text. A null list item and a tag other than `!!str` are errors.
An update replaces the whole policy with the document, so an entry that the file leaves out goes away. The plan shows one row per resource.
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
tektona manifest apply --no-input -f egress/project/ -f secrets.tektona.yaml --dry-run
tektona manifest apply --no-input -f egress/project/ -f secrets.tektona.yaml --yes
```

- Name each file or directory with `-f`. Do not use `-f .`: it reads every YAML file of the
  repository, and a file that is not a manifest (a CI config, for example) stops the run.
- Run `--dry-run` first, and stop the job when the plan is wrong. Without `--yes`, a plan with a
  change stops the whole run in CI, with no change.
- Add `--prune` only when a person reviewed the dry run of that prune.
- The key needs project admin for project documents and policies, writer for personal
  documents, and org Owner or Admin for org documents and org policies.
