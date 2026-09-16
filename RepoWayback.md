# RepoWayback

RepoWayback is a GitHub Pages Time Machine. It loads a repository, retrieves its commit history, and reconstructs files from a selected commit.

## History tools

- Up to 1,000 commits
- Commit timeline
- Latest-commit loading
- Timestamp travel
- Commit search with five related suggestions
- Search by message, SHA, month, date, or year

## Snapshot viewer

- Preview and Code modes
- Repository file tree
- HTML, CSS, JavaScript, text, JSON, images, audio, and video
- Repository-relative asset rewriting
- Nested frame reconstruction
- Internal link interception
- JavaScript navigation translation

## Compatibility systems

- Repository-scoped localStorage simulation
- sessionStorage compatibility
- Service-worker simulation
- Cache API compatibility
- Manifest suppression
- Safe PWA behavior

## Historical source behavior

RepoWayback loads the actual repository file from the selected commit. Jekyll and Liquid source may therefore appear unresolved, including expressions such as:

```liquid
{{ post.url }}
{% for post in site.posts %}
```

This is useful for software archaeology because it exposes what the developer worked with, not only the final generated site.

## Known challenge

JavaScript redirects can be expressed in many ways. RepoWayback translates common forms such as `location.href`, `location.assign`, `location.replace`, `window.open`, history methods, forms, and dynamic frame sources, but unusual or heavily minified navigation code may still need special handling.
