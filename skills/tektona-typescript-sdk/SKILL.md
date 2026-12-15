---
name: tektona-typescript-sdk
description: Use when Tektona is driven from TypeScript or JavaScript code with the `@tektona/sdk` package, rather than from a shell. Covers the `Tektona` client and its scope, sandboxes created from code, sandbox templates (create, build, logs, tags, versions, org and platform references), processes and their streamed output, files, git and file watches (`sandbox.files`, `sandbox.git`), preview URLs, SSH and VNC access tokens, secrets, sandbox egress policies, secret injection, Git access and decisions, pagination, and typed errors. For the `tektona` command line, use the `tektona-cli` skill instead.
---

# Tektona TypeScript SDK

## Overview

`@tektona/sdk` is the official TypeScript client for the Tektona API. It runs on
Node.js (>= 22), Bun and Deno. Use it to drive sandboxes from your own code — a
service, a worker, an agent harness, a test suite — instead of the CLI.

The client constructor reads `process.env` unconditionally, so an edge runtime
needs a `process` shim as well as `fetch`.

The package is alpha. The API can change before `1.0`.

**RELATED SKILLS:** Use `tektona-cli` for shell work — one-off sandbox
management, `tektona ssh` and file copy. Use `tektonactl` for computer use *inside* a sandbox.

## Secrets and sandbox egress

Sandbox code can read `env`. Use it only for public configuration.
A secret's `destinations` limit where its value can go. They grant no access and add no headers.
An `allow` item grants access. Its `http.inject` tells the gateway which headers to add.

**Test a personal Anthropic key.** Use a project Writer or Admin account and an unused personal key name `anthropic`.
Set `TEKTONA_API_KEY`, `TEKTONA_ORG`, `TEKTONA_PROJECT` and `ANTHROPIC_API_KEY` on your computer.
Run this ES module with the SDK and a template that includes curl.
Expect HTTP 200 for `GET /v1/models` and 403 with `access_denied` for `GET /`.
The script deletes the test sandbox and personal secret even if a check fails.

```ts
import { Tektona } from '@tektona/sdk'

const tek = new Tektona()
const value = process.env.ANTHROPIC_API_KEY
if (!value) throw new Error('Set ANTHROPIC_API_KEY on the host')
const hosts = ['api.anthropic.com']
const secret = await tek.secret.create({
  key: 'anthropic', scope: 'personal', type: 'generic', value,
  destinations: [{ hosts, ports: [443] }],
})
try {
  const sandbox = await tek.sandbox.create({
    template: 'tektona/sandbox-base',
    default_egress_policies: false,
    template_egress_policies: false,
    egress: {
      inline_policy: {
        allow: [{ hosts, http: {
          schemes: ['https'],
          requests: [{ methods: ['GET'], paths: ['/v1/models'] }],
          inject: [{ headers: { 'x-api-key': '${secret:personal:anthropic}' } }],
        } }],
      },
    },
  })
  try {
    if (sandbox.state !== 'running') throw new Error('Sandbox not ready')
    for (const [path, expected] of [['/v1/models', '200'], ['/', '403']] as const) {
      const result = await sandbox.process.run(
        `curl -s -o /dev/null -w '%{http_code}' --max-time 15 -H 'anthropic-version: 2023-06-01' https://api.anthropic.com${path}`,
      )
      console.log(path, result.exitCode, result.stdout.trim()) // curl prints only the HTTP status
      if (result.exitCode !== 0 || result.stdout.trim() !== expected) {
        throw new Error(`Unexpected result for GET ${path}`)
      }
    }
    for (let i = 0; i < 10; i++) {
      const rows = await sandbox.listEgressDecisions({ limit: 20 })
      if (rows.some(d => d.host === hosts[0] && d.path === '/' && d.code === 'access_denied')) break
      if (i === 9) throw new Error('No matching gateway refusal')
      await new Promise(resolve => setTimeout(resolve, 1000))
    }
  } finally {
    await tek.sandbox.delete(sandbox.id)
  }
} finally {
  await tek.secret.delete(secret.id, { scope: 'personal' })
}
```

Keep the header template in single quotes. Never log keys, request headers or response bodies.
Inline injection accepts only exact public hosts and personal secrets of the sandbox owner.
For a project secret, ask a project Admin to configure a named policy with an injection rule.

**Choose grants at creation.** For example, use these fields in `tek.sandbox.create` with an accessible policy and set.

```ts
const sandbox = await tek.sandbox.create({
  template: 'tektona/sandbox-base',
  egress: {
    policies: [{ policy: 'org/shop-api' }, { set: 'shop-client' }],
    inline_guardrail: {
      destinations: [{ deny: { hosts: ['example.com'], http: { schemes: ['http:80'] } } }],
    },
  },
})
```

- Use one `policy` or `set` per entry. Bare names select project objects. Use `org/name` for org objects and `tektona/dev` for the built-in development policy.
- Explicit grants add to defaults and template grants. Both switches default to `true`. Set `default_egress_policies: false` to omit org and project defaults. Set `template_egress_policies: false` to omit template grants.
- Guardrails still apply. An `inline_guardrail` can only restrict destinations through `deny`, `allow_only` or `require`. Inline grants cannot open private networks or grant Git repository access.
- Use `tektona egress` or the HTTP API for policy, set and guardrail management and simulation. To read or replace sandbox egress, use `tektona sandbox egress get` or `apply`, or the API. The SDK lacks these methods.

**Check a refusal.** Match the host, port, path and code.
Both `sandbox.listEgressDecisions({ limit: 20 })` and `tek.sandbox.listEgressDecisions(id, { limit: 20 })` return recent refusals, resets and audit hits, newest first.
History spans 14 days. For live allows and refusals, start `tektona sandbox egress decisions ID --follow` before the request.
Allow a few seconds for history. A DNS refusal can prevent an HTTP response.

- For `egress_not_allowed`, check the host, scheme and port. For `access_denied`, check the method and path.
- For `credential_missing`, check the owner's personal key. For `credential_not_permitted`, check the secret's destinations and request limits.
- For `egress_denied` or `egress_outside_limit`, check the guardrail with an admin. Use `tektona sandbox egress get ID` to check for suspended entries.

## Install

```sh
pnpm add @tektona/sdk   # or npm / yarn / bun
```

Node 22 is the floor. The SDK uses the global `fetch` **and** the global
`WebSocket` — process streaming (`run`, `wait`, `attach`, `logs({follow:true})`,
`waitForPort`) opens a WebSocket. A runtime with no global `WebSocket` fails on
those calls only.

## Create a client

```ts
import { Tektona } from '@tektona/sdk'

