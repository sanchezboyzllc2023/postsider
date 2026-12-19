# GitHub-only PostSider setup (no VPS)

This repository can use GitHub Actions to validate source code and build a
container image in GitHub Container Registry (GHCR). GitHub is the source of
truth; this workflow does not create a server or keep PostSider running.

## What works without a VPS

- GitHub Actions CI builds and tests the backend, orchestrator, frontend,
  MCP server, and SDK.
- The image workflow can publish a versioned container image to
  `ghcr.io/<repository-owner>/postsider-app`.
- The MCP package can be built and released independently using the existing
  MCP release workflow (publishing to npm is a separate release action).

## What GitHub does not provide

GitHub Actions runners are temporary build workers, not an always-on hosting
service. They cannot host the PostSider dashboard or a persistent remote MCP
endpoint. A working instance also needs durable services for PostgreSQL,
Redis, object/media storage (MinIO or compatible storage), and Temporal.
Scheduled publishing requires the backend and Temporal workers to remain
running. GitHub Pages is static hosting and cannot run this backend stack.

The production deployment guide therefore still describes a VPS and a full
service stack. Do not deploy the development Compose file as a public service.

## Safe build workflow

1. Review changes through pull requests; the existing CI workflow runs on PRs.
2. To publish a container, create a version tag beginning with `v` or run
   **Actions → Publish image → Run workflow**.
3. The image is published under this fork's GHCR namespace, not the upstream
   maintainer's namespace.
4. Check the workflow summary and package visibility in GitHub Packages.

The published image uses the repository's quick-start build-time backend URL
(`http://localhost:4007/api`). It is suitable for the documented local
quick-start pattern, not a public hosted deployment. A public deployment must
build with its final HTTPS backend URL baked into the frontend image.

## Security boundaries

- No social-account credentials, OAuth secrets, database passwords, or
  production environment files belong in Git.
- Do not add social accounts or grant an agent publishing permission until
  the application is running behind HTTPS and its OAuth scopes and publication
  approval process have been verified.
- Treat `posts:write` as a high-impact permission: it can schedule or publish
  content. Require confirmation of exact content, channel, and schedule before
  publishing.
- Keep GitHub Actions permissions minimal. The image workflow needs only
  `contents: read` and `packages: write`.

## Related files

- `.github/workflows/ci.yml` — existing CI checks.
- `.github/workflows/publish-image.yml` — builds and publishes the container.
- `.github/workflows/release-mcp.yml` — MCP package release gates.
- `DEPLOYMENT.md` — full production service requirements and MCP setup.
