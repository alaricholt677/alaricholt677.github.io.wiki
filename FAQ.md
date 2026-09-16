# ❓ Frequently Asked Questions

## Is Win12 Simulator a real operating system?

It is a browser-based operating-system simulation. It recreates desktop concepts, apps, windows, virtual files, and system behavior inside a web page.

## Does the project require a backend?

Most experiences are designed to run through static GitHub Pages hosting. Features that use GitHub data call the GitHub API directly from the browser.

## Is a GitHub access token required?

No. RepoArchive and RepoWayback support public read-only use. A token is optional for higher authenticated request limits, private repository access where permitted, and supported write actions.

## Where is the token stored?

RepoArchive keeps the token in the page session and does not intentionally place it in URLs or localStorage.

## Why does RepoWayback sometimes show Liquid or Jekyll code?

RepoWayback loads the repository source from a selected commit. If that commit contains an unbuilt Jekyll template, expressions such as `{{ post.url }}` may remain visible because the browser viewer does not run the complete Ruby and Jekyll build pipeline.

## Why do some old links fail?

Historical pages may reference removed files, external servers, generated routes, unsupported build output, or unusual JavaScript redirects.

## What are files containing only `sss`?

They are historical placeholder files used to make paths exist for later file imports or uploads.

## Can RepoWayback replay this repository itself?

Yes. That recursive use is one of its intended strengths: the repository contains the tool that can inspect earlier versions of the repository.

## Where should bugs be reported?

Use the [GitHub Issues page](https://github.com/alaricholt677/alaricholt677.github.io/issues).