const tek = new Tektona({
  apiKey: process.env.TEKTONA_API_KEY, // else TEKTONA_API_KEY
  apiUrl: 'https://api.tektona.ai',    // else TEKTONA_API_URL, else this default
  org: 'acme-corp',                    // else TEKTONA_ORG
  project: 'backend',                  // else TEKTONA_PROJECT
  timeoutMs: 60_000,                   // per request; default 60s
  headers: { 'X-My-Header': 'foo' },
})
```

Only `apiKey`, `apiUrl`, `org` and `project` fall back to an environment
variable. `timeoutMs` and `headers` do not — they default to 60 seconds and no
extra headers. The client is cheap and stateless: construct one per process and
reuse it.

**The SDK reads env vars only.** It does **not** read the CLI's stored key
(`~/.config/tektona/api_key`) or the repo-local `.tektona/config.json` that
`tektona ctx set` writes. A script that works after `tektona login` fails under
the SDK until you export `TEKTONA_API_KEY` (and usually `TEKTONA_ORG` /
`TEKTONA_PROJECT`). The CLI can set them from its resolved context for that
folder: run one command with `tektona env -- npx tsx main.ts`, or set them in
the current shell with `eval "$(tektona env)"`. In an agent session use `--`,
because each tool call often starts a new shell.

### Scope — org and project

Most resources live under an org and a project. Set defaults on the client and
override per call:

```ts
await tek.secret.list()                    // acme-corp/backend
await tek.secret.list({ project: 'api' })  // override this call only
await tek.org.list()                       // top-level, ignores scope
```

A scoped call with no org or project — neither per-call nor default — throws
`InvalidArgumentError` **before the network call**, naming what is missing.

## Quick reference — `@tektona/sdk`

`tek.sandbox.create` and `.get` return a `Sandbox` instance; `.list` returns a
`Page<Sandbox>`. Lifecycle, sharing and observability actions exist twice —
`sandbox.pause(…)` and `tek.sandbox.pause(id, …)` are the same call.

Three asymmetries bite:

- **`delete` is service-only.** There is no `sandbox.delete()`. Call
  `tek.sandbox.delete(id)`.
- **The sub-namespaces are instance-only.** `sandbox.process`, `sandbox.files`,
  `sandbox.git`, `sandbox.ssh`, `sandbox.vnc`, `sandbox.desktop` and
  `sandbox.preview` have no `tek.sandbox.*`
  equivalent. Get an instance first with `tek.sandbox.get(id)`.
- **Where the service does mirror them, the names differ** —
  `sandbox.ssh.access()` is `tek.sandbox.createSshAccess(id)`,
  `sandbox.desktop.start()` is `tek.sandbox.startDesktop(id)`,
  `sandbox.preview.create(port)` is `tek.sandbox.preview(id, port)`. There is no
  flat process surface at all.

| Task | Code |
|---|---|
| Create a sandbox | `tek.sandbox.create({ template, resources, env, git_repositories })` |
| Create with a request timeout | `tek.sandbox.create(body, { timeoutMs: 120_000 })` |
| Template: create / build / poll | `tek.template.create({ metadata: { name } })` / `tek.template.build({ template, build: { image, steps }, tag })` / `tek.template.getBuild(id)` |
| Template: read / list | `tek.template.get('my-app' \| 'org/my-app' \| 'tektona/desktop')` / `tek.template.list({ scope: 'org' })` |
| Template: logs, tags, versions | `tek.template.buildLogs(buildId)` / `listTags(ref)` / `listVersions(ref)` |
| Template: rename or delete | `tek.template.update(ref, { display_name })` / `tek.template.delete(ref)` (refused while a sandbox uses it) |
| Get one | `tek.sandbox.get(id)` |
| List (one page) | `tek.sandbox.list({ limit: 50, state: ['running'] })` |
| List everything | `for await (const sb of tek.sandbox.listAll()) …` |
| Include others' shared sandboxes | `tek.sandbox.list({ scope: 'shared' \| 'all' })` |
| Search the whole org | build a client with no `project` — see the note below the table |
| Delete (idempotent) | `tek.sandbox.delete(id)` |
| Pause | `sandbox.pause({ mode: 'hibernate' \| 'suspend' })` |
| Resume | `sandbox.resume()` |
| Reboot | `sandbox.reboot()` |
| Fork | `sandbox.fork({ mode: 'filesystem' \| 'full' })` |
| Resize | `sandbox.resize({ cpu: 4, memory: 8, force: true })` |
| Lifecycle config | `sandbox.getLifecycleConfig()` / `sandbox.updateLifecycleConfig({ auto_pause_after: '15m' })` |
| State history | `sandbox.listTransitions({ limit: 20 })` / `sandbox.listAllTransitions()` |
| Listening ports | `sandbox.listPorts()` |
| Egress decisions of a sandbox | `sandbox.listEgressDecisions({ limit })` (refusals, resets and audit hits) |
| Repositories of a sandbox | `tek.sandbox.listGitRepositories(id)` / `.addGitRepository(id, { repository, access })` / `.removeGitRepository(id, ref)` |
| Share / unshare | `sandbox.share({ share_type: 'use' \| 'manage' })` / `sandbox.unshare()` |
| Transfer ownership | `sandbox.transfer({ to: 'user@example.com', reason: 'handover' })` |
| SSH credentials | `sandbox.ssh.access()` → `{ url, token, ssh_host, ssh_port, ssh_ports? }` |
| VNC token | `sandbox.vnc.access({ start_desktop: true })` → `{ url, token, expires_at }` (the desktop does not start by itself) |
| Start / stop the desktop | `sandbox.desktop.start()` / `sandbox.desktop.stop()` |
| Screenshot (base64 PNG) | `sandbox.desktop.screenshot()` |
| Preview URL for a port | `sandbox.preview.create(3000, { ttl: '1h' })` |
| Revoke a preview URL | `sandbox.preview.revoke(token)` |
| Run a command, wait for it | `sandbox.process.run('npm test', { cwd: '/workspace' })` |
| Start a background process | `sandbox.process.start('npm run dev', { name: 'dev-server' })` |
| Wait for a port | `handle.waitForPort(3000, { timeoutMs: 30_000 })` |
| Tail logs | `for await (const ev of handle.logs({ follow: true, tail: 100 })) …` |
| Wait for exit | `await handle.wait()` → `{ exitCode, signal, finishReason }` |
| Stop / signal | `handle.stop({ force: true })` / `handle.signal('SIGHUP')` |
| Interactive PTY | `handle.attach({ onData })` → `{ write, resize, signal, detach }` |
| Address a process later | `sandbox.process.getByName('dev-server')` / `.getById(ulid)` |
| List processes | `sandbox.process.list({ autostart: true })` |
| Toggle autostart | `handle.setAutostart(false)` / `sandbox.process.setAutostart(ref, false)` |
| Secrets | `tek.secret.list({ folder, q, key })` / `.create(body)` / `.update(id, body)` / `.delete(id)` |
| Where a secret can go | `tek.secret.create({ ..., destinations, requests })` / `.setAuthorization(id, { destinations, requests, authorization_epoch })` (replaces both; stale epoch: `ConflictError`) |
| Destinations that wait for a secret | `tek.secret.listPendingDestinations({ scope })` |
| Secret folders | `list()` returns `Page<SecretListEntry>`: `{ kind: 'folder' \| 'secret', name, secret? }`, folders first. `entry.secret` holds the `Secret`. `folder: 'payments/live'` lists one level; `q` searches keys at every depth; `key` finds one exact key |
| Orgs | `tek.org.list()` / `.get(org)` / `.create()` / `.update()` / `.listMembers(org)` |
| Projects | `tek.project.list()` / `.get(name)` / `.create()` / `.update()` / `.delete()` |
| Projects across every org | `tek.project.listForUser()` / `.listAllForUser()` |
| Repositories | `tek.repository.list()` / `.create({ url, name })` / `.update()` / `.delete()` |
| Git credentials | `tek.gitCredential.list()` / `.create(body)` / `.update(id, body, { scope })` / `.delete(id, { scope })` |
| Registries | `tek.registry.list()` / `.get(name)` / `.create(body, { dryRun: true })` / `.update()` / `.delete()` |
| Regions | `tek.region.list()` |

**Most `list()` calls return one `Page<T>`** — `{ items, hasMore, nextCursor,
totalCount }` — and pair with a `listAll()` async iterator that walks the pages.
Three return a **plain array** and have no `listAll`: `tek.region.list()`,
`sandbox.process.list()` and `sandbox.listPorts()`. Reading
`.items` off the array-returning ones gives `undefined`.

`sandbox.list` needs an org and narrows to a project when one is set. A per-call
`project` **overrides** the client default, but it cannot clear it — passing
`project: undefined` falls back to the client's project. For an org-wide list,
construct a client with `org` only.

## snake_case bodies, camelCase options

The rule is mechanical:

- **A request body is the wire type — snake_case.** `auto_pause_after`, `share_type`, `start_desktop`, `max_log_bytes`.
- **SDK-owned options and instance fields are camelCase.** `timeoutMs`,
  `preventAutoPause`, `timeoutSeconds`, `maxLogBytes`,
  `nextCursor`, `hasMore`.

```ts
const sandbox = await tek.sandbox.create({
  template: 'tektona/desktop',
  auto_pause_after: '15m',                // body → snake_case
  resources: { cpu: 2, memory: 4, disk: 20 },  // cores, GiB, GiB
})
```

Getting it wrong fails loudly, in one of two places. A body written **inline** as
an object literal gets TypeScript's excess-property check, so
`autoPauseAfter` does not compile and the error names the correct field.
That check does not fire when the body arrives as a **variable**, and there is no
compiler at all in plain JavaScript — but the API schema sets
`additionalProperties: false`, so the request is rejected with **422** and the
SDK raises `InvalidArgumentError` naming the offending field.

Nothing is silently dropped. Read a 422 on create as a field-name question.

Process options are the exception that proves the rule: `run`/`start` take
SDK-owned camelCase options (`preventAutoPause`, `onHibernate`,
`timeoutSeconds`, `maxLogBytes`) and the SDK maps them onto the wire body.

## Choosing a template

`create` takes a `template` reference, and never an image. A template is an
image, optional build steps and sandbox defaults. A build of it makes a
**version**, which never changes. A **tag** points at one version, and moves.

A reference carries a scope and a name: `tektona/desktop` for a template Tektona
provides (system), `go-dev` for one in the current project, `org/go-dev` for one
every project in the organization can use. Add `:<tag>` to pick a tag; no tag
means the `default` tag. A version id in the tag position
(`go-dev:01JABC…`) pins one exact version.

**Use `tektona/desktop` unless the user names another template.** Use
`tektona/sandbox-base` only for headless work (CI, servers, batch jobs): it is
smaller and has no desktop. Both use the current Ubuntu LTS (26.04) and **boot with systemd**:

```text
tektona/desktop         tektona/sandbox-base plus an X11 desktop and Chrome — for VNC
tektona/sandbox-base    headless: agent, CI, and server work
```

Both ship Claude Code, Codex and opencode on the `PATH`, Node 22 LTS, git,
Python 3 with pipx, and a build toolchain.

To start from an OCI image of your own, build a template from it first with
`tek.template`. `create` makes an empty template; `build` makes a version from
an image and optional steps, and returns when the build is queued:

```ts
await tek.template.create({ metadata: { name: 'my-app' } })
let build = await tek.template.build({
  template: 'my-app',
  build: {
    image: 'ghcr.io/acme/my-app:1.4.0',
    egress_policies: ['tektona/dev'],
    steps: [{ name: 'tools', run: 'apt-get update && apt-get install -y ripgrep' }],
  },
  sandbox: { egress_policies: ['shop-api'], default_egress_policies: false },
  tag: 'default',            // the tag that moves when the build succeeds
})
while (!['succeeded', 'failed', 'cancelled'].includes(build.status)) {
  await new Promise((r) => setTimeout(r, 5000))
  build = await tek.template.getBuild(build.id)
}
if (build.status !== 'succeeded') throw new Error(build.status)
const sandbox = await tek.sandbox.create({ template: 'my-app' })
```

Use an available project policy in place of `shop-api`.
`build.egress_policies` governs build steps only. Omission selects `tektona/open`. An empty list grants no build access.
`sandbox.egress_policies` supplies grants to new sandboxes. Neither list accepts sets.
A bare build policy name uses the target scope. A bare sandbox policy name selects the project policy.
If the version disables defaults, sandbox creation cannot restore them.

A build without `tag` moves no tag; reach its version with `my-app:<version-id>`.
For an org template, pass `{ scope: 'org' }` to `create` and `build`, and name it
`org/my-app` everywhere else. Every call that takes a template name also takes a
reference: `tek.template.get('org/my-app')`, `tek.template.get('tektona/desktop')`.
`tektona/` templates are read-only. A **private** image needs a registry
credential — `tek.registry.create(body)`, with `{ dryRun: true }` to test the
connection without saving. A build that fails on the pull usually has a registry
endpoint or namespace mismatch.

## Common workflows

**Create a sandbox and be sure it is running.** `create` sends `wait=true`, so it
blocks server-side for up to 30 seconds and normally returns a `running`
sandbox. It is **not guaranteed**: a slow start returns the sandbox before
`running`. There is no `wait()`
helper — poll `get`:

```ts
import { SandboxState } from '@tektona/sdk'

