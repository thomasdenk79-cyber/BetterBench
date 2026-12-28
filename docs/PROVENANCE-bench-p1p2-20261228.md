# Provenance: branch bench/p1p2-20261228 (2026-12-28)

## What this branch is built on
- Base: `origin/main` = `fee1c80` of **GGZ14/BetterBench** (https://github.com/GGZ14/BetterBench),
  which contains the former worktree-main `9690bc0` (releases v0.6.1, v1.0.0, v26.12.1.1)
  as an ancestor plus upstream PR #9 (multi-turn prefix cache) and #10 (reasoning effort).
- Upstream of record: **goodman-b/BetterBench** (added as remote `upstream`; its `main`
  was `d00ad5e` = tag v0.6.0 at clone time).

## What was lost and how it was recovered
The documented worktree `/srv/community-repos/BetterBench-wt-v060` (branch
`bench/agent-realbetrieb`, tip `0b60381`, "8 commits ahead") no longer exists.
Commit `0b60381` was verified **unreachable** in:
- every git repo under `/srv/community-repos`, `/srv/luni-repos`, `/srv/edi-repos`, `~`,
- all GGZ14/BetterBench refs incl. all `refs/pull/*/head`,
- all goodman-b/BetterBench refs.

The committed agent-cycle/suite work (content.py, suite.py, agent-cycle runner,
tests/test_agent_cycle.py, MD report rev11) is therefore **not recoverable from git**.
Its design is preserved in `/srv/llm-cache/logs/oro-golden-20261222/BETTERBENCH-AGENT.md`.

Two sibling clones of the lost worktree survived with uncommitted changes on top of
v0.6.0 (`d00ad5e`). Both were carried over with `git apply --3way` (conflicts resolved
additively; no change dropped):

1. `/srv/community-repos/BetterBench-rev9-adapter-20261220`
   - `cli.py`: `--unique-nonce/--no-unique-nonce`, `--chat-template-kwargs` (run + ab),
     `_json_object` parser.
   - `config.py`: `chat_template_kwargs` field, `extra_body()`, load validation.
   - `runner.py`: `extra_body` wired into single-stream, prefill and paired A/B calls
     (merged with upstream `reasoning_effort` body via new `_extra_body()`).
   - `multiturn.py` (restoration-side, not in the original diff): same merge so the
     cache sweep honours `chat_template_kwargs` too.
   - `uv.lock` (untracked there) not carried over; upstream pins deps in pyproject.
2. `/srv/community-repos/BetterBench-rev9-client-accounting-20261221`
   - `client.py`: fail-closed on `finish_reason` in {abort, server_interrupted},
     fail-closed on SSE `error` events, exact `reasoning_tokens`/`answer_tokens`
     from `usage.completion_tokens_details` with `reasoning_tokens_source`.

## Verification of the carry-over
- `python3 -m compileall betterbench tools` clean.
- Full pytest suite (206 tests) passes on the merged tree.

## Next work on this branch
P1 (measurement core) and P2 (provenance) items from
`/srv/llm-cache/logs/oro-golden-20261222/BETTERBENCH-FINAL-REVIEW.md`, adapted to
the current tree (items that only existed in the lost suite.py are recorded as
not-applicable-with-reason in the task report).
