# ShardScript Documentation

Source for the [ShardScript](https://github.com/shardscript-lang/ShardScript) documentation site, built with [Mintlify](https://mintlify.com).

## Repository layout

- `docs.json` — site theme and navigation.
- `getting-started/` — installation, language philosophy, CLI/REPL, first program, building from source, and runtime architecture.
- `syntax/` — language reference (fundamentals, control flow, object-oriented, functional, async, resource management).
- `library-building/` — native C++ library authoring: concepts, tutorials, how-to guides, and reference.
- `implementation-details/` — compiler pipeline, bytecode, virtual machine, and event loop internals.
- `related-projects/` — official projects and community showcase.
- `stdlib/` — standard library pages. **Currently unpublished**: the tab is removed from `docs.json` until the standard library is ready for release.

## Local development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint):

```bash
npm i -g mint
```

Run the dev server from this repository root (where `docs.json` lives):

```bash
mint dev
```

The preview is available at `http://localhost:3000`.

## Publishing

Pushes to the default branch are deployed automatically through the Mintlify GitHub app.

## Contributing

Read [`AGENTS.md`](./AGENTS.md) before adding or editing pages — it defines the Diátaxis article templates, code formatting rules, and MDX conventions used throughout the site.
