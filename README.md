# Open Learning Checkpoint

Open Learning Checkpoint is an early-stage, open-source collection of plain Markdown templates for turning study notes into structured progress reviews. The first built-in study pack is designed for Japanese learners.

The project starts deliberately small: the current release contains templates and examples, not an automated AI system. Future automation will be added only when it is useful, reviewable, and safe by default.

## Who it is for

- Independent learners who want a repeatable weekly review
- Japanese learners tracking vocabulary, kanji, grammar, reading, listening, and speaking
- Tutors and study groups that need a simple progress format
- Contributors who want to add learning packs for other subjects or languages

## Current contents

- [`templates/japanese-weekly-checkpoint.md`](templates/japanese-weekly-checkpoint.md): a reusable Japanese study review
- [`examples/japanese-sample.md`](examples/japanese-sample.md): a fictional completed example
- [`SECURITY.md`](SECURITY.md): the project's initial threat model for future file and AI automation
- [`CONTRIBUTING.md`](CONTRIBUTING.md): contribution guidelines

## Quick start

1. Copy `templates/japanese-weekly-checkpoint.md` into your own notes folder.
2. Rename the copy with the review date, for example `checkpoint-2026-08-16.md`.
3. Complete only the sections relevant to your study week.
4. Keep the previous checkpoint so progress remains visible over time.

No account, API key, or external service is required.

## Design principles

- **Plain files:** notes remain readable without this project.
- **Local first:** templates work offline and do not transmit study data.
- **Non-destructive:** future tools should create review files instead of overwriting source notes.
- **Evidence over streaks:** checkpoints record examples, mistakes, and next actions rather than only study time.
- **Optional AI:** future AI features must clearly disclose what files are read and what data leaves the device.

## Roadmap

- Gather feedback from Japanese learners and tutors
- Add daily and monthly checkpoint variants
- Define a small, documented checkpoint schema
- Build a read-only CLI that summarizes explicitly selected Markdown files
- Explore an optional Codex Skill for guided reviews
- Add tests for path boundaries, secret handling, and prompt-injection resistance before AI automation

Roadmap items are proposals and are not implemented yet.

## Contributing

Small, reviewable contributions are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a pull request.

## License

MIT. See [`LICENSE`](LICENSE).