// Only these three lead to running. Anything else is terminal or needs a resume.
const PENDING: string[] = [SandboxState.Scheduling, SandboxState.BuildingImage, SandboxState.Resuming]

let sandbox = await tek.sandbox.create({ template: 'tektona/desktop' }, { timeoutMs: 120_000 })
const deadline = Date.now() + 300_000
while (sandbox.state !== SandboxState.Running) {
  if (!PENDING.includes(sandbox.state)) {
    throw new Error(`sandbox ${sandbox.id} settled in ${sandbox.state}`)
  }
  if (Date.now() > deadline) throw new Error(`sandbox ${sandbox.id} never reached running`)
  await new Promise((r) => setTimeout(r, 1000))
  sandbox = await tek.sandbox.get(sandbox.id)
}
```

Wait on an **allow-list** of pending states, not a deny-list of failures.
`SandboxState` has nine members: a deny-list that names only `error` and
`deleted` spins forever on `hibernated` or `suspended`, which a sandbox reaches
on its own through auto-pause. Bound the loop with a deadline as well.

**A `Sandbox` instance is a snapshot, not a live view.** `state` and the other
fields are frozen at the moment you fetched it. `pause()` returns the new state
in its response, but the instance you called it on still reports the old one.
Re-`get` whenever the current state matters.

**Run a command and read its output:**

```ts
const r = await sandbox.process.run('npm ci && npm test 2>&1', {
  cwd: '/workspace',
  env: { CI: 'true' },
  timeoutSeconds: 600,   // kill the whole process group after 10 minutes
})
if (r.exitCode !== 0) throw new Error(r.stdout + r.stderr)
```

The command is a **shell command line** — `&&`, pipes, redirection and globs work
directly. (The CLI's `process run` takes an argument vector unless given
`-s/--shell`. The SDK does not.) `run` waits by streaming, with no wait ceiling
of its own, so bound long work with `timeoutSeconds`.

**Start a server, wait for its port, publish it:**

```ts
const dev = await sandbox.process.start('npm run dev', {
  name: 'dev-server',        // [a-z0-9_-], unique among running processes
  cwd: '/workspace',
  preventAutoPause: true,    // pin the sandbox awake while it runs
})
await dev.waitForPort(3000, { timeoutMs: 30_000 })

