# deploy-json-resume-action

GitHub Action to deploy a JSON Resume.

This reusable workflow validates a [JSON Resume](https://jsonresume.org/) and deploys it to a GitHub Gist, so it can be pulled by JSON Resume Registry.

## Inputs

| Name        | Required | Type   | Default       | Description          |
|-------------|----------|--------|---------------|----------------------|
| resume-path | no       | string | `resume.json` | JSON Resume path     |
| gist-id     | yes      | string |               | GitHub Gists gist id |

## Secrets

| Name       | Required | Description                                           |
|------------|----------|-------------------------------------------------------|
| gist-token | yes      | A personal access token with GitHub Gists permission  |

## Usage

```yaml
name: Deploy resume

on:
  push:
    branches: [main]
    paths: [resume.json]

jobs:
  deploy:
    uses: apabolleta/deploy-json-resume-action@v1
    with:
      resume-path: resume.json
      gist-id: <your-gist-id>
    secrets:
      gist-token: ${{ secrets.GIST_TOKEN }}
```
