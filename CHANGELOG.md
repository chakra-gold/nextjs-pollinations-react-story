# Changelog

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The repository has no tags; the version is
the one in `package.json`.

## [0.1.0] — 2024-09-16

### Added

- Next.js 14 app (App Router, TypeScript, Tailwind CSS) with the storytelling page in `app/page.tsx`: the user writes
  a short prompt and a system prompt turns it into a six-line story through `usePollinationsChat`, each line
  illustrated with `PollinationsImage`.
- A second page in `app/pages/nataraja.js` built on the same hooks.
- README with setup steps, examples of `PollinationsText`, `PollinationsMarkdown` and `PollinationsImage`, and a
  preview image of the demo.

### Fixed

- GitHub link on the page.
