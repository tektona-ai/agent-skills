# Git repositories and credentials

A repository addition or a Git policy grants access. A credential authenticates Git over HTTPS for a permitted repository.
It grants no access by itself. Tektona does not clone the repository.

## Clone a private repository

Check `tektona ctx show`, `tektona git-repository ls` and `tektona git-credential ls --scope all`.
If the registration is absent, a project Admin can add it once.

```sh
tektona git-repository create --url https://github.com/acme/api --name api
```

A Writer or Admin can add a personal credential if no credential covers the repository.
Use a token with the minimum permissions. Supply it through stdin.

```sh
printf '%s' "${GITHUB_TOKEN:?}" | tektona git-credential create --name acme-read \
  --display-name "Acme read" --forge github --scope personal --repo api
tektona sandbox create tektona/sandbox-base --git-repository api=fetch --name api-test
tektona sandbox git-repository ls api-test
tektona ssh api-test -- git clone https://github.com/acme/api.git
```

For an existing sandbox, the owner or a project Admin can use `tektona sandbox git-repository add "$ID" api=fetch`.
Repeat with another access level to change it. The command waits up to 15 seconds unless you pass `--wait=false`.
`tektona sandbox git-repository rm "$ID" api` leaves the clone and separate policy grants intact.

- Repeat `--git-repository REF=fetch` at creation. Use a name, URL or ID.
  Registered repositories default to `push`. Only project Admins can add unregistered URLs, with fetch only and no project credential.
  Guardrails can block the host or limit `addedRepositories` to `fetch` or `none`. Tags need a Git rule.
- Use `--default-git-repositories=fetch` at creation or on `add` for the current default set.
  Later set changes do not affect that sandbox. At creation, `--branch api=topic` selects an existing branch without checkout.
  Add `--base api=main` for a new branch from an existing base.
- Use `tektona git-repository get REF`, `update REF --default-branch main --default` or `rm REF`.
  `--default` adds membership. Removal of the registration also removes credential links.
  Only Admins can change `--url`. Detach credentials before a host or path change. Update policies that name the old URL.
- Repeat `--repo` for registered references or exact paths such as `github.com/acme/api`.
  Repeat `--repo-pattern 'github.com/acme/*'` for owners or use `'gitlab.com/group/**'` for subgroups. Host-wide patterns fail.
  The owner's personal credential takes precedence over project credentials. Within a scope, exact matches precede patterns.
- Project Admins manage shared credentials. Specify `--scope personal` or `--scope project` (default).
  `--forge` accepts `github`, `gitlab`, `forgejo`, `gitea` or `codeberg`.
  Pipe a new token to `tektona git-credential update NAME --scope personal` to rotate it.
  Without a new source, the credential keeps its source. `--repo` and `--repo-pattern` replace their respective lists.
  Use `--repo-pattern ''` to clear patterns. Delete with `tektona git-credential rm NAME --scope personal`.

## GitHub App

A project Admin can link a project credential to a project secret or an eligible org secret.
A personal credential requires the owner's personal secret. Use unused names and replace the example IDs.
The CLI accepts `github-app` for type `github_app`. Never use it in HTTP injection or a sealed manifest.

```sh
tektona secret set github/app --type github-app --github-app-id 123456 \
  --github-installation-id 7890123 --github-repository api \
  --github-permission contents=read < app.pem
tektona git-credential create --name api-app --display-name "API app" \
  --forge github --scope project --repo api --github-app project:github/app
```

Repeat `--github-repository` with names without owners and `--github-permission NAME=read|write` for each permission.
For Enterprise Server, set `--github-api-url https://github.example.com/api/v3`. All credential paths must match the app host.
Use `--github-app` on create or update without a token on stdin.

Each sandbox token covers up to 500 repositories per app secret and token type.
Fetch needs `contents: read`. Push needs `contents: write`.
During startup, rate limits or excess repository counts, a fallback token can cover the secret's list.
Without a list it can cover the entire installation. The gateway still checks each operation.
If GitHub rejects the key or settings, no fallback applies. Check `tektona secret describe github/app`.
