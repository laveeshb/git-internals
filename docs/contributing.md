# Contributing

Corrections are the most useful contribution. If an explanation is wrong, or a source does not support what a page says, please [open an issue](https://github.com/laveeshb/git-internals/issues).

## Writing a page

- Start from a problem and follow the reasoning to the design.
- Give commits by their full 40-character hash, with the first release that contains them (`git tag --contains`).
- Read behaviour in the source at a release tag, not from memory or summaries.
- Say which version, platform, configuration or build a statement holds for.
- Copy quotes exactly and link the message they come from.
- Draw your own diagrams, or credit the author and license beside the image.

Run `mkdocs build --strict` before opening a pull request.