const preview = await sandbox.preview.create(3000, { ttl: '1h' })
console.log(preview.url)     // check preview.kind before reading preview.token
```

`waitForPort` watches the process while it polls, so a crashed server rejects
immediately with `ProcessExitedError` instead of waiting out the timeout. It
carries `exitCode`, `signal`, and a tail of the error output — that tail is
stderr in pipe mode, and the merged terminal output for a `tty` process, which
has no separate stderr. On timeout it throws `TimeoutError` and **leaves the
process running** — it never stops anything.

Prefer `process.start` over `process.run('npm start &')`. The process is
sandbox-owned, so it survives your client disconnecting, and it is named,
tailable, and stoppable later from any client:

```ts
const again = await sandbox.process.getByName('dev-server')   // needs a running sandbox
for await (const ev of again.logs({ follow: true, tail: 100 })) {
  process.stdout.write(ev.data)   // ev: { seq, stream, ts, data: Uint8Array }
}
await again.stop()                // TERM → grace → KILL; { force: true } skips to KILL
```

Give a background process a speaking `name` that fits its purpose, for example
`run-frontend` or `build-backend`. A random memorable name is generated when you
omit it. `autostart: true` persists the definition and relaunches it on every
boot; it requires `name`. Toggle it later with `handle.setAutostart(enabled)` or
`sandbox.process.setAutostart(ref, enabled)`.

**Drive an interactive shell:**

```ts
const shell = await sandbox.process.start('bash -il', { tty: true })
const t = await shell.attach({ onData: (bytes) => term.write(bytes) })
t.write('ls\n')
t.resize({ cols: 200, rows: 50 })
t.detach()                        // leave the session; the process keeps running
```

**Clone a private Git repository over HTTPS.** A project Admin registers the repository and creates the shared credential.
A Writer or Admin can pass `git_repositories: [{ repository: 'api', access: 'fetch' }]` at creation.
For an existing sandbox, the owner or a project Admin can add it as below.
The credential authenticates Git requests over HTTPS. It grants no access. Clone the repository explicitly. A repository grant or a named policy with a Git rule permits access.
The gateway skips ordinary header injection for Git. Keep tokens out of URLs.

```ts
const repo = await tek.repository.create({ url: 'https://github.com/acme/api', name: 'api' })
await tek.gitCredential.create({
  name: 'acme-bot',
  display_name: 'Acme bot',
  forge: 'github',
  scope: 'project',                // 'project' | 'personal'
  token: process.env.GITHUB_TOKEN!,
  repository_ids: [repo.id],       // must reference an already-registered repo
})
await tek.sandbox.addGitRepository(sandbox.id, { repository: 'api', access: 'fetch' })
await sandbox.process.run('git clone https://github.com/acme/api /workspace/api')
```

`fetch` permits reads. `push` includes reads. Guardrails can restrict hosts, additions and refs.
Only a project Admin can add an unregistered URL. It gets fetch access only and no project credential.
For authentication failures, check the HTTPS URL, credential scope and repository coverage.
Use `tek.gitCredential.update` to rotate the token for active and new sandboxes.
`tek.sandbox.removeGitRepository` leaves the clone and separate policy grants intact.

**Page through a long list:**

```ts
const page = await tek.sandbox.list({ limit: 50 })
page.items; page.hasMore; page.nextCursor; page.totalCount
if (page.hasMore) await tek.sandbox.list({ cursor: page.nextCursor })

