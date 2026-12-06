# GitHub Action: Build and deploy to omegon cloud

Easy and quick way to deploy your Docker image to [omegon cloud](https://omegon.cloud). If you omit `build`, or set it to `false`, the action will only deploy the Docker image that you configure in the arguments. Set `build` to `true` to create a Docker image with a tag that is either your Git tag or commit SHA, and then deploy it to omegon cloud.

## Example

Create a `.github/workflows/deploy.yml` file:

```yml
name: Deploy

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
        uses: omegon-cloud/deploy@main
        with:
          deploy-api-key: ${{ secrets.DEPLOY_API_KEY }}
          build: 'true'
```

The example above will deploy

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
| `dockerfile` | No | | Path to a Dockerfile. Defaults to the Dockerfile in the build context. |
| `docker-context` | No | | Set Docker build context. Defaults to the root of your repo. |
| `docker-build-args` | No | | Set Docker build arguments |

## Requirements

- A `Dockerfile` in the repository root.
- An Omegon Cloud deploy API key stored as a GitHub Actions secret.
- GitHub Actions permissions to publish packages when using GitHub Container Registry.
