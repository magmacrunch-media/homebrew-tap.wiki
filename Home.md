# magmacrunchmedia/homebrew-tap

The Homebrew tap for magmacrunch media's command-line software. Three formulas
live here: the arcade, the engine underneath it, and the infrastructure toolkit.

```bash
brew install magmacrunchmedia/tap/magmacrunch
```

## On tap

| Formula | What it is | Licence |
|---------|------------|---------|
| [`magmacrunch`](https://github.com/magmacrunchmedia/magmacrunch) | Terminal arcade, a card grid of every installed cabinet | PolyForm-Noncommercial-1.0.0 |
| [`magmascript`](https://github.com/magmacrunchmedia/magmascript) | Scripting toolkit with domain-first subcommands | MIT |
| [`texastoast`](https://github.com/magmacrunchmedia/texastoast) | Python RPG engine with I2C hardware abstraction | Apache-2.0 |

Versions are not repeated here on purpose. A wiki page is the one place nobody
remembers to bump, so it would be wrong within a week. The formula files in
[`Formula/`](https://github.com/magmacrunchmedia/homebrew-tap/tree/main/Formula)
are the truth, and `brew info <formula>` is the truth on your own machine.

## Start here

- **[Installing](Installing)** - installing, upgrading, removing, and pinning.
- **[The Formulas](The-Formulas)** - what each one pulls in, and why the
  dependency lists look the way they do.
- **[Updating a Formula](Updating-a-Formula)** - bumping a version, and the
  bottle pipeline that has to run with it.

## Why a tap and not core Homebrew

Homebrew core will not take these. `magmacrunch` is not open source, so it is
disqualified outright; `magmascript` and `texastoast` are open source but have
no meaningful user base outside this collective, which is core's other bar. A
tap is the supported answer to both, and it is not a lesser one: `brew install`,
`brew upgrade` and `brew test` all behave identically once the tap is added.
