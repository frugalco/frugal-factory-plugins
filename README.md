# Frugal for Factory

A [Factory](https://factory.ai) (Droid) plugin that gives Droid cost context
from [Frugal](https://frugal.co): answers about your cloud and AI spend, cost
reviews of plans and pull requests, Frugal metrics in your code, and a loop that
turns Frugal fixes into issues and pull requests.

The plugin is thin. The droids and the intake skill load Frugal's current
playbook from the Frugal MCP server, and the review skill does so through the
reviewer droid, so behavior improves without a plugin release. The
implement-fix skill works from the issue intake opened.

## Install

```sh
droid plugin marketplace add frugalco/frugal-factory-plugins
droid plugin install frugal@frugal-factory-plugins --scope user
droid mcp auth        # sign in to Frugal in the browser
droid mcp list        # frugal should show as connected
```

You need a Frugal account with a project connected to your cloud and source
code.

To update: `droid plugin marketplace update frugal-factory-plugins`, then
`droid plugin update frugal@frugal-factory-plugins`.

## What's in it

### Droids

| Droid | What it does |
|---|---|
| `frugal-investigator` | Answers questions about spend, Frugal's analysis, fixes and cost traps, and the cost of code in your repo. Read-only. |
| `frugal-reviewer` | Reviews a plan or a branch's diff for cost traps and returns the findings. Started fresh for each review. Read-only. |
| `frugal-instrumenter` | Installs the Frugal SDK and adds Frugal metrics to cost-relevant call sites. |

Droid uses these on its own when you ask a cost question or ask to add Frugal
metrics.

### Skills

| Skill | What it does |
|---|---|
| `/frugal-review` | Runs a Frugal review of your plan or current branch. Droid also offers one, once, when you finish a plan or prepare a pull request. It never blocks you. |
| `/frugal-intake` | Turns Frugal's code fixes for the repo into GitHub issues and links them in Frugal. Never changes code. |
| `/frugal-implement-fix <issue>` | Implements one fix from an intake issue on a new branch and opens a pull request. Never merges. |

### Frugal Fix loop

`/frugal-intake` and `/frugal-implement-fix` make a loop: Frugal finds a fix,
intake opens an issue for it, a droid implements it, and your normal review
and merge process decides. Frugal keeps the state of each fix (linked,
resolved, ignored, reverted).

Intake's defaults: label `frugal-fix`, at most 3 new issues per run and 5 open,
and only fixes worth at least $1 a month. It skips fixes with no files, and
low-confidence fixes with no patch, which need a person to decide. To change
the defaults, add a "Frugal Fix loop" section to the repo's `AGENTS.md`:

```markdown
## Frugal Fix loop

| Setting | Value |
|---|---|
| Issue label | `frugal-fix` |
| New issues per run | 3 |
| Open fix issues at most | 5 |
| Minimum monthly savings | 1 (USD) |
```

`/frugal-implement-fix` follows `AGENTS.md` for commit and pull request
conventions. Each commit always gets one `Frugal-Fix: <id>` trailer per fix, and by
default the pull request body closes the issue.

## Notes

- The droids run as sub-droids through the Task tool. In `droid exec` that
  needs `--auto high`.
- The Frugal MCP server accepts signed-in users only for now, so the skills
  run where a person is signed in. Machine credentials for CI are coming.

See [DESIGN.md](DESIGN.md) for how the plugin and the loop fit together.

## Contributing

Issues and pull requests are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).
Report security problems privately as [SECURITY.md](SECURITY.md) describes.

## License

[Apache-2.0](LICENSE)
