# eth.rb-benchmarks

Micro-benchmarks and the measured performance record for
[q9f/eth.rb](https://github.com/q9f/eth.rb). They exist so that every
performance claim quoted on the eth.rb pull requests can be re-measured
instead of taken on trust.

This repository is deliberately kept out of the eth.rb gem itself: the
upstream maintainers asked for benchmarks to live in their own repository
([review on #431](https://github.com/q9f/eth.rb/pull/431#pullrequestreview-6210656288)).

- `benchmark/` — the suites (`abi`, `util`, `rlp_key_tx`) and the shared
  harness. Stdlib `benchmark` only; no gem dependencies.
- `docs/PERFORMANCE.md` — the measured baseline, the implemented
  optimizations, and the before/after tables.
- `docs/PERFORMANCE_ISSUES.md` — the per-finding outcome list.

## Running

The suites load an eth.rb working tree rather than an installed gem, so the
numbers always measure a checkout you can name. Point `ETH_RB_ROOT` at any
eth.rb clone (default: a sibling `../eth.rb` directory):

```shell
rake bench                    # every suite
rake bench:run[abi]           # one suite: abi | util | rlp_key_tx
rake bench:compare            # previous run vs latest run, per case
SAMPLES=1 rake bench          # quick smoke run
ETH_RB_ROOT=~/somewhere/eth.rb rake bench
```

Run snapshots are appended to `benchmark/results/` (gitignored) as JSON
lines, so two runs can be compared per case with `rake bench:compare`.

Median of 5 samples is the default; the published before/after tables were
additionally cleared by a paired, interleaved old-vs-new probe (7 rounds,
alternating order, fresh process per run) to rule out order and warm-up
effects.

## License

Apache-2.0, same as eth.rb.
