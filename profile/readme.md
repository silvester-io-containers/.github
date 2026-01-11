## Logging in
```bash
gh auth login
gh auth token | docker login ghcr.io -u <your-github-username> --password-stdin
```

## Pulling an image
`docker pull ghcr.io/silvester-io-containers/container-yt-dlp:v1.0.0`


## Actions
Workflows need the service-account PAT secrets. Because free organizations can't have organization-wide secrets, we need to add them to each repository that wants to publish to silvester-io-containers' OCI registry. 

##### Add Repository Secrets
```bash
gh secret set REGISTRY_TOKEN -R silvester-io-homelab/application-jellyfin --body "ghp_8"
gh secret set REGISTRY_USERNAME -R silvester-io-homelab/application-jellyfin --body "teun.kooijman+silvester-io@gmail.com"
```

##### Verify Repository Has Secret
To check if the repository alreayd has it:  
`gh secret list -R {ORGANIZTION_NAME}/{REPO_NAME} | grep REGISTRY_`
e.g.
`gh secret list -R silvester-io-homelab/application-jellyfin | grep REGISTRY_`