# Fork notice

This repository is a fork of [topmindspace/dsh-super-kanban](https://github.com/topmindspace/dsh-super-kanban)
(MIT). We keep the upstream remote for sync:

```bash
git remote add upstream https://github.com/topmindspace/dsh-super-kanban.git  # already set in the originating clone
git fetch upstream && git rebase upstream/main
```

## Why fork

1. The board must know the project goal, not only task cards. Upstream is a
   session-to-task extractor; it has no goal entity, no dependency graph, and no
   "today" view.
2. We patch the installed copy in `node_modules` today (live-scan debounce);
   a fork makes that patch reviewable and upgrade-safe.

## Changes so far

- `server/service.mjs`: live-scan patch — trigger a debounced auto scan on the
  first user message / tool call of a session, and make the board's `/state`
  read due a scan when data is older than 30s. A brand-new session otherwise
  shows no card for the whole first turn.

## Roadmap (proposal)

- v0.1: absorb the live-scan patch (this commit), keep storage key
  `super-kanban` and API prefix `/super-kanban/api` for compatibility.
- v0.2: project-level goal record + `[R?][D?]` parsing + goal grouping.
- v0.3: Today view and dependency graph.

## License

MIT. Original copyright notices and `LICENSE` are kept.
