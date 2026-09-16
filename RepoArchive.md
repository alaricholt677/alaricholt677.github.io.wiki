# RepoArchive: Aurora Edition

RepoArchive is a GitHub-powered repository discovery, archive, and editing interface.

## Front page

- Displays 50 featured public repositories
- Ranks featured results by stars
- Includes a +1 card for expanding the shelf
- Supports repository search
- Shows owner, name, description, language, stars, and forks

## Archive item pages

Repository pages include metadata, topics, README rendering, root files, recent commits, releases, ZIP download, GitHub links, and authenticated Star actions.

## Account states

Signed-out users can browse public repositories, open RepoWayback, sign in with a token, or create a GitHub account.

Signed-in users can also view their repositories, star repositories, open the repository editor, and sign out.

## Repository editor

The editor can load, create, and update text files through the GitHub API. It requires a token with suitable repository-content permission.

## Structure

```text
/RepoArchive/
├── index.html
└── wayback/
    ├── index.html
    └── visit/
        └── index.html
```

- `RepoArchive/index.html`: archive browser
- `RepoArchive/wayback/index.html`: animated showcase
- `RepoArchive/wayback/visit/index.html`: historical viewer
