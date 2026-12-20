# Bao'er AI Research Companion

Bao'er (宝儿) is an independent GitHub bot for AI-for-science repositories. The bot avatar is the GitHub-ready asset at `assets/avatar/baoer-github-avatar-v1.png`.

## Current scaffold

The first service is a read-only GitHub App webhook server. It listens for Issues, Pull Requests, and comments that mention `@baoer-ai`, sends bounded repository context to the model, and posts a concise answer back to the same conversation. It does not modify files, approve or merge pull requests, close issues, or run workflows.

## Local setup

1. Create a GitHub App named `Bao'er Research Companion`.
2. Subscribe to `Issues`, `Issue comment`, `Pull request`, and `Pull request review comment` webhooks.
3. Start with read permissions for metadata, contents, issues, pull requests, and discussions. Add write permissions only when a feature explicitly needs them.
4. Download the App private key into `secrets/`.
5. Copy `.env.example` to `.env` and fill in the App ID, private key path, webhook secret, and model API key.
6. Install dependencies with `npm install`.
7. Run `npm run build` and then `npm run dev`.

The webhook endpoint is `POST /webhooks/github`. The health endpoint is `GET /health`.
