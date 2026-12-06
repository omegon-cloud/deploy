# GitHub Action: Build and deploy to omegon cloud

A GitHub Action to build and deploy Docker images to [omegon cloud](https://omegon.cloud).

> [!NOTE]
> If you're only looking to deploy, without building, see our [`omegon-cloud/deploy`](https://github.com/omegon-cloud/deploy) GitHub Action.

## Example

Create a `.github/workflows/deploy.yml` file:

```yml
name: Build and deploy

on:
  push:
    branches:
      - main
    tags:
      - 'v*'

jobs:
  deploy:
    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: write

    steps:
      - name: Build and deploy
        uses: omegon-cloud/deploy@v1
        with:
          deploy-api-key: ${{ secrets.DEPLOY_API_KEY }}
          build: 'true'
```

## Configuration

| Input | Required | Default | Description |
|---|---|---|---|
| `deploy-api-key` | Yes | | API key for Omegon Cloud |
| `deploy-api-url` | No | `https://deploy.api.omegon.cloud/v1` | deploy API URL |
| `image-tag` | No | Git tag or commit SHA | Docker image tag |
| `image-url` | No | `${{ inputs.registry-url }}/${{ github.repository }}` | Docker image URL |
| `registry-url` | No | `ghcr.io` | Container registry URL |
| `registry-username` | No | `${{ github.repository_owner }}` | Container registry username |
| `registry-password` | No | `${{ github.token }}` | Container registry password |
| `build` | No | `false` | Set to true to build a Docker image from your source |

## Requirements

- A `Dockerfile` in the repository root.
- An Omegon Cloud deploy API key stored as a GitHub Actions secret.
- GitHub Actions permissions to publish packages when using GitHub Container Registry.
