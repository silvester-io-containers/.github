## Logging in
```bash
gh auth login
gh auth token | docker login ghcr.io -u <your-github-username> --password-stdin
```

## Pulling an image
`docker pull ghcr.io/silvester-io-containers/container-yt-dlp:v1.0.0`


## Actions
Publishing workflows call the shared `silvester-io-workflows/workflow-container` reusable workflow, which logs in to the registry with the built-in `GITHUB_TOKEN` (`packages: write`) and falls back to optional repository secrets `REGISTRY_USERNAME` / `REGISTRY_TOKEN` only when a PAT must be used.

No repository secrets are required for publishing when the workflow grants `packages: write`. Because free organizations can't have organization-wide secrets, any repository-level secret would have to be added per repository that needs one.

##### Optional Repository Secrets (PAT-based publishing only)
Only needed when a workflow cannot use the built-in `GITHUB_TOKEN`. Use a service-account
PAT (login handle as username, never an email address) stored in the `Silvester IO` 1Password
vault following the credential consolidation rules, then fan the values out per repository:
```bash
(
  set -e
  repository="silvester-io-homelab/application-jellyfin"
  read -rp "1Password item reference (op://Silvester IO/...): " reference
  username="$(op read "$reference/username")"
  token="$(op read "$reference/credential")"
  test -n "$username" && test -n "$token" || exit 1
  printf '%s' "$token" | gh secret set REGISTRY_TOKEN -R "$repository"
  printf '%s' "$username" | gh secret set REGISTRY_USERNAME -R "$repository"
  gh secret list -R "$repository" | grep REGISTRY_
)
```

##### Verify Repository Secrets
To check if the repository already has them:  
`gh secret list -R {ORGANIZATION_NAME}/{REPO_NAME} | grep REGISTRY_`  
e.g.
`gh secret list -R silvester-io-homelab/application-jellyfin | grep REGISTRY_`
