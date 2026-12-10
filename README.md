# scribe

[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-6B57FF?logo=claude&logoColor=white)](https://claude.ai/code)
[![CI](https://github.com/TadMSTR/scribe/actions/workflows/ci.yml/badge.svg)](https://github.com/TadMSTR/scribe/actions/workflows/ci.yml)
[![Python versions](https://img.shields.io/badge/python-3.11%2B-blue)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**A deterministic extractor that turns a Claude Code transcript into a structured event log, so session summaries stop being guesswork.**

Summarizing a coding session is normally set up as: hand a model the conversation text and ask it what happened. That fails for a reason that has nothing to do with the model. The conversation text is a small and unrepresentative fraction of the session — the tool calls, the commands, the file edits and their results are all in the transcript, and none of them are in the text.

Scribe extracts them first.

---

## The measurement that motivated this

Claude Code writes each session to a JSONL transcript. The pipeline scribe replaces parsed those transcripts by keeping user text and assistant text and skipping everything else. Measured against one real 2.5 MB session:

| Block type | Count | Characters | Fate under the old parser |
|---|---:|---:|---|
| user text | 12 | 1,733 | kept |
| assistant text | 35 | 32,262 | kept |
| `tool_use` | 176 | 227,893 | **dropped** |
| `tool_result` | 176 | 261,658 | **dropped** |
| `thinking` | 96 | — | dropped |

**33,995 of 523,546 characters — 6.5% — reached the summarizer.** The prompt then asked that model to "mention file names, function names, tool names, and concrete outcomes": a category of fact that had been removed from its input. A capable model degrades to filler under that instruction; a smaller one invents plausible file paths. Both look like a model-quality problem, and neither is.

Running scribe over the same session captures all 176 tool events.

## Why not just stop dropping the tool blocks

Three reasons, and the extractor addresses all three at once:

| Problem with raw tool bodies | What scribe does |
|---|---|
| **Cost.** Full-fidelity tool traffic runs roughly $26/month against a $30 allowance. | Compresses each call to a name, a bounded argument digest, exit status and the path or command it touched. |
| **Secrets.** Raw `tool_result` bodies carry `docker inspect` env blocks and `Bearer` headers verbatim into a file that then gets indexed. Measured across 429 real transcripts: **8,015 secret-shaped values in 324 of them (76%)**. | Redacts at extraction time, and reports a count so you can tell "found nothing" from "did not run". |
| **Granularity.** Per-turn summarization cannot express a cross-turn finding, because the summarizer never sees two turns at once. | Emits the whole session as one document. |

## What it produces

```bash
python -m scribe.extract path/to/transcript.jsonl --json | jq '.stats'
```

```json
{
  "turns": 12,
  "tool_events": 176,
  "tool_results": 176,
  "failures": 4,
  "raw_content_chars": 642858,
  "extracted_chars": 194667,
  "compression_ratio": 0.3032,
  "token_estimate": 48667,
  "secrets_redacted": 45,
  "degradation_level": 1,
  "budget_exceeded": false
}
```

The document is a list of turns. Each turn carries the user's message, the assistant's replies, every tool call as an event, and a **rollup** — files read, files written, commands run, MCP tools called, failures, tickets, PRs and git refs, all derived in code rather than inferred by a model:

```json
{
  "turn_uuid": "9f2c1e4a-…",
  "user_text": "Check the release workflow",
  "events": [
    {"seq": 0, "tool": "Bash", "kind": "bash",
     "target": "gh run list --workflow release.yml", "ok": true,
     "result_digest": "completed  success  v0.5.1  …"}
  ],
  "rollup": {
    "commands": ["gh run list --workflow release.yml"],
    "files_written": ["/repo/CHANGELOG.md"],
    "tickets": ["#843"],
    "prs": ["TadMSTR/scribe#1"]
  }
}
```

That rollup is what makes a summary checkable. A digest claiming a file was edited can be tested against `files_written` — deterministically, with no second model involved.

Since 0.18.0 (event-log `schema_version` 2) the document also records:

- **`entrypoint`** — `sdk-cli` for `claude -p`, `sdk-ts` for an SDK host, `cli` for the terminal.
- **`subagents`** — one entry per Agent call: `subagent_type`, `description`, `background`,
  `agent_id`, `status` (the result's own, or the background task-notification's), and the
  path of the subagent's transcript with whether it existed at extraction. The subagent's
  transcript itself is never read.
- **`compactions`** — one entry per compact boundary: `ts`, `turn_index`, `trigger`,
  `pre_tokens`, `post_tokens`. The post-compaction recap is still excluded from the text.
- **`background_pending`** — background tasks launched in the final turn with no
  task-notification yet.
- **`queued_input`** on a turn — a `<task-notification>` the harness delivered while the
  turn was running (a `queued_command` attachment), counted in `stats.queued_commands`.
  Earlier versions dropped these, so a background subagent's result that arrived mid-turn
  never reached the event log.

A version-1 log reads back with `subagents`, `compactions` and `background_pending` as
`null` — **not recorded** — never as an empty list, which would claim there were none. A log
with a newer `schema_version` than the build understands is refused.

Without `--json` you get a readable rendering of the same thing.

## Install

```bash
git clone https://github.com/TadMSTR/scribe.git && cd scribe
python -m venv .venv && .venv/bin/pip install -e ".[dev]"
.venv/bin/python -m scribe.extract ~/.claude/projects/*/SESSION.jsonl
```

The extractor has **no runtime dependencies** and makes no network calls. That is deliberate and worth keeping: it is the one component that reads raw transcripts, which are the least trustworthy input in the system.

## Design commitments

**Read-only on transcripts.** Scribe never writes to `~/.claude/projects/*/*.jsonl`. Those are the only durable record of what happened, and Claude Code already deletes them `cleanupPeriodDays` after their last write (default 30, configurable). The test suite asserts this on both content and mtime rather than trusting code review.

**Redaction is counted, not just applied.** `secrets_redacted` is a number. "No secret appears in the output" is also true of an extractor that produced nothing, so absence alone proves nothing — the count is what shows the filter ran.

**Redact before truncating.** A digest is a truncation, and truncating first can cut a token in half and leave the leading half. A shorter fragment of a credential is not a safer one.

**Tool identity is never discarded.** When a session exceeds the byte budget, scribe drops result digests first, then argument digests, then *tightens* targets — never removing them. A Bash event's target is its command line, the single most valuable fact in the log. If even the floor exceeds the budget, it says so via `budget_exceeded` rather than shipping a stripped log that looks like a quiet session.

Measured across 429 real transcripts at the default 200,000-character budget: 74% need no degradation at all, the busiest reaches the bottom of the ladder, and 5 exceed the budget on user and assistant text alone.

## Options

| Flag | Default | Meaning |
|---|---|---|
| `--json` | off | Emit the event log as JSON instead of a readable digest |
| `--indent N` | compact | Pretty-print the JSON |
| `--max-chars N` | `200000` | Byte budget before degradation; `0` disables it |

Exit codes: `0` success (including an empty session, which is a real outcome), `2` the transcript could not be read.

## Architecture

Seven components: extract, summarize, writeback, qc, journal, recover, state.

The ordering that matters most is the one in the middle — **the event log is written to disk
before the model is called, not after.** Everything scribe knows about a session is already
persisted by the time anything can fail, so a crashed or rate-limited run still leaves complete
evidence behind. A pipeline that summarized first and persisted second would lose the session
and the record of it together.

```mermaid
flowchart TD
    T["Claude Code transcript<br/>~/.claude/projects/**/*.jsonl"]
    E["extract<br/>deterministic, no model"]
    L[("event log<br/>eventlogs/session-id.json")]
    S["summarize<br/>the only model call"]
    Q["qc<br/>grounding gate"]
    D[("digest<br/>digests/agent/date.md")]
    ST[("state<br/>scribe.sqlite3")]
    J["journal"]
    R["recover"]

    T -->|read-only, never written| E
    E --> L
    L -->|persisted BEFORE any model call| S
    S --> Q
    Q -->|grounded| D
    Q -->|rejected| ST
    E --> ST
    L -.->|replays a past session| J
    ST -.->|finds lost or provisional digests| R
    R -.->|rewrites from the event log| D

    classDef store fill:#e8eef7,stroke:#48607f,color:#17212f
    class L,D,ST store
```

Two consequences of that shape are worth naming, because they are what the design buys:

- `recover` can rebuild a digest without the transcript, because the event log is the input to
  summarization rather than a by-product of it.
- `extract` is the only component that reads a transcript, and it never writes to one. That is
  asserted in the test suite against both content and mtime, not just documented here.

## The rest of the pipeline

```bash
python -m scribe run                 # dry run: discover, extract, check. No network.
python -m scribe run --live          # live run: also summarize and write
python -m scribe events SESSION_ID   # print the event log behind a digest
python -m scribe qc --digest D --events E   # exits non-zero on an ungrounded digest
python -m scribe journal             # SessionStart hook payload for this agent
python -m scribe recover             # report sessions whose digest was never written
python -m scribe recover --apply     # reopen them, so the next run redoes them
python -m scribe index --rebuild     # regenerate index.jsonl from the digests on disk
python -m scribe index --check       # exits non-zero on drift, or on a session with >1 block
python -m scribe session SESSION_ID --brief   # everything scribe holds about one session
```

**`run` defaults to a dry run.** It discovers finished sessions, extracts them and reports —
without constructing a provider, reading a credential or calling anything. The mode that
spends money and sends data off the machine has to be asked for by name.

**A dry run may observe; it must not process.** It writes no digest and no event log, and it
does not advance a session's read offset or mark it summarized, so the live run that follows
still has everything to do (vikunja#902). What it *does* write is discovery's own record of
what is on disk — a transcript's size and mtime — because an observation says what was seen,
not what was handled (invariant 8). Measured on the live corpus, one sweep touches ~460 such
rows. That is the pass doing its job, not a leak in the guarantee: `scribe run` earlier said
it wrote *nothing*, which was never true of discovery and is the claim #902 corrected.

A session is finished once its transcript has been idle past a quiet period, because the Stop
hook fires per *turn* and there is no session-end signal. That inference can be wrong in one
direction — Claude Code appends to an existing transcript when a session resumes — so state
records how far the file was *read*, and growth past that offset makes a session live again
regardless of its status.

### When the provider is down

A provider outage delays digests; it does not lose them and it does not spend their retry
budget. Each call is still tried 3 times with backoff. If the session's last attempt failed
because the provider did not answer at all, scribe writes no block, touches no state, and leaves
the session pending. "Did not answer" is narrow on purpose: a connection refused or timed out
(`ConnectError`, `ConnectTimeout`, `PoolTimeout`), a connection closed mid-protocol
(`RemoteProtocolError`), a 429 or a 5xx. Its read offset has not moved, so the next sweep
offers it again. A timeout is not in that list, for httpx or for `claude-cli`: a slow answer can
be the input's fault, so it spends retry budget like any other failure. An endpoint that
accepts the connection and then never answers is therefore not deferred.

**One deferral is a suspicion; two in a row is an outage.** The next session is the probe. If
it also finds the provider down, the sweep stops calling the provider, and the remaining
sessions are counted as *not attempted* and left pending. If the provider answers any session
in the sweep, before or after the deferred one, that session's failure was its own: it is
re-run onto the provisional path, and its retry budget bounds it. That holds when it is the last
or only session too, as long as something else in the sweep got an answer.

One case is not bounded, and it is accepted: two deferrals in a row with nothing answered
before them read as an outage, so the sessions behind them wait. It takes two sessions whose own
requests each make the endpoint refuse, drop or 5xx. Telling that apart from an outage would
need a per-session deferral count in the state DB.

```
live: 8 session(s), ...
  !! provider unavailable: 2 deferred, 6 not attempted -- left pending, no retry budget spent; the next sweep retries them
```

Everything else spends one of `state.MAX_PROVISIONAL_ATTEMPTS`, as before, because the
failure can be a property of the input. That covers an unparseable response envelope, a 4xx
other than 429, and a read or write timeout or dropped stream (the provider was reached and was
slow or cut off). A request that could not even be built or encoded fails at once and is not
retried.

There is no fallback provider. A late digest is acceptable; a lost or silent one is not. That
is why the exit code changes:

| `scribe run` exit code | meaning |
|---:|---|
| `0` | the sweep ran; any failures are in the output and in the state DB |
| `2` | config error |
| `69` | the provider was unavailable. Sessions were left pending and nothing was lost (`EX_UNAVAILABLE`, `run_cli.EXIT_PROVIDER_UNAVAILABLE`) |

`69` is meant to make a cron wrapper report the sweep as failed. A wrapper that treats only
`0` (and its own lock-skip code) as success needs no change to raise it.

### Three tiers, and how to get between them

What scribe keeps is layered by cost, and each layer is reachable from the one above it:

| Tier | Where | Size per session | Indexed |
|---|---|---|---|
| **Digest** — what happened | `~/.local/share/scribe/digests/<agent>/<date>.md` | ~2 KB | yes — by whatever indexer you point at it (forge uses qmd) |
| **Event log** — the evidence | `~/.local/share/scribe/eventlogs/<session-id>.json` | ~190 KB | **no** |
| **Raw transcript** — everything | `~/.claude/projects/*/*.jsonl`, and Backrest | ~2.5 MB | no |

The middle tier is the one that makes a digest checkable after the fact. It is written
**before** the summarization call, so a run whose model call failed still leaves a complete
record of what it saw — which is the case you most want it for — and a replay can skip
re-extraction.

Going from a digest line to its evidence is a lookup, not a search. Every block carries its
session id in the anchor comment above it:

```bash
sed -n 's/.*session:\([^ ]*\).*/\1/p' ~/.local/share/scribe/digests/research/2026-09-15.md
python -m scribe events "$SESSION_ID" | jq '.turns[].rollup'
python -m scribe qc --digest "$DIGEST" --events "$(python -m scribe events "$SESSION_ID" --path)"
```

**Event logs are deliberately not indexed**, and live in a sibling directory rather than
under `digests/` so that stays true by construction. They are evidence reached *from* a
digest, not a search target; indexing ~39 MB of tool arguments would swamp the digest signal
in every semantic query. They are also the least redacted thing scribe keeps, so they are
written `0600` inside a `0700` directory, like everything else derived from a transcript.

Retention is settled: **keep everything.** The measured corpus is 429 sessions in ~39 MB,
growing at roughly 0.46 GB/year. There is no pruning and none is planned.

### Looking up one session: `scribe session`

```bash
python -m scribe session 61ec60fe-1be6-4dcf-8ba6-39236367d397 --brief
python -m scribe session 61ec60fe-1be6-4dcf-8ba6-39236367d397 --json | jq '.eventlog.subagents'
```

One read-only JSON object with everything scribe holds about a session, so nobody has to
join the transcript, the state DB, the event log, the digests and the run records by hand.
**The shape is a contract**, versioned in its `schema` field (`scribe.session/1`):

| field | what |
|---|---|
| `session_id`, `agent`, `entrypoint`, `started_at`, `ended_at` | identity |
| `found` | whether scribe has any trace of the session |
| `transcript` | `path`, `exists`, `size_bytes`, `last_write`, `expires` (from `[discovery] transcript_retention_days`, else `"unknown"`) |
| `state` | the state-DB row: `status`, `attempts`, `last_error` (redacted), offsets |
| `eventlog` | `path`, `schema_version`, `stats`, `subagents`, `compactions`, `background_pending` (`"not recorded"` on a version-1 log) |
| `blocks` | every digest block: `file`, `turn_uuid`, `provisional`, `render_mode`, `chars`, `current` |
| `runs` | the session's run records, a fixed set of fields |
| `closing_statement` | the text the headless path would quote, its `chars`, `source` and `turn_index`; or `null` with `closing_statement_reason` |

Two rules hold for every field. **It writes nothing:** the state DB is opened read-only, and
nothing calls a provider. (SQLite itself updates the WAL `-shm` index on any read; it holds no
database content.) **It prints no content beyond the redacted event log:** paths, ids,
counts and statuses are fine; text appears only where the event log already holds it. Run
records pass through a fixed field list, so a record's ungrounded `claims` and its
`contamination_excerpt` never appear. Exit codes: `0` found, `1` no trace, `2` usage or
config, `3` the lookup failed or a source could not be read (named in `errors`). A missing
transcript is not an error; it is what a session older than the retention
period looks like.

### Using a different indexer

scribe does not depend on any indexer. It writes plain markdown and leaves indexing to
whatever you run: forge happens to use qmd, whose `session-digests` collection globs
`<output_dir>/**/*.md`, but there is no qmd code in scribe. Whichever indexer you use, it
has two rules to follow:

1. **Index `output_dir`.** Every digest is a `.md` file under it, at `<agent>/<date>.md`.
2. **Never index `eventlog_dir`.** Those files are evidence you look up from a digest, not
   something to search. They are large, less redacted, and would drown out the digests in
   every query. The directory sits next to `output_dir`, not inside it, so a glob over
   `output_dir` can't pick them up by accident.

A **pull** indexer (one that globs a directory) needs nothing else. A **push** indexer, which
has to be told what changed (a vector DB, Meilisearch, OpenSearch behind an API), gets
two more things to work with:

**`index.jsonl`, an append-only manifest.** scribe appends one line each time it writes a
block:

```json
{"path": "research/2026-09-23.md", "sha256": "…", "agent": "research", "date": "2026-09-23",
 "session_id": "…", "turn_uuid": "…", "provisional": "", "eventlog_path": "….json",
 "written_at": "2026-09-23T19:40:02+00:00"}
```

| field | meaning |
|---|---|
| `path` | the digest file, **relative to `output_dir`** |
| `sha256` | hash of **this block** (anchor line through closing marker), not of the file |
| `agent`, `date` | the directory and the day the digest was filed under |
| `session_id`, `turn_uuid` | the block's identity, as written in its anchor |
| `provisional` | `""` for a real digest, `"placeholder"` or `"suppressed"` for a stand-in (see [When a digest is not written](#when-a-digest-is-not-written)) |
| `eventlog_path` | the event log, relative to `eventlog_dir`; `""` if there is none |
| `written_at` | when the line was appended; `null` on a rebuilt line. Informational only, never checked |

By default it lives next to `output_dir`, at `<output_dir>/../index.jsonl`, and is created
`0600`. Put it somewhere else with `[index] manifest_path`. scribe refuses to load a
config that puts it inside `output_dir` or `eventlog_dir`.

**Digests are not write-once, so a consumer needs two rules:**

- **Each record is identified by `(path, turn_uuid)`, and the last line for that pair
  wins.** A stand-in block is replaced in place when its real digest arrives. That keeps
  the same `turn_uuid` and produces a second line with a new `sha256`.
- **Index whole files.** Any number of sessions share one daily file, so the same `path`
  shows up again with different `turn_uuid`s. Whenever a line names a `path`, re-ingest
  that whole file; don't try to rebuild it from the block records.

If you only want real digests, filter on `provisional == ""`.

The manifest is **derived state**. Every field except `written_at` can be recomputed from the
digests themselves. `scribe index --rebuild` regenerates it from the files, which is how
digests written before the manifest existed get added to it. `scribe index --check` does the
same rebuild in memory and exits `1` on any missing, stale, changed or malformed line, so a
manifest that has drifted from the digests gets caught. It also enforces **one block per
session**: a session with more than one final block anywhere in the corpus is named with its
blocks. That is not drift, `--rebuild` cannot fix it, and it exits `4` (drift, `1`, takes
precedence when both are present).

**A superseded block gets a tombstone line.** From 0.18.0 a block for a session that already
has blocks in the file replaces them, except a stand-in beside a real digest (see [When a digest is not written](#when-a-digest-is-not-written)),
and each removed `(path, turn_uuid)` gets a line with `provisional: "superseded"`, `sha256: ""`
and an extra `superseded_by` naming the turn that replaced it. A consumer filtering on
`provisional == ""` skips it without knowing about it; one that tracks records drops the key. Run `--rebuild` when no sweep
is in progress. A line appended during the rebuild can be lost, and `--check` will then
report it as missing.

**`[index] on_digest_written`, an optional notification.** An argv list, run once for each
block written, after its manifest line is in place, with the digest's absolute path
appended as the last argument:

```toml
[index]
on_digest_written = ["/usr/local/bin/my-indexer", "--file"]
on_digest_written_timeout_seconds = 30   # default; a guess, not a measurement
```

It is run without a shell and with stdin closed, and it does **not** inherit scribe's
environment. That environment holds the summarizer's API key, which an indexer has no use
for. The hook gets `PATH`, `HOME`, `USER`, `LOGNAME`, `LANG`, `LC_ALL`, `LC_CTYPE`, `TZ` and
`TMPDIR`, plus any variables you list by exact name in `on_digest_written_env` (for example
the indexer's own token). It gets a timeout, and a hook still
running at the deadline is killed along with its child processes. **A string value is
rejected when the config loads:** the path appended to the command is built from an
agent name that comes from outside scribe, so passing a string through a shell would open a
command-injection hole. Hook failures never affect the run. They are counted
(`on_digest_written: N ok, M failed` in the run output, `hook_ok` / `hook_failed` in
`--json`) and never change whether a digest was written.

**`[discovery] emit_frontmatter = true`, optional YAML frontmatter.** Off by default. When
on, each daily file starts with `agent`, `date`, `source: scribe` and `session_ids`. The
per-block anchors don't change, and the journal preview reads the file exactly as before;
a test runs the reference parser over both forms to prove it.

The `<agent>/` partition comes from the transcript's project directory. It isn't configurable
yet.

### Feeding the SessionStart injection

Digests are also **pushed**, not only retrieved. `python -m scribe journal` emits the JSON a
Claude Code `SessionStart` hook writes to stdout, built from this agent's two most recent
digests:

```bash
CLAUDE_PROJECT_DIR=~/.claude/projects/sysadmin python -m scribe journal | jq -r \
  '.hookSpecificOutput.additionalContext'
```

`hooks/session-start.sh` is the wrapper to register. Point `SCRIBE_PYTHON` at an interpreter
that can import scribe:

```json
"hooks": { "SessionStart": [ { "matcher": "", "hooks": [
  { "type": "command", "command": "/path/to/scribe/hooks/session-start.sh" } ] } ] }
```

**`hookSpecificOutput.additionalContext` is the field that carries content.** A hook emitting
a bare `systemMessage` is dropped for agent sessions, so the status line this also emits is an
operator signal in a terminal, not a delivery mechanism. That asymmetry was measured, not
assumed, and it is why the payload is shaped the way it is.

This replaces an injection that read a journal written by a component being retired. The
format needed no porting — the incumbent's parser, run over a real scribe digest, produced 177
lines of clean output unmodified — so what moved is the directory and what is asserted is
agreement: `tests/reference/recent_memory_preview.awk` holds that parser verbatim and
`tests/test_journal.py` requires byte-for-byte equality with it. The point is to fail the day
the digest format drifts, which is the day a `SessionStart` hook would otherwise start
injecting an empty block and say nothing about it.

Absence is reported rather than inferred. "scribe has not run yet" and "scribe is writing
somewhere else" produce the same empty injection and are distinguished only by the status
line, which names the directory it looked in.

### When a digest is not written

Not every run produces a digest. Three outcomes write a block that is *not* a summary, and
each is marked as such in the block's own anchor:

| body | anchor | meaning |
|---|---|---|
| a digest | no `provisional:` attribute | final; never overwritten by a block for the same turn, and replaced only by a later block for the same session (below) |
| `render_failure` placeholder | `provisional:placeholder` | the model call or the schema failed (an outage writes nothing instead; see [When the provider is down](#when-the-provider-is-down)) |
| suppression note | `provisional:suppressed` | the contamination guard fired |

| headless rollup only | `provisional:pending` | a headless session was still waiting on work it started (see below) |

A provisional block is **replaced in place** by the first real digest that arrives for the
same turn, and a placeholder's or suppression's session is offered again for a bounded number
of sweeps (`state.MAX_PROVISIONAL_ATTEMPTS`). A final block is never overwritten by a block
for the same turn, including by a later placeholder.

**A later block for the same session replaces the earlier ones.** A sweep summarizes the whole
session every time, so when a session was still active at one sweep and quiet at a later one,
the later block is a cumulative re-summary of everything the first said. Before 0.18.0 both
stayed: 46 of 681 sessions since 2026-10-01 had 2–5 blocks (64 across the whole corpus), and
qmd indexed every version.
Developer session 808a51cf's first block said 136 tests passed, and its second said 198. Now
the new block takes the first block's place in the daily file (heading kept, anchor moved to
the new last turn) and the others are removed, in one atomic replace. The exception is a
stand-in: when the later sweep fails or the contamination guard suppresses it, its
`placeholder` or `suppressed` block is appended beside the real digest rather than replacing
it, and the next real render replaces both. The run record counts
them in `superseded_blocks`, and `index.jsonl` gets a tombstone for each.

### Headless sessions: the agent's own closing statement

For a session nobody was watching — a dispatcher's `claude -p` run — the agent ends by writing
a report for whoever reads it later, and that report is better evidence than a model's summary
of it. Measured on one writer run, the LLM digest made six errors the closing statement did
not: a drafter's interim state shown as final, a caveat recorded as a decision, PR numbers
listed as tickets. So for these sessions scribe writes the closing statement **verbatim**,
plus a rollup generated from the event log, and calls no provider:

```toml
[summarize.headless]
entrypoints       = ["sdk-cli"]   # which entrypoints count as headless; empty = feature off
agents            = []            # optional allowlist; empty = every agent
min_closing_chars = 800           # below this, fall back (see below)
```

**Off by default.** The block quotes the final turn's last text as a markdown blockquote
between `<!-- scribe:verbatim -->` and `<!-- /scribe:verbatim -->`, under a `#### Closing
statement` subhead and a line saying it is the agent's own statement and not a scribe summary.
Being a blockquote, it never reaches the SessionStart journal preview, which keeps only
headings and `- ` bullets; the subheads tell the preview's reader whose text is whose.
Markdown headings, setext underlines and HTML-comment lines in it are backslash-escaped, so a
quoted `## Summary` cannot open a section and a quoted anchor cannot be read as a block
boundary. Below it, under a `#### Rollup` subhead, the rollup: the
same `Artifacts` and `Tickets` sections and caps as an LLM digest, then `PRs` (kept apart from
tickets), `Commits` (from `git_commit` results and `git commit` output), `Tasks` (queue tasks
with the last status the session set) and `Agents` (subagents with type, background and
status). The closing statement is read from the event log, so `scribe recover` can rebuild the
block after the transcript has aged out.

Each way out is recorded in the run record's `render_mode`:

| `render_mode` | when |
|---|---|
| `verbatim` | the final turn's text, or the previous turn's when the final one is under `min_closing_chars` (a session that ends on a background task's notification often writes its real summary one turn earlier) |
| `verbatim-fallback-llm` | both are short, or the contamination guard fires on the statement; the normal digest is written. `closing_reason` says which |
| `pending` | the final turn launched background work that has not reported back, or holds a tool call with no result. A rollup-only `provisional:pending` block is written, and the session's next block replaces it |
| `llm` | the session is not headless |

A pending block is marked summarized rather than provisional, so it spends no retry budget
while a session waits on a two-hour CI run, and its final turn is left unprocessed so that the
notification's arrival re-renders it even when it lands in the same turn. A session killed
while waiting keeps the rollup-only block.

The contamination guard and the post-render redaction run over the quotation as over a
model's digest, because it reaches the same index and the same SessionStart injection. The
quotation and the rollup items are redacted before they are prefixed, with their line breaks
normalized first: a `> ` or `- ` prefix, or a break other than `\n`, would hide a `key: value`
line from the line-anchored rules. Their hits count in `post_render_redactions` with the rest,
with one exception the guard has for every block: a matched value that already contains a
`«redacted»` marker is replaced but not counted (it is indistinguishable from the residue of an
earlier redaction), so such a session reads 0 although nothing reaches disk.
Measured over 222 writer and security sessions: 219 rendered verbatim, 2 fell back on a guard
fire (both sessions *about* the `n/N` notation), 1 on a short final text, and none came near
the 8,000-character cap on assistant text.

### Why a long field does not become a placeholder

A schema violation produces a placeholder, so what counts as a violation decides what gets
lost. Two things can be wrong with a response, and only one of them is worth discarding a
session over:

| class | fields | over the cap means | so |
|---|---|---|---|
| **bounded** | `done`, `artifacts`, `tickets` | the model invented entries — the log cannot support that many | reject, not retryable |
| **unbounded** | `found`, `decisions`, `open_items` | the model went long — free prose, nothing bounds it | truncate, mark, and write |

Any cap on free prose is an arbitrary cliff, so rejecting at one trades a whole session for a
surplus bullet. The cap is still **declared** to the model in the JSON schema — that is what
makes it shed to fit, and truncation is only the backstop for when shedding is not enough.

This distinction is the one thing to preserve here. It was diagnosed three times as "the cap
is too low" (#849, #872, #884) and fixed three times by raising a number, which relocates the
cliff rather than removing it. Do not read the written corpus as evidence a cap is safe: it is
right-censored by that very cap, so the survivors top out below it no matter where it is set.

#### Where a bounded cap comes from

A fourth raise would have decayed on the same schedule: `tickets` was set above an observed
ceiling of 76 and 38 event logs later the ceiling was 104, which cost a faithful digest
(vikunja#901). So the bounded caps are no longer chosen from a corpus snapshot at all — each
is derived from **that session's own event log**, which is known before the model is called:

| field | denominator | headroom | floor |
|---|---|---|---|
| `done` | `stats.tool_events` | 0.5x | 200 |
| `tickets` | `rollup.tickets` | 1.5x | 100 |
| `artifacts` | `files_written` ∪ `prs` ∪ `git_refs` | 2.0x | 100 |

`min(max(ceil(denominator x headroom), floor), floor x 10)`, so the old global becomes a floor
and the cap only ever moves up: no session is rejected that would not be rejected today, and 99% of sessions are
unaffected. The headroom is per field and the gap above the denominator is deliberate — since
the cap is *declared*, one set near the ceiling does not reject, it makes the model shed by a
different amount each run.

The outer clamp is **not** a measured number, unlike everything else here. The denominators
come from a file on disk, so without a ceiling a doctored event log removes the `bounded`
invention guard outright rather than merely widening it. At 10x it can be widened and no more.
It is inert today: the largest derived cap in the corpus is `done` 336 against a ceiling of
2000, so no log comes within 6x of it. Do not tune it towards the corpus.

`done` takes the smallest multiplier because its ratio falls as sessions grow: the largest log
in the corpus has 672 tool events and wrote 37 `done` items. `artifacts` takes the largest
because its denominator undercounts by construction — the prompt asks for *services* and there
is no rollup for them.

Re-measure with `python -m scribe cap-survey`, never by reading the digests:

```bash
python -m scribe cap-survey          # input ceilings, floors, and where the derived cap lands
python -m scribe cap-survey --json   # the same, for a script
```

This is what the run totals mean:

```
written == summarized + suppressed + placeholder
```

plus a fourth counter, `discarded`, for a digest that was produced and then *not* written.
That should be unreachable — it is printed so the claim is checkable rather than assumed. It
was not always: before the provisional marker existed, a placeholder occupied its turn uuid,
the retry succeeded, and `append_block` refused the result. 30 sessions were summarized,
paid for and discarded, and every run reported them as clean (vikunja#872, #868).

`scribe recover` reopens sessions whose blocks predate the marker. It identifies them by
body rather than by anchor — which is exactly why they were unrecoverable — stamps the
anchors, and clears the state so the next run redoes them. Dry by default and idempotent:

```bash
python -m scribe recover              # what would change
python -m scribe recover --apply      # change it
python -m scribe run --live           # then re-summarize
```

It joins on `transcript_path`. A session whose transcript has been deleted is reopened from
its **event log** instead: `load_eventlog` reads the persisted log back into the same
`EventLog` the extractor would have produced, so a digest survives its source (vikunja#873).
Transcripts age out after `cleanupPeriodDays` (default 30) while `eventlogs/` has no cleanup policy, so the log is the
durable copy. Only a session `recover` reopens is ever replayed — an orphaned log whose digest
is already real is left alone. A session with neither input is still reported rather than
reopened; there is genuinely nothing to summarize.

### Exit codes

`recover`'s exit code is an interface — a scheduled detector is wired to it, so it is a
contract rather than a convenience:

| code | meaning |
|---:|---|
| `0` | nothing is lost, **or** an `--apply` run completed |
| `1` | unrepaired loss, and it is recoverable |
| `2` | config error |
| `3` | unrepaired loss that re-running will not fix — no transcript *and* no usable event log |
| `4` | **the tool failed** — it did not assess the corpus, so this says nothing about loss |
| `5` | the state DB is newer than this build understands — upgrade scribe, don't edit the DB |

`index --check`: `0` clean, `1` drift, `2` config, `3` I/O, `4` the manifest is clean but a
session has more than one final block, `5` the check itself failed (`4` and `5` added in
0.18.0; it also prints a count of `provisional:pending` blocks). `session`: `0` found, `1` no
trace, `2` usage or config, `3` the lookup failed.

**`4` and `5` were added in 0.4.0; `0`–`3` did not move.** Before `4` existed, an unhandled
exception — a corrupt state DB, say — exited `1`, which is the code meaning "repairable loss".
A crashed tool was indistinguishable from a real finding, and the only thing preventing an
unattended page was the caller's own guard requiring a report line in the output. Keep that
guard; it just should not have been the only one.

**Poll with the dry run; `--apply` is the repair.** `--apply` returns `0` whenever it
completes, because a repair that reports failure every time it works pages an operator into
ignoring it. And `1` clears when the *loss* is repaired, not when `--apply` runs: a stamped
block is still a stand-in until `scribe run --live` has replaced it.

### The QC gate

The gate this replaces graded a summary for fidelity to its source, and its source was the
already-starved memory file: a faithful summary of an impoverished input scored PASS. The
grader worked; it was pointed at the wrong artefact. So every check here asserts against the
**event log**, never against another summary:

- **Groundedness** — every path, command, ticket and tool name a digest asserts must appear
  in the event log.

  For a **path**, "appear" means the log holds it literally, *or* holds a directory prefix of
  it together with the whole remaining relative tail — a tail of one segment only when the two
  sit within 120 characters of each other — *or* holds it with the leading directories replaced
  by `~`. A digest that writes `/home/user/repos/personal/alpha/tests/unit/test_one.py` where the
  session named the repo and the test file separately is making a true claim about what it was
  shown, and grading it as a hallucination was the single largest source of findings on the live
  corpus (vikunja#876). `~` is read as a literal in the log, never resolved against `$HOME`: a
  gate whose verdict depends on which machine ran it is not one.
- **Event-coverage floor** — a digest referencing too few of the session's events FAILS.
  Without a floor, an extractor regression that silently drops events reads as a clean pass:
  the digest stays perfectly grounded in a log that has lost most of its content.
- **Freshness** — a digest exists and is newer than the transcript it summarizes.

#### Measuring the gate

```
python -m scribe qc-survey                 # grade every block against its own event log
python -m scribe qc-survey --rule literal  # ... under the pre-vikunja#876 rule, for comparison
python -m scribe qc-survey --bucket absent # the claims no tolerance reaches — the control set
python -m scribe qc-survey --probe         # re-derive the segment floors from foreign claims
python -m scribe qc-survey --probe-spans   # price the trim tolerance the span routes decline
```

Read-only: it writes only to stdout or an explicit `--out`. Grading is **per block**, each
against the log named in its own anchor — a daily digest holds many sessions, and grading the
file against one of their logs reports 92% failure with every finding false (vikunja#852).

Every finding is attributed to a named cause, not just the path ones — `--bucket` names the
cause and `--kind` scopes it to one route. `--bucket absent` stays scoped to the path route by
default, because that 26-claim set is the control three releases of measurements are stated
against. `findings_unattributed` is reported rather than absorbed into a total: a tolerance
cannot be chosen for a route whose failures cannot be named, and this instrument once
classified 162 of 289 findings and counted the rest.

The floors in the composition rule are derived by `--probe`, which measures how often each
candidate grounds a path harvested from a *different* session's digest — a claim that session
demonstrably was not shown. A floor chosen against the corpus it judges measures nothing, and
the written corpus was produced under the gate being tuned.

Trades are reported as **true claims recovered per false one**, which is what makes them
comparable: `ADJACENCY_WINDOW` shipped at 5.0 and the blanket composition rule was rejected at
1.3. `--probe-spans` exists to record a rejection at 1.2 — the tolerance is not in the gate,
and the measurement that kept it out is re-runnable.

#### Tracking it over time: the run record and `qc-report`

**`qc-report` judges model-written blocks only** (`render_mode` `llm` and
`verbatim-fallback-llm`; a record from before 0.18.0 counts as `llm`). A headless block's
quotation is not graded (QC strips the verbatim region before reading claims, and the
id-conflation rewrite cannot edit it), and its rollup is grounded by construction, so pooling
it would move the pass rate by the headless share rather than by quality. Every mode is still
reported apart, under `render_modes` in `--json` and as `[render_mode=…]` lines, and
`--by render_mode` groups by it.

Every session a `--live` sweep finishes appends one JSON line to the run record
(`[qc] run_record`, default `~/.local/share/scribe/runs.jsonl`, mode `0600`). The line has the
QC verdict, coverage, and findings counted by check, by claim kind and by `qc-survey` bucket.
It also records up to 20 ungrounded claims, redacted, and the attribution that makes a trend
explainable: `scribe_version`, `prompt_sha256` and `model_resolved`. A dry run never writes
it. A failed write is counted (`run_record_errors`) and never fails the sweep.

Since 0.15.0 the line also has `post_render_cause`, which says why the write-time redaction
guard fired. It is a label only, never the value: `""` (it did not fire), `extraction-miss`
(the value is in the event log: extraction missed it, and on the LLM path the model
was shown it), `model-output` (it is not),
`undetermined` (no event log to check), or `inconclusive` (every match was too short or generic
to tell). The digest is redacted in every case. `qc-report` breaks post-render redactions down
by cause. Records from before 0.15.0 count as `unrecorded`. The line is flagged with `!!`
unless every fire is `model-output`, the one cause that rules a leak out.

Since 0.16.0 it also has `contamination_signal`: the contamination guard's signal
(`residue_token`, `placeholder_token`, `template_signature`, `verbatim_overlap`, `empty`) when
the session was suppressed (or, since 0.17.0, degraded), `""` otherwise. `qc-report` breaks suppressions down by signal, and
records from before 0.16.0 count as `unrecorded`. The guard does not treat the `#N (id M)`
ticket notation as residue: an `N`/`M` written after `#` or lowercase `id`, or inside inline
code, is excused, and so is a bare count letter later on a line that already wrote `#N`, `id M`
or an inline-code `n/N` (a word-labelled `#N` such as `PR #N` counts only with `(id` after it).
An `N/M` pair, `XX` and date templates are never excused that way.

Since 0.17.0 the line also says what the guard matched: `contamination_rule` (`count_letter`,
`ratio` or `date` for residue) and `contamination_excerpt`, the model's line around the hit,
whitespace-collapsed, at most 80 characters, cut on word boundaries, and **redacted** (the whole
digest is scrubbed before the cut) before it is stored. The excerpt goes to two places: the run
record, and the `--json` report of `scribe run` (one entry per session). It goes nowhere else.
The `memsearch.summarize_rejected` span gets `rule` and `token` (at most 16 characters, long
digit runs masked), never the excerpt.

When the last attempt is rejected only for `residue_token`, scribe writes the digest without the
offending list items instead of suppressing the session. Each field that lost items gets a
non-bullet `_Withheld: N items dropped by the contamination guard (residue_token)._` line, which
QC does not grade, and the record carries `withheld_items` and `withheld_fields` with
`contamination_signal` still set. It suppresses as before when residue is in `Asked`; when the
untrimmed digest copies the session (three copied items in a row, or at least three that make up
half or more of the residue-free lines); when more than half the list items (or all of them)
would go; or when the reduced digest fails any detector on a re-check. A copied item is one that
appears in the session text once case, `*`, backticks, spacing (tabs and line breaks included),
leading `1.`/`2)` numbering and trailing punctuation are ignored. Lines under 20 characters are
not checked, a copy reworded beyond that (for example into the past tense) is not caught, and a
copy that is under half of a long digest with no three items in a row is still trimmed.
`qc-report` prints a `degraded` line. Records from before 0.17.0 count as 0, since no earlier
version could degrade.

`prompt_sha256` hashes the system prompt, the user-prompt framing, the retry reminder and the
cap *rules* (floors, headroom, clamp), so changing a cap counts as a new prompt.
`model_resolved` is whatever the provider's response said, or `null`. Some providers, Mistral
included, echo the requested alias, so it will not reveal a silent upstream re-point. The
practical signal for that is `absent` findings per session moving while `scribe_version` and
`prompt_sha256` stay put.

```
python -m scribe qc-report                          # last 7 days of live records
python -m scribe qc-report --days 28 --compare      # ... against the 28 days before
python -m scribe qc-report --by version --by model  # broken down; --by is repeatable
python -m scribe qc-report --backfill               # grade the corpus on disk into the record
python -m scribe qc-report --source backfill --days 1 --json   # read that baseline back
```

It reports two statistics, and **they are different numbers**:

- **pass rate**: per session, every check including the coverage floor. This is what the
  sweep's `QC n/m passed` line prints.
- **groundedness failure rate**: per block, groundedness only. This is what `qc-survey` calls
  `failure_rate`.

Findings are broken out by kind and bucket and never only pooled. Most findings today are gate
artefacts (the `suffix` path bucket, ticket `id-conflation`), so a pooled count moves whenever
the gate is tuned. `absent` is the hallucination signal. Placeholders are counted but excluded
from every quality rate: a placeholder is a lost summary, not a poor one.

`--backfill` grades each block on disk against its own event log, using the same
`check_digest` call a live sweep makes, and appends it as `source: backfill`. Attribution the
digest does not carry is `null`. It is idempotent, keyed on the block's anchor, and skips
blocks a live sweep has already recorded. The report reads `live` records unless given
`--source backfill` or `--source all`. Records are windowed on when they were written, so read
a backfill with a window covering the day it ran.

Thresholds are unset by default, which makes the report informational only. Set them under
`[qc]` or with the matching flags (`--min-pass-rate`, `--min-mean-coverage`,
`--max-absent-per-session`, and relative to `--compare`: `--max-pass-rate-drop`,
`--max-mean-coverage-drop`, `--max-absent-per-session-rise`). Rates are fractions, so a drop
of `0.10` is ten points. The exit code is the contract a scheduler alerts on:

| code | meaning |
|---:|---|
| `0` | no threshold breached, or none set |
| `1` | a regression threshold was breached |
| `2` | config or usage error |
| `3` | **insufficient data**: fewer than `--min-sessions` (default 20) graded sessions, so no verdict. Not a pass. Also returned when a relative threshold is set and the previous window is too thin to check it |
| `4` | **tool failure**: the record is unreadable or more than 1% of its lines are corrupt. Says nothing about quality |

No success path returns `1`. A missing record file is `3`: a fresh install has no data yet,
which is not the same as a broken tool.

#### Correcting digests already written: `scribe correct`

Since 0.13.0 the sweep rewrites an id-conflated `#N` to `id N` before the block is written.
Since 0.15.0 it also repairs a swapped pair: `#608 (id 525)`, where the log holds 608 as an id
and `#525` as written, becomes `#525 (id 608)` rather than `id 608 (id 525)`. Each half is
checked against the log, but not the pairing: if the log ties 608 to a different ticket, the
repaired pair is still wrong.
Blocks written before that still carry the wrong ref. `scribe correct` applies the same
rewrite to them: it re-grades every complete, final block against its own event log with the
current gate, and makes exactly the edit the live path would.

```
python -m scribe correct --config scribe.toml                  # dry run: counts and a sample
python -m scribe correct --config scribe.toml --json           # ... every edit
python -m scribe correct --config scribe.toml --apply --lock ~/.local/state/scribe/scribe.lock
```

- **Dry run by default.** It writes nothing: no digest, manifest line, ledger record or backup.
- **`--apply` must name the sweep's lock file.** scribe has no lock of its own; the cron's
  `flock -n` is the only mutual exclusion, and an unlocked `correct` racing a sweep could drop
  a block the sweep had just appended. `--lock PATH` takes the same `flock(2)` lock the cron's
  `flock(1)` does and exits `75` if it is held. Use **the same path as the cron line**.
  `--apply` without `--lock` is refused unless you pass `--no-lock`, for a corpus no sweep
  writes to.
- **Backup first.** Each file is copied to `<backup_dir>/correct-<UTC>/<agent>/<date>.md`
  (`[index] backup_dir`, default `<output_dir>/../backups`; files `0600`, directories `0700`)
  before it is replaced atomically. A file whose backup fails is not touched.
- **The manifest stays clean.** Every changed block gets an `index.jsonl` line, through the
  same post-write sequence the sweep runs, so `scribe index --check` passes afterwards.
- **Idempotent.** `id 1258` is not a ticket claim, so a second `--apply` finds nothing.
- Skipped and counted, never guessed: provisional blocks, torn blocks, blocks whose event
  log is missing or unloadable, and whole files that are not valid UTF-8. Rewriting one of
  those would replace every bad byte with U+FFFD, an edit the ledger could not describe.
- Files are read and written as exact bytes, so a `\r` in a digest survives the correction.

| code | meaning |
|---:|---|
| `0` | nothing to correct, or `--apply` corrected everything it found |
| `1` | corrections are pending: a dry run found some, or `--apply` left a file alone because it changed on disk after the scan (as `recover`'s dry run, so a monitor can alert on it) |
| `2` | usage or config error, including `--apply` with neither `--lock` nor `--no-lock` |
| `4` | **the tool failed**, or a backup or replace could not be written; the report still prints what was corrected and where the backup is |
| `75` | the lock is held: a sweep is running and nothing was written |

**After an apply, `qc-survey` reports fewer id conflations.** It grades what is on disk. That is
this command, not the prompt improving: the run record is not rewritten, and it keeps measuring
the model's original output, which is what `qc-report --by prompt` compares.

#### The corrections ledger

Every block scribe edits after the model wrote it gets one line in `corrections.jsonl`
(`[index] corrections_path`, default `<output_dir>/../corrections.jsonl`, mode `0600`; `""`
turns it off). The sweep writes `source: live` lines and `scribe correct` writes `source:
correct` lines:

```json
{"record_version": 1, "ts": "2026-10-21T20:23:47Z", "scribe_version": "0.14.0",
 "reason": "id-conflation", "source": "correct", "digest": "research/2026-10-19.md",
 "session_id": "…", "turn_uuid": "…", "sha256_before": "…", "sha256_after": "…",
 "edits": [{"line": 12, "before": "#1258", "after": "id 1258"}]}
```

- `line` is 1-based within the block; the anchor is line 1.
- `before`/`after` are the ref tokens only, never the line around them, so the ledger is not a
  second copy of digest prose.
- `sha256_after` equals the block's `index.jsonl` hash. `sha256_before` is the block's hash
  before the edit, which lets a restore from backup be checked block by block. It is `null` on
  `live`, because the unrewritten block never reached disk.
- `reason` has one value today, `id-conflation`.

The record is kept out of the digest on purpose. The anchor is a parsed format that the
SessionStart preview and indexers read, and agents read the body. Look a block up by
`(digest, turn_uuid)`, which every anchor carries. A failed ledger write is counted
(`correction_errors`), printed in the sweep summary, and never fails the sweep.

`corrections_path`, `backup_dir` and `manifest_path` are all refused at config load if they
resolve inside `output_dir` or `eventlog_dir`. A file under the digest root is one indexer
glob away from being indexed as a digest; a backup there would duplicate every corrected one.

## Dependencies

`uv.lock` is committed, and CI gates on it three ways: `uv lock --check` for currency, then
`pip-audit --strict --locked` separately against the runtime and dev sets. The split is
deliberate — a runtime advisory affects the service running on forge, a dev-tooling advisory
affects only this repository's CI, and one combined red cannot tell you which you have.

### The lock governs what forge runs

Until December 2026 forge deployed scribe with a wheel build and a pip install that
re-resolved from the bounded ranges in `pyproject.toml`, so a green audit in CI described a
resolution forge might never have installed. Since then `forge-deploy scribe` builds each
release with `uv sync --frozen --no-dev --no-editable --extra telemetry` from the commit's
`uv.lock`, so the deployed set is the locked runtime set. The lock does not pin the build
backend that builds scribe's own wheel (`build-system.requires`, resolved at build time) or
the `uv` version.

`deps-drift` still checks that rather than assuming it:

```bash
python -m scribe deps-drift --venv /opt/venvs/scribe/current  # the live release
python -m scribe deps-drift --venv /path/to/venv              # somewhere else
python -m scribe deps-drift --json                            # for a script
```

Its default `--venv` is still `/opt/venvs/scribe`, which on forge is now the pre-release flat
venv, so pass `current` explicitly. It reports three kinds of divergence (a version mismatch,
locked-but-not-deployed, and deployed-but-not-locked) and **always exits 0 when the comparison
ran**. Exit `2` means it could not look, which is deliberately not the same as looking and
finding nothing.

## Status

**In production on forge, and the only summarizer running there.** The `memsearch-summarize`
retirement (vikunja#863) completed 2026-09-17. There is no longer a shadow path, an incumbent,
or a cutover pending. The running version is whatever `CHANGELOG.md` last released.

### Example deployment

This is the shape forge runs, with the paths made generic. None of it is required: scribe
reads one config file and writes under three directories, and how it is scheduled is the
operator's business.

| | |
|---|---|
| Install | a venv built from `uv.lock` (non-editable, with the `telemetry` extra) per release, e.g. `/opt/venvs/scribe/releases/<sha>`, with a `current` symlink to the live one. forge builds it with `forge-deploy scribe` and cron runs `current/bin/python` |
| Batch run | cron hourly, e.g. `40 * * * *`, wrapped in `flock -n`. scribe has no internal process lock, so two overlapping runs would both work the same queue |
| Session feed | a `SessionStart` hook script (e.g. `/usr/local/sbin/scribe-session-start.sh`, root-owned so an agent cannot edit what injects into its own context), registered in `~/.claude/settings.json`. See [Feeding the SessionStart injection](#feeding-the-sessionstart-injection) |
| Config | e.g. `~/.config/scribe/config.toml`, passed explicitly with `--config`. Start from `scribe.example.toml` |
| Digests | `~/.local/share/scribe/digests/<agent>/<date>.md` (the default `output_dir`) |
| Event logs | `~/.local/share/scribe/eventlogs/<session-id>.json` (the default `eventlog_dir`) |
| State | `~/.local/state/scribe/scribe.sqlite3` |
| Manifest, run record, corrections ledger | `~/.local/share/scribe/{index,runs,corrections}.jsonl`, siblings of the digest root |
| Backups | `~/.local/share/scribe/backups/correct-<UTC>/`, written by `scribe correct --apply` |
| Watchdog | `python -m scribe recover` (a dry run unless `--apply`) daily, alerting on its exit code: non-zero means digests were lost or left provisional. The codes are a contract, documented in `recover_cli.py` |

The event-log directory is a **sibling** of the digest directory, never a child. Digests are
indexed by a `<output_dir>/**/*.md` glob, and nesting the logs underneath would quietly pull
every event log's JSON into that collection. Event logs are kept indefinitely by default; see
`AGENTS.md` for why, and for what any future retention setting must do.

See `CHANGELOG.md`.

## Telemetry

Off by default. Spans are emitted only when **both** of these are true:

```sh
pip install 'scribe[telemetry]'          # 1. the extra is installed
export OTEL_EXPORTER_OTLP_ENDPOINT=...   # 2. the endpoint is set (e.g. http://127.0.0.1:4317)
```

**Neither alone does anything**, and that is the part worth stating plainly, because forge has
shipped the half-configured version of it twice: vikunja#336 (endpoint set, extra never
installed — telemetry dead for two months, one warning line at startup) and vikunja#579
(extras not part of venv-deploy, so a redeploy silently dropped them again). Setting the env
var is the visible step; installing the extra is the one that matters.

scribe makes the half-configured case noisy rather than silent: with the endpoint set and the
packages missing, `scribe run` prints a warning to stderr naming the install command. It is a
warning and not a fatal error on purpose — this is a batch job over a corpus, and dying over
an observability extra would trade a complete run for a complete outage.

Three spans are emitted under the **incumbent's** names. That began as a compatibility
measure so existing SigNoz dashboards would keep working across the cutover; the cutover
is done, so it is now simply a retained legacy name. The dashboards still key on it, which
is why renaming it is a migration rather than a rename:

| span | when |
|---|---|
| `memsearch.summarize` | each summarization call; carries `scribe.qc.ok`, `scribe.qc.coverage`, `scribe.qc.findings` and `scribe.qc.findings.absent` |
| `memsearch.summarize_rejected` | each contamination rejection (`signal`, `attempt`, `fallback`) |
| `memsearch.summarize_extract` | each transcript extraction |

The exporter is OTLP over **gRPC**, which is why the endpoint is the collector's 4317 and
carries no `/v1/traces` path suffix.

## License

MIT
