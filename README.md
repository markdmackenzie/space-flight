# space-flight

First-person space-flying game for a phone held in landscape.

## How this repo works

- `index.html` is the current build. Each publish to the repo overwrites it.
- When Mark asks for a snapshot: copy that build to `snapshots/build-N/`, save it as its own artifact (never overwritten afterwards), and add an entry to `docs/journal.md` with the exact prompts, replies and links since the last one.
- [docs/journal.md](docs/journal.md) records how the app was made.
