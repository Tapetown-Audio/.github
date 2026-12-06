# Contributing to Tapetown Audio

Thank you for contributing to open-source audio workflow tools maintained by [Tapetown Studio](https://www.tapetownstudio.com/).

## Design Principles

1. **Local-first and privacy-first:** Audio files stay on the user's machine. No forced accounts, no tracking scripts, no unnecessary server uploads.
2. **Zero bloat:** Prefer pure TypeScript/JavaScript with zero or minimal runtime dependencies so libraries can be embedded cleanly in browsers, CLIs, and studio web apps.
3. **Real studio utility:** Every check, format exporter, or calculator should solve a genuine mixing, mastering, recording, or independent release workflow problem.
4. **Tests required:** Include unit tests (using small synthetic WAV/text fixtures rather than copyrighted audio files) for every parser, exporter, and bug fix.

## How to Contribute

1. Fork the repository and create a short, focused branch.
2. Run `npm test` and confirm all tests pass.
3. Open a pull request explaining the studio problem solved and how you tested it.

## Licensing

By contributing, you agree that your contributions will be licensed under the repository's license (MIT for software, CC-BY-4.0 for datasets and documentation).
