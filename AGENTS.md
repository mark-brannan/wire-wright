# AGENTS.md

wire-wright sizes wire gauge and fuses for small-craft DC circuits to ABYC
E-11, from a CSV circuit list. It is a library and command-line tool published
on npm, with a browser demo on GitHub Pages:

- `lib/`: `calc.js` sizes, `circuits.js` reads the CSV rows, `tables.js` reads
  `ampacity`.
- `bin/cli.mjs`: the command-line tool.
- `web/`: the demo; `scripts/build-web.mjs` bundles it into `dist-web/`.
- `test/`: the tests.

```shell
npm ci                 # Node 20.10 or newer
npm test
npm run format:check   # npm run format fixes it
npm run build:web      # the demo, as the pages workflow builds it
node bin/cli.mjs web/sample-circuits.csv
```

The tables are not in this repository: a transcription error belongs in
[ampacity](https://github.com/mark-brannan/ampacity). A sizing change comes
with a test that asserts numbers, and the pull request says which results move.
See [CONTRIBUTING.md](CONTRIBUTING.md); its "rebase onto
`main`" is for human contributors, and an agent merges `main` into a PR branch
instead.

CI also calls shared workflows from
[mark-brannan/.github](https://github.com/mark-brannan/.github). A pull request
is titled `type(area): summary`, which release-please reads from the squash
commit.
