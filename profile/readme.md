## Logging in
```bash
gh auth login
gh auth token | docker login ghcr.io -u <your-github-username> --password-stdin
```

## Pulling an image
`docker pull ghcr.io/silvester-io-containers/container-yt-dlp:v1.0.0`