# Security

## General guidance

- Use only official project downloads.
- Treat GitHub personal access tokens like passwords.
- Prefer fine-grained tokens with the smallest necessary permissions.
- Do not place tokens in URLs, commits, screenshots, or public files.
- Verify downloaded executable files before running them.
- Report security issues through the repository's issue tracker or the contact method in `SECURITY.md`.

## RepoArchive tokens

RepoArchive uses tokens only for authenticated requests and optional write actions. Public browsing works without a token.

## RepoWayback isolation

Historical pages run in a restricted viewer. RepoWayback simulates storage and PWA APIs so old pages can function without allowing historical service workers to control the host page.

## Official policy

See the repository's [SECURITY.md](https://github.com/alaricholt677/alaricholt677.github.io/blob/main/SECURITY.md) for the current project security policy.
