# Secrets and sandbox egress

A destination limits where Tektona can send a secret. It grants no access and adds no header.
A policy grants access. Its `http.inject` list tells the gateway which credentials to add.
Trust the upstream first. It receives the credential and can disclose it.

## Private addresses

In org and project policies, exact names, `*.corp.example` and `*` allow private DNS answers by default.
With `*`, any DNS name can point to a private service.
To limit private DNS answers, set `privateCidrs: [10.20.0.0/16]` on the `hosts` entry.
For public addresses only, set `privateCidrs: []`.

For direct access to a private IP, use a separate `cidrs` entry with TCP or UDP ports.
For example, this policy allows TCP port 5432 on one address:

```yaml
apiVersion: tektona.ai/v1
kind: EgressPolicy
metadata: {name: internal-db}
spec:
  allow:
    - cidrs: [10.20.0.5/32]
      tcp:
        ports: [5432]
```

`tektona/open` and sandbox inline policies allow public addresses only.
Guardrails still apply.

## Test a personal Anthropic key

Use Bash, jq and a fresh directory in a test project. This example needs project Admin for the shared policy.
A Writer can use the [inline alternative](#change-one-sandbox) on their own sandbox.
Each owner who attaches the shared policy uses their own personal key.

Check the context and both names first. Stop on any error or if either name exists.
Both `secret set` and `manifest apply` can overwrite data. Use a project with no concurrent edits.

```bash
tektona ctx show
tektona secret ls --scope personal --query anthropic
tektona egress policy ls
```

Supply `ANTHROPIC_API_KEY` from your local secret store. Keep shell traces off.
Run each block in the same shell. Stop if a command fails or the result differs.

```bash
set +x
printf '%s' "${ANTHROPIC_API_KEY:?}" | tektona secret set anthropic --scope personal \
  --destination api.anthropic.com:443 --no-input
tektona secret describe anthropic --scope personal -o json
```

Check the destination. Quote the delimiter to keep the secret reference literal.
This test permits only the model list.

```bash
cat > anthropic.yaml <<'POLICY'
apiVersion: tektona.ai/v1
kind: EgressPolicy
metadata: {name: anthropic-test}
spec:
  allow:
    - hosts: [api.anthropic.com]
      http:
        schemes: [https]
        requests: [{methods: [GET], paths: [/v1/models]}]
        inject:
          - headers:
              x-api-key: '${secret:personal:anthropic}'
POLICY
```

Check the host, method, path and secret reference. Then attach the policy to a new sandbox.

```bash
tektona manifest apply --filename anthropic.yaml --dry-run
tektona manifest apply --filename anthropic.yaml --yes
ID=$(tektona sandbox create tektona/sandbox-base \
  --egress-policy anthropic-test -o json | jq -er .id)
tektona sandbox egress get "$ID"
tektona ssh "$ID" -- 'curl -sS -o /dev/null -w "%{http_code}\n" -H "anthropic-version: 2023-06-01" https://api.anthropic.com/v1/models'
```

Expect HTTP 200. Never send the key to the sandbox or use an echo service.
For 401, check the key and the injection.
For 403, check [gateway decisions](#diagnose-a-refusal) before provider permissions.
For TLS errors, check [CA trust](#tls-trust).

Delete only resources that this test created. Check that nobody else uses the policy or key.

```bash
tektona sandbox delete "${ID:?}" -y
tektona egress policy rm anthropic-test
tektona secret rm anthropic --scope personal
```

## Change one sandbox

For a sandbox name or full ID, use `tektona sandbox egress ls "$ID"` to check the order.
Use `tektona sandbox egress add "$ID" npm-registry` or `tektona sandbox egress add "$ID" --set frontend-dev`.
New entries go last. Use `--position 1` to insert or move an entry to the lowest priority.
Use `rm` instead of `add` to detach a policy or set. On a conflict, read the list again before another edit.

A Writer or Admin with sandbox write access can replace its egress block.
Export it first with `tektona sandbox egress get "$ID" > current.yaml`.
Keep the revision, entry IDs and all grants that you still need.
On a conflict, export again. Use `sandbox egress apply --force` only if the user wants to replace all intervening edits.
This example shows the block format. Omit the outer `spec`.

```yaml
policies:
  - set: model-tools
  - policy: org/docs
inlinePolicy:
  allow:
    - hosts: [api.anthropic.com]
      http:
        schemes: [https]
        requests: [{methods: [GET], paths: [/v1/models]}]
        inject:
          - headers: {x-api-key: '${secret:personal:anthropic}'}
inlineGuardrail:
  destinations:
    - deny: {hosts: [example.com]}
```

For the Writer test, store the personal key as above. Use the same sandbox creation command without `--egress-policy anthropic-test`.
Export the new sandbox block.
Add only `inlinePolicy` to its export.
Run `tektona sandbox egress apply "$ID" -f current.yaml`. Repeat the HTTP check. Skip shared policy cleanup.

Inline injection accepts exact hosts and personal secrets only. Inline guardrails accept only `destinations`.
An entry without an ID counts as new. An edit makes you its author.
Check warnings for partial or full suspension. If another user removes a guard, review the new access.
Only the owner can confirm a suspended injection with `--confirm-inject <entry-id>` on sandbox apply. Repeat the flag per entry.

## Shared policies, sets and guardrails

Use `tektona egress p` for `tektona egress policy` and `tektona egress ps` for `tektona egress policy-set`.
The `policy init`, `policy-set init` and `guardrail init` subcommands of `tektona egress` use the same local generator as `tektona manifest init`.

Project Admins manage project objects. Org Owners and Admins manage org objects.
Preview with `tektona manifest apply --filename FILE --dry-run`. Check the target before you use `--yes`.
Use `--reason "Explain the change"` to record a reason. Apply each approval separately.
For an org, set `metadata.scope` to `org/ORG`. For a project, use `project/ORG/PROJECT` or omit the scope.

A set includes policies only. Plain names select the document level. Use `org/name` or `tektona/name` across levels.

```yaml
apiVersion: tektona.ai/v1
kind: EgressPolicySet
metadata: {name: model-tools}
spec:
  include: [anthropic-test]
```

Policy grants add up. Platform, org, project and sandbox guardrails all restrict access.
Every ceiling (`allowOnly`) and condition (`require`) must pass. Any enforced `deny` blocks access.
Review the full export before you save. A save replaces the entire guardrail at that level.

```yaml
apiVersion: tektona.ai/v1
kind: EgressGuardrail
spec:
  destinations:
    - deny: {hosts: [example.com]}
      mode: audit
```

**Safe updates.** Use `get` to inspect policies, sets and guardrails. Before an edit, export the latest YAML with one of these commands.

```bash
tektona manifest export egress-policy api > api.yaml
tektona manifest export egress-policy-set frontend > frontend.yaml
tektona manifest export egress-guardrail > guardrail.yaml
```

For a sandbox block, use `tektona sandbox egress get "$ID"` instead.
Keep `# revision: N` and each `id`. Without the comment, the CLI reads the latest revision and can overwrite concurrent edits.
On HTTP 409, export again. Reconcile the changes and repeat the tests before another apply.

- Use `tektona egress policy ls`, `get REF`, `history REF [REVISION]` or `rm REF`. Substitute `policy-set` for sets.
  History with a revision shows the diff. Deletion leaves the last revision on prior references.
  To revoke a policy, apply `spec: {}` first. Detach a set before deletion.
- Filter `tektona egress policy ls` with `--scope project|org|system`. Omit the flag for all visible policies.
- Use `tektona egress guardrail get` or `history [REVISION]` with `--level project|org|system`.
  Org members can read the system guardrail. Only the operator can change it.
- Use `tektona egress guardrail stats --level project --days 7` for refusals, audit matches and exceptions.
  Admins can select project or org and 1–90 days.

## Grants at creation

A new sandbox gets only the sets and policies that its create names. Sets go before policies.
Repeat `--egress-policy-set NAME` and `--egress-policy NAME` at creation.
A template grants no sandbox access. Guardrails always apply.
[Template builds](templates.md) use `spec.build.egressPolicies` only.

## Diagnose a refusal

- Run `tektona sandbox egress monitor "$ID" --limit 20` for recent refusals, resets and audit events.
  The default is 50, maximum 500. Tektona retains records for 14 days.
  For live allows and refusals, start `--follow` before the retry. Use `--wide` for the exact code, request, policy revision, guardrail rule and item ID.
  Allow about five seconds for changes. For repeated DNS refusals, wait 60 seconds.
- For `credential_missing`, check the owner, scope and key. For `credential_not_permitted`, check every host and HTTPS port in the entry.
  Split entries if the secret covers only some hosts. Check the request limits and org project list.
  Run `tektona secret pending --scope personal`. Only after you verify the host, run
  `tektona secret pending confirm anthropic api.anthropic.com:443 --scope personal`.
  This expands the destination list. It adds no policy.
- Check `tektona egress approval ls --level project`. Level admins can select project or org.
  With sandbox write access, substitute `--sandbox "$ID"` for `--level`. Add `--all` for past entries.
  To approve, apply the narrow policy change or guardrail exception with `--reason "approved #12"` and retry the request.
  To reject, use `tektona egress approval reject 12 --level project --reason "Untrusted host"`.
  Open entries expire after seven days. Rejection suppresses that destination for that queue owner for seven days.

## Secret types and lifecycle

Use `tektona secret set KEY --scope SCOPE --type TYPE` with the value on stdin.
Project Writers and Admins manage their personal secrets. Project Admins manage project secrets (the default scope).
Org Owners and Admins manage org secrets. A new org key permits no project unless you pass `--projects all` or a list like `--projects shop,billing`.
Use `tektona secret projects KEY shop,billing` to replace the list without rotation. Use `""` to clear it.

In project policies, a bare key selects personal, then project, then eligible org.
`shared:KEY` skips personal. Prefix a key with `personal:`, `project:` or `org:` to fix its scope.
After transfer, personal references use the new owner.

| Type | Stdin and options | HTTPS injection |
|---|---|---|
| `generic` (default) | Token | `bearer: KEY` or a header template as above |
| `basic` | Password and `--username NAME` | `basic: KEY` |
| `aws` | Secret access key and `--aws-access-key-id ID` | `awsSigv4` below |
| `github-app` | PEM private key and app and installation IDs | [Git credential only](git.md#github-app) |
| `oauth2-client-credentials` | Client secret, `--client-id ID` and `--token-url URL` or `--entra-tenant TENANT` | `bearer: KEY` |
| `oauth2-refresh-token` | Dedicated refresh token and `--client-ref org:app`, or public client `--client-id ID --token-url URL` | `bearer: KEY` |

- Repeat `--destination host:443` for the complete list. A new secret without destinations cannot supply an HTTP header.
  Rotation preserves omitted destinations and org projects. For Basic and AWS, rotate both parts together.
  Tektona stops use of the old version within 60 seconds.
- Use `tektona secret ls [folder]` for one level or `--query TEXT` across folders.
  Use the full key, such as `payments/live/token`, for `set`, `describe`, `history`, `refresh` and `rm`.
  Specify the scope. Check `describe -o json` for destinations and state.
- For OAuth, repeat `--oauth-scope SCOPE`. For an app that only supports refresh tokens, use `--no-client-credentials-grant` on its client secret.
  `set --dry-run` stores nothing but can contact the provider. It excludes refresh tokens, `--projects`, `--destination` and `--verify`.
  `--verify best-effort` permits a save when the provider is unreachable.
  Use `tektona secret ls --attention` for renewal failures. After a provider fix, use `tektona secret refresh KEY` for OAuth or GitHub Apps.
  A client without its own grant cannot refresh. For a refresh token conflict (409), retry after one minute.
  Check `tektona secret history KEY --limit 20` for changes and token exchanges. Only secret managers can use `--verbose` for provider details.
- Use `required: true` on an inject item to require its application. With `optional: true`, a missing secret permits a request without that item.
  Never put a credential in fixed header text.

### AWS SigV4

Use a long-term `AKIA` key. Tektona does not accept temporary `ASIA` credentials.
Check for an unused project key first.

```bash
printf '%s' "${AWS_SECRET_ACCESS_KEY:?}" | tektona secret set aws-logs --type aws \
  --aws-access-key-id "${AWS_ACCESS_KEY_ID:?}" --destination search-logs.eu-central-1.es.amazonaws.com:443
```

The gateway signs each request. Match the destination, region and service to the endpoint.
Apply this policy and attach it with `--egress-policy logs-test`.

```yaml
apiVersion: tektona.ai/v1
kind: EgressPolicy
metadata: {name: logs-test}
spec:
  allow:
    - hosts: [search-logs.eu-central-1.es.amazonaws.com]
      http:
        schemes: [https]
        inject:
          - awsSigv4: {secret: 'project:aws-logs', region: eu-central-1, service: es}
```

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
tektona ssh "$ID" -- tektonactl ca cert            # print the live CA, then import it
```

## Manifests as code

`tektona manifest apply` manages sealed secrets, policies, sets and guardrails. Use `--prune` only for secrets.
It skips `SandboxTemplate`. Use `tektona template build run` for templates.
For a new resource, choose one starter command. Review the example rules and references before you apply the file.

```bash
tektona manifest init egress-policy npm-registry
tektona manifest init egress-policy-set frontend-dev
tektona manifest init egress-guardrail
```

For an existing project, export the egress files to a new directory. Use `--scope org` for the organization.

```bash
tektona manifest export --scope project --dir infra/
tektona manifest apply --filename infra/ --dry-run
```

Directory exports omit revision comments. For concurrent edits, export one resource and keep its revision comment.
Apply checks the plan before the first write. If a write fails, earlier changes remain in effect.
Keep live sandbox edits separate. Use `tektona sandbox egress apply` for those edits.

Choose one source per key. A direct `secret set` can make a manifest stale.
Use a fresh filename and an unused key. Seal for the target context and scope.

```bash
printf '%s' "${VALUE:?}" | tektona manifest init secret payments/stripe --no-input --scope project
```

Under `spec`, add `destinations: [{hosts: [api.stripe.com], ports: [443]}]`.
Use `destinations[].requests` for rules that apply only to that host and port.
For different rules on different hosts, use separate destinations. Secret-wide `requests` adds a limit to all destinations. For org secrets, add `projects` (a list or `all`).
Attach a separate policy for injection. Commit only sealed values.

```bash
tektona manifest apply --no-input -f payments-stripe.secret.tektona.yaml --dry-run
# After plan review
tektona manifest apply --no-input -f payments-stripe.secret.tektona.yaml --yes
```

- To rotate, pipe the new value to `tektona manifest seal payments-stripe.secret.tektona.yaml payments/stripe --no-input`.
  For AWS, pass `--aws-access-key-id ID` with the new secret key. Repeat the plan and apply.
- Empty stdin at init creates a placeholder. Seal it before apply.
  For keys, use `tektona project sealing-key ls` or `tektona org sealing-key ls`. Admins can `rotate` or `retire KEY_ID`.
- Check every plan. A newer stored value gives `refused` unless you allow rollback with `--allow-rollback`.
  An unreadable personal document gives `skipped`. An unreadable org or project document stops apply.
- Repeat `-f` for files or directories. Review a dry run with the exact flags before any prune.
  `--prune` deletes unnamed generic and AWS secrets. One org document extends deletion to the whole org.
  `--include-personal` extends prune to personal secrets and makes a skipped personal document an error.