for await (const sb of tek.sandbox.listAll({ state: ['running'] })) console.log(sb.id)
```

**Handle errors and back off:**

```ts
import { RateLimitError } from '@tektona/sdk'

async function createWithRetry(body: CreateSandboxBody, attempts = 3) {
  for (let i = 0; ; i++) {
    try {
      return await tek.sandbox.create(body)
    } catch (err) {
      if (!(err instanceof RateLimitError) || i >= attempts - 1) throw err
      await new Promise((r) => setTimeout(r, err.retryAfterMs ?? 1000 * 2 ** i))
    }
  }
}
```

`isHttpStatus(err, status)` is the canonical way to branch on a status. Errors
form a hierarchy under `TektonaError`. HTTP errors are `ApiError` subclasses
carrying `statusCode` — `AuthenticationError` (401), `AuthorizationError` (403),
`InvalidArgumentError` (400/422), `NotFoundError` (404), `QuotaExceededError`
(402), `ConflictError` (409), `RateLimitError` (429).

**Catch the base classes, not the specific ones.** The SDK exports several
subclasses it never constructs — `CommandExitError`
and `NotEnoughSpaceError` are types only, so
`instanceof` against them never fires. The subclasses that are really thrown
are `SecretNotFoundError` (404 from `secret.update`), `ProcessNotFoundError` (404 on an unknown process ref), `FileNotFoundError`
(404 on a missing path in `sandbox.files` and `sandbox.git`),
`SandboxNotFoundError` (404 `sandbox_not_found` from files and git),
`SandboxPausedError` (409 `sandbox_paused`), `PreconditionFailedError` (412),
`GitError` (a `git_*` code), `UnavailableError` (503), `LoggingDisabledError` (409 from
`logs()` on a process with `maxLogBytes: 0`), `TimeoutError` and
`ProcessExitedError` (both from `waitForPort`), `FilesWatchLostError` from a
file watch, and `ProcessStreamClosedError` when a stream drops. For any other
API refusal, branch on `err.code` — see "Files and git" below.

`InvalidArgumentError` is also raised **client-side**, before any request, for a
missing scope or an out-of-range preview TTL. Those instances carry no
`statusCode`, so branch with `isHttpStatus` or `instanceof`, never
`err.statusCode === 400`.

**The SDK never retries for you.** There is no built-in backoff. Write your own
loop for 429 and for transient 5xx, keyed on `err.retryAfterMs` where it is set.

**Delete calls are idempotent.** `sandbox.delete`, `secret.delete`,
`project.delete`, `repository.delete`, `registry.delete`, `gitCredential.delete`
and `preview.revoke` all swallow a 404 — a
second delete resolves cleanly instead of throwing.

**Control when a sandbox pauses, wakes, and is deleted.** By default a sandbox
auto-pauses (hibernates) after 15 minutes without **boundary-crossing** traffic,
wakes on the next access, and is never auto-deleted. The idle timer sees only
traffic that crosses the sandbox boundary — SSH, exec, preview HTTP, outbound
network. **Silent in-VM compute looks idle**, so a build or a training run gets
hibernated mid-job. Disable auto-pause before you launch one:

```ts
// A batch job needs no desktop, so the headless template
await tek.sandbox.create({ template: 'tektona/sandbox-base', auto_pause_after: '0' })  // '0' = never
await sandbox.updateLifecycleConfig({ auto_pause_after: '15m', auto_resume: true })
```

`auto_pause_after` and `auto_delete_after` are Go duration strings. In the
**create** body, `'0'` means never and an omitted field inherits the project or
platform default. In `updateLifecycleConfig`, `'0'` disables the timer and an
**empty string** clears the sandbox's own value, so the default applies again. `auto_delete_after` applies only to a **paused** sandbox and its clock
starts at the pause — read `'7d'` as "delete 7 days after it pauses". A resume
clears the clock. `preventAutoPause: true` on a single process is the narrower
alternative: it pins the sandbox awake for that process's lifetime only.

**Waking is only partly automatic — this catches people.** Starting a process
(`process.run` and `process.start`) resumes a paused sandbox and then serves the
request. **Every other process call fails instead**: `getByName`, `getById`,
`list`, `logs`, `wait`, `attach`, `stop`, `signal`, `setAutostart` and
`waitForPort` throw `ConflictError` (409) against a paused sandbox, because the
SDK does not ask the API to resume for them. Reconnecting to a long-lived
process is exactly the case that hits this:

```ts
const sandbox = await tek.sandbox.get(id)
if (sandbox.state !== SandboxState.Running) await sandbox.resume()
const dev = await sandbox.process.getByName('dev-server')   // 409 without the resume
```

Call `resume()` first when you re-attach to a sandbox that may have auto-paused.
Expect a few seconds of extra latency on first contact.

## Files and git

`sandbox.files` and `sandbox.git` work on the sandbox file system. Use them, not
`process.run('cat …')` or a here-doc. A path is absolute, or relative to the
sandbox working directory. `~` and `~/…` name the home of the user that the
operation runs as; `~name` is refused with 422. Every `files` method takes
`user` (a name or uid, for example `'root'`); the default is the image user.
Every `files` and `git` call takes `resume: true` to resume a paused sandbox
first; `watch` and `signedUrl` never resume one. A method returns the API body
with snake_case keys; it unwraps only a body that holds `entry` and nothing
else (`move`, `setMode`, `setOwner`).

The SDK sends these calls to the sandbox **access endpoint**
(`sandbox.access_endpoint`), not to `apiUrl`, with the API key. Do not build
these URLs yourself.

| Method | Notes |
|---|---|
| `list(path, { depth, limit, perDirLimit, exclude, gitignore, cursor })` | One page, depth first (a folder, then its entries; names in byte order). `depth` default 1 (0 = the entry only); `limit` default 5000. More entries: `pagination.next_cursor`; pass it as `cursor` with the same other options (another listing's cursor: `InvalidArgumentError`). Symlinks are listed, not followed. `truncated_paths` names folders that miss entries no page returns (`perDirLimit` cut, >100,000 entries, unreadable). `exclude` (64 max): a name without `/` matches at any depth. `gitignore` needs a work tree, else `not_a_git_repository` |
| `listAll(path, { depth, limit, perDirLimit, exclude, gitignore })` | Async iterator over every entry: the entry at `path` first, then each entry once, page by page. Use `perDirLimit` to keep one large folder small |
| `stat(path)` | The entry, as `list(path, { depth: 0 })` gives it, for a file, folder or symlink; a regular file also has `etag` (opaque, any size) |
| `etag(path)` | The ETag of a regular file, one `HEAD` |
| `read(path, { ifNoneMatch })` / `readText(path)` | `{ bytes, etag? }` / `{ text, etag? }`; `readText` throws `TypeError` on bytes that are not UTF-8. A directory is 400 `is_a_directory`. With `ifNoneMatch`, an unchanged file returns `{ notModified: true }` |
| `readStream(path)` | A stream that rejects a short body |
| `readStream(path, { offset, ifRange })` | Resume with `Range`. `{ stream, partial, etag }`: append when `partial`, else the stream is the whole file. An offset past the end is 416 |
| `write(path, data, { ifMatch, createOnly, mode })` | `string`, `Uint8Array`, `Blob` or `ReadableStream`, any size. Creates parents; replaces atomically. Returns `{ entry, etag, created }`. Without `mode`, a replaced file keeps its mode. `ifMatch: undefined` throws `InvalidArgumentError` |
| `writeFiles([{ path, data, mode? }])` | One tar upload. New files get `0o644`. Each file is atomic, the set is not |
| `remove(path, { recursive })` | A full directory without `recursive` is 409 `directory_not_empty` |
| `move(from, to, { overwrite })` | Existing `to` is 409 `already_exists`; the parent of `to` must exist |
| `makeDir(path, { mode })` | Like `mkdir -p`; `{ entry, created }`. An existing file is 409 `already_exists` |
| `setMode(path, 0o755)` / `setOwner(path, { owner, group })` | Like `chmod` / `chown`. Only root changes an owner: pass `user: 'root'` |
| `downloadArchive(path \| paths, { format, exclude })` | tar (default) or `tar.gz` stream; several paths go in under their base names |
| `uploadArchive(dir, data, { format })` | Extracts into `dir`. Not atomic: upload into a new dir, then `move` |
| `signedUrl(path \| paths, { method: 'GET' \| 'PUT', expiresIn, format, exclude })` | `{ url, method, expires_at, single_use }`. `expiresIn` 1–900 s, default 300. A `PUT` URL uploads once. `format` (`GET` only) makes an archive URL; `exclude` and several paths need `format`. The URL is a credential |
| `watch(path, { recursive, exclude, includeEntry })` | Async iterable of `ready`, `changes`, `resync`, `end`. `watch.close()` or `break` ends it |

```ts
const { text, etag } = await sandbox.files.readText('src/main.ts')
await sandbox.files.write('src/main.ts', text + '\n// done\n', { ifMatch: etag })   // 412 if it changed
await sandbox.files.write('notes.md', '# Notes\n', { createOnly: true })            // 412 if it exists
await sandbox.files.write('/etc/hosts', hosts, { user: 'root' })
await sandbox.files.write('run.sh', '#!/bin/sh\necho ok\n', { mode: 0o755 })
await sandbox.files.write('data/big.tar', (await fetch(url)).body!)                 // stream upload
const page = await sandbox.files.list('.', { depth: 3, perDirLimit: 200, exclude: ['node_modules', '.git'] })
for await (const e of sandbox.files.listAll('.', { depth: 32, exclude: ['node_modules', '.git'] })) console.log(e.path)
```

**Watch.** Wait for `ready`, then list, then apply `changes`. On `resync`, list
again. An `end` frame after `ready` completes the loop; `ev.reason` says why,
for example `sandbox_paused`, `sandbox_deleted` or `forbidden`. A lost watch
throws `FilesWatchLostError` (`reason`: `expired`, `server_shutdown` or
`connection_lost`). A watch that fails before `ready` throws the cause
instead, for example `SandboxPausedError` or `AuthorizationError`. The SDK
does not reconnect: open a new watch and list again, with a backoff up to
30 s. A watch expires after 15 minutes.

```ts
import { FilesWatchLostError } from '@tektona/sdk'

