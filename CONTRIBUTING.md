# Contributing

Issues and pull requests are welcome.

## Issues

Open an issue for a bug, a question or an idea. For a bug, say which droid or
skill you ran, what you expected and what happened, and include the
`droid --version` output.

Don't put security problems in an issue; see [SECURITY.md](SECURITY.md).

## Pull requests

1. Fork the repo and branch from `main`.
2. Keep each pull request to one change, and say what it changes and why.
3. Test the plugin locally: add your checkout as a marketplace with
   `droid plugin marketplace add <path to your checkout>`, install
   `frugal@frugal-factory-plugins`, and run the droids or skills you changed.
   Say in the pull request what you ran.

A Frugal engineer reviews every pull request, and only Frugal engineers can
approve and merge. Pull requests are squashed or rebased onto `main`, which
keeps a linear history.

## License

By contributing, you agree that your contributions are licensed under the
[Apache-2.0](LICENSE) license.
