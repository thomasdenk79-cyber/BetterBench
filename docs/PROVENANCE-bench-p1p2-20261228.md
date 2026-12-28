# Measurement-core and provenance changes (2026-12-28)

Based on `GGZ14/BetterBench` `fee1c80` (v26.12.2.2). A scoped commit
series (P1-P13; see `git log origin/main..HEAD`):

1. Restore the measurement core: per-run `token_source`, decode-wall token-weighted
   aggregate and end-to-end wall rate, multi-turn cache/provenance helpers,
   `results.schema.json`, and `schema_check.py`.
2. Restore provenance: `env.revision` (full git SHA), full 64-hex `corpus_hash`,
   `measurement` block (`timing`, `tokenization`, `token_source_runs`,
   `comparability_caveat`), and visible provenance warnings in Markdown and HTML.
3. Keep the prompt-processing (prefill) sweep cold on every pass, independent of
   `--no-unique-nonce`. Only `--prefill-cacheable` (config `prefill_cacheable`)
   sends a byte-identical prompt on purpose, for measuring prefix-cache reuse.
   Reports show `prefix-cache hit (med)` per depth and warn at >=50% reuse.
   Old results without `prefill_cacheable` are labelled as legacy runs rather
   than claimed cold.
4. Record `token_sources` for prefill and concurrency sweeps and an aligned
   per-run `cached_share`, so sweep-only runs have a known tokenization source
   and missing `cached_tokens` values cannot be paired with the wrong runs.

## Rationale

Timings are client-side wall clock around the HTTP stream; token counts come from
the server's `usage` block unless a run fell back to chunk counting. Mixing the
two without recording which happened makes rates incomparable. A prefill sweep
that reuses a cached prefix measures cache lookups instead of prompt processing;
the cold-per-pass nonce makes that failure visible in the report.

## Validation

- `pytest -q`: 254 passed, including golden HTML, schema, legacy-envelope
  compatibility, cold-prefill wiring and measurement-block tests.
- Real-server smoke on Qwen4-35B-A3B (`--no-unique-nonce`): 0% prefix-cache
  hits at every prefill depth (2k/8k/16k/32k/64k), TTFT 675 ms at 1527 tokens
  and 13.09 s at 47086 tokens; post-P3/P4 measurement block reports
  `tokenization=server_usage`.