const watch = sandbox.files.watch('src', { recursive: true, exclude: ['node_modules'] })
try {
  for await (const ev of watch) {
    if (ev.type === 'ready' || ev.type === 'resync') reload(await Array.fromAsync(sandbox.files.listAll('src', { depth: 4 })))
    else if (ev.type === 'changes') apply(ev.changes)   // { path, op, type?, old_path?, entry? }
    else break                                           // 'end'
  }
} catch (err) {
  if (!(err instanceof FilesWatchLostError)) throw err
  // reopen the watch and list again
}
```

**Git.** `sandbox.git` runs git in the sandbox as the image user, always; it
takes no `user`. Clone over HTTPS only, a repository that is added to the
sandbox; the git credentials authenticate it at the egress boundary. Every method takes the work tree in
`opts.path` (default `.`); only `clone(url, path)` and `init(path)` take it as
an argument. A path outside a work tree is `not_a_git_repository`.

```ts
const { root } = await sandbox.git.clone('https://github.com/acme/app.git', 'app', { depth: 1 })
await sandbox.git.createBranch('fix-login', { path: root, checkout: true })  // returns the branch
const { files } = await sandbox.git.status({ path: root })
const diff = await sandbox.git.diff({ path: root, base: 'main' })  // per file; blob(f.old_oid, { path: root }) for the base side
await sandbox.git.stage(['src/login.ts'], { path: root })          // [] stages everything
const { oid } = await sandbox.git.commit('Fix login', { path: root, authorName: 'Agent', authorEmail: 'agent@example.com' })
await sandbox.git.push({ path: root, branch: 'fix-login', setUpstream: true })
const { items, pagination } = await sandbox.git.log({ path: root, limit: 20 })  // newest first; limit max 500
for await (const c of sandbox.git.logAll({ path: root })) console.log(c.subject)
```

`log`, `branches`, `files` and `ignored` return one page with `pagination`
(`has_more`, `next_cursor`); pass `next_cursor` as `cursor`, or use `logAll`,
`branchesAll`, `filesAll` and `ignoredAll`. `status`, `diff`, `diffSummary`
and `patch` set `truncated` when a very large work tree is cut; no call
returns the rest.

Also: `diffSummary`, `patch` (use `bytes` for `git apply -p1`), `checkout`,
`deleteBranch`, `unstage`, `discard`, `restore`, `reset`, `init`, `remotes`
(`{ items }`), `addRemote` (returns the remote), `removeRemote`, `fetch`,
`pull`, `getConfig` (`undefined` for an unset key) and `setConfig`. A commit
with nothing staged throws
`nothing_to_commit`; pass `allowEmpty: true` to commit anyway. A commit with no
author and no `user.name`/`user.email` throws `git_identity_missing`. Config
takes only `user.name`, `user.email`, `core.autocrlf`, `pull.rebase` and
`init.defaultBranch`. A remote URL with credentials, an `http://` URL or an SSH
URL is refused with 422.

