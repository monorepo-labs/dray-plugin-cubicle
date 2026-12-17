# Cubicle for Dray

A [Dray](https://drayhq.com) sandbox plugin for [Cubicle](https://cubicle.sh). Tasks run on Cubicle boxes, beside Boat and the other built-in providers.

## Install

```bash
dray plugin add cubicle
```

Then open Settings › Sandboxes in Dray and connect Cubicle with an API key from [cubicle.sh/dashboard](https://cubicle.sh/dashboard).

Or from this repo directly:

```bash
dray plugin add https://github.com/monorepo-labs/dray-plugin-cubicle.git
```

## What it is

`plugin.json` is the manifest. `plugin.mjs` answers one command per run over Cubicle's REST API: Node 18 or newer, no dependencies. Nothing secret reaches Cubicle's command log: a command's script and env go up as an owner-only file, and the command only names that file.

## License

Apache 2.0.
