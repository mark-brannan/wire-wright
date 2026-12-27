# wire-wright

[![wire-wright web demo](.github/images/web-demo.png)](https://mark-brannan.github.io/wire-wright/)

**[Try it in your browser](https://mark-brannan.github.io/wire-wright/)** —
edit a circuit list, watch each wire size and fuse update as you change a
row, and see which rule decided. It runs the same code as the CLI below
(`web/app.js` bundles `lib/calc.js` with esbuild; nothing is retyped —
`test/web-bundle.test.mjs` proves the two agree).

ABYC E-11 wire gauge, ampacity, and fuse sizing for small-craft DC
circuits. Reads a CSV circuit list, prints a sizing table, and flags
circuits whose inputs are still guesses.

```
npx wire-wright@alpha circuits.csv
```

## Method

For each circuit, the conductor is the **larger** of:

1. **Voltage-drop minimum** — circular mils = 10.75 × amps × round-trip
   feet ÷ allowable drop volts, at 3% (critical circuits) or 10%
   (non-critical).
2. **Ampacity minimum** — smallest conductor whose allowable amperage,
   derated for engine spaces and bundling, carries the load
   (ABYC E-11 Table 6A).

The fuse/breaker is the smallest standard rating at or above 125% of a
continuous load (100% if flagged non-continuous), and never above the
derated ampacity of the chosen conductor — the conductor is upsized if no
standard rating fits that window.

The 125% floor is the National Electrical Code's continuous-load rule
(NFPA 70 §210.20(A)), not a marine one: 33 CFR 183.455 and ABYC E-11
(2003) §11.12.1.4 only cap the fuse at 150% of conductor ampacity.
Whether a later E-11 edition carries the 125% rule is unverified.

## Data provenance

Ampacity values, engine-space correction factors, and bundling derates are
transcribed from ABYC E-11 Table 6A as republished with ABYC's permission
at <https://boathowto.com/wiresize/wiresize_tables_abyc.pdf>. The
voltage-drop formula (K = 10.75, copper DC) is the standard E-11 method;
this implementation's output is test-verified against the ABYC 3% and 10%
conductor-size lookup tables from the same document (`npm test`).
The `bundle` column counts current-carrying conductors, as ABYC E-11 (2003)
§11.16.1.3.8.1 does; that clause's 24 in threshold is for AC systems, and
the republished DC table names no length, so none is applied here.

## CSV columns

| column                         | required | meaning                                                                      |
| ------------------------------ | -------- | ---------------------------------------------------------------------------- |
| `name`                         | yes      | circuit label                                                                |
| `amps`                         | yes      | continuous current, A                                                        |
| `length_ft`                    | yes      | conductor length source → device → source (round trip), ft                   |
| `drop_pct`                     | no       | 3 (default, critical) or 10                                                  |
| `voltage`                      | no       | system voltage, default 12                                                   |
| `engine_space`                 | no       | true/false, default false                                                    |
| `bundle`                       | no       | current-carrying conductors bundled together, default 1                      |
| `insulation_c`                 | no       | insulation rating °C, default 105                                            |
| `continuous`                   | no       | default true; false uses 100% fuse target                                    |
| `amps_source`, `length_source` | no       | `guess` / `spec` / `measured` — anything not `measured` is flagged in output |
| `status`                       | no       | e.g. `planned` / `installed` — non-installed flagged                         |
| `notes`                        | no       | free text, passed through                                                    |

If unsure of the `bundle` count, count high: too high a count never picks a
thinner wire, only the same, a thicker one, or no size or fuse if none fits.

## Limits

- DC only, copper conductors, AWG 18 through 4/0.
- Sizing is per-circuit; it does not sum loads, check panel totals, or
  verify fuse interrupt ratings (AIC) — lithium banks need the fuse type
  their battery manufacturer specifies (typically Class T).
- Output is informational. Physical installation is governed by ABYC E-11
  itself and whoever surveys your boat.

## License

MIT.