**Errors to handle.** Branch on the class, `err.code` or `err.retryable`
(true for `busy`, a 429 and a 503):

- `FileNotFoundError` (404 `not_found`) — the path does not exist.
- `SandboxNotFoundError` (404 `sandbox_not_found`) — the sandbox does not exist.
- `SandboxPausedError` (409 `sandbox_paused`) — pass `resume: true`.
- `PreconditionFailedError` (412 `precondition_failed`) — `ifMatch` or
  `createOnly` failed.
- `GitError` (422, a `git_*` code) — `git_failed` (conflict, unknown ref),
  `git_identity_missing`, `git_not_installed`.
- 429 `too_many_transfers` / `too_many_operations` (`RateLimitError`) — a
  sandbox allows 32 open transfers and 8 file and git operations at once.
  Retry after a delay.
- 409 `busy` (`ConflictError`) — a path lock is held. Retry.
- `UnavailableError` (503) — the sandbox did not answer. Retry.
- 413 `too_large` — a result is above a limit.
- 403 (`AuthorizationError`) — a write, a `user`, `gitignore`, a `PUT` signed
  URL or any git call needs operate access.
- `FilesWatchLostError` — see Watch.

**Gotchas.**

- **A paused sandbox refuses files and git calls with `SandboxPausedError`**,
  and ends an open watch with `end` reason `sandbox_paused` (or
  `FilesWatchLostError`). Pass `resume: true`, or call `sandbox.resume()`
  first, then open a new watch.
- **A reader can observe but not write a shared sandbox.** `list`, `read`,
  `stat`, `watch` and a `GET` signed URL work. Writes, `user`, `gitignore`, a
  `PUT` signed URL and every git call throw `AuthorizationError` (403).
- **`ifMatch` guards against other API writes only**, not against processes in
  the sandbox.
- **A git write that times out has an unknown outcome.** Check `status` or
  `log` before you retry.

## Gaps — what the facade does not cover yet

The SDK is alpha and the facade trails the API. These have **no ergonomic
method**:

| Missing | Use instead |
|---|---|
| Hard reset | `generated.resetSandbox` |
| Sandbox visibility (public / private) | `public: true` at create time, or `generated.setSandboxVisibility` |
| Project lifecycle defaults | `generated.getProjectLifecycleDefaults` / `updateProjectLifecycleDefaults` |
| An SSH connection | `sandbox.ssh.access()` mints credentials only. Connect with your own ssh client, or run commands with `sandbox.process.run` |

Reach the uncovered operations through the generated transport layer. It is
re-exported as `generated`, is fully tree-shakeable, and takes `baseUrl` and
`auth` per call — it does **not** inherit the `Tektona` client's configuration:

```ts
import { generated } from '@tektona/sdk'

const { data, error } = await generated.resetSandbox({
  baseUrl: tek.apiUrl,
  auth: tek.apiKey,
  path: { id: sandbox.id },
})
if (error) throw error   // generated calls RETURN errors; they do not throw
```

Generated calls also skip the SDK's error mapping, so you get the raw problem
detail rather than a typed `TektonaError`.

## Rules that bite

- **Set the scope.** Pass `org`/`project` to the constructor, or on each call.
  Most "not found" errors are a wrong scope, not a missing resource — read a 404
  as a scope question first.
- **Export `TEKTONA_API_KEY`, or use `tektona env -- <command>` / `eval "$(tektona env)"`.** The SDK
  ignores the CLI's stored credentials and its `.tektona/config.json`.
- **Address a sandbox by its full 26-character ULID.** A prefix is rejected.
- **A `Sandbox` is a snapshot.** Re-`get` it when the state matters.
- **Resume before you re-attach.** Only `process.run` / `process.start` wake a
  paused sandbox. Every other process call throws `ConflictError` (409).
- **`SandboxState` does not cover every state the API returns.** It omits
  `failed`, among others. Wait on an allow-list of pending states and treat
  anything else as terminal, or a poll loop hangs.
- **There is no `sandbox.delete()`.** Delete is `tek.sandbox.delete(id)`.
- **`fork()` returns a plain object** (`{ id, name, state, tags }`),
  not a `Sandbox`. Call `tek.sandbox.get(fork.id)` for the instance.
- **Check `preview.kind` before reading `preview.token`.** A `public` result has
  a URL and nothing else; only a `token` result carries `token` and `expiresAt`.
- **`maxLogBytes: 0` disables logging.** `logs()` then throws
  `LoggingDisabledError`. An omitted value and an explicit `0` are different.
- **Roles decide what a 403 means.** A project **writer** creates and operates
  sandboxes, and can *use* a secret without seeing its value. Project-level
  material — shared secrets, git credentials,
  registries, project settings — needs project **admin**.
- **A sandbox is private by default.** `sandbox.list()` shows your own unless you
  pass `scope: 'shared'` or `'all'`. Sharing exposes the sandbox **screen**.

## When NOT to use this skill

- Shell and one-off work — that is `tektona-cli`. Do not write a script to do
  what one command does.
- Computer use inside a sandbox — that is `tektonactl`.
- Building or modifying the Tektona platform itself, including the SDK's own
  source. That is repository code, not SDK usage.
- A language other than TypeScript or JavaScript — call the HTTP API directly.
