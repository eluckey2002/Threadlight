# Threadlight log sources

Context pointer: [Threadlight issue #2](https://github.com/eluckey2002/Threadlight/issues/2)

Research date: 2026-07-31

## Finding

Threadlight can support a useful first source boundary without inventing a provider-neutral
session format:

1. **Claude Code local transcripts**: `~/.claude/projects/<project>/<session>.jsonl`.
2. **Codex persisted rollouts**: `$CODEX_HOME/sessions/YYYY/MM/DD/rollout-*.jsonl`, plus
   `$CODEX_HOME/archived_sessions/` for archived rollouts. The observed default in this
   environment is `$HOME/.codex`.
3. **Live viewing**: follow readable local files as they are written. Codex also exposes a
   first-party app-server notification surface, but that is a separate integration path and
   should not be assumed to provide attachment to an arbitrary existing TUI/Desktop process.

The durable rule is **one source file is one Threadlight Session**. Preserve native rows and
metadata in order; derive Moments, Phases, summaries, and annotations separately. Do not merge
parent and child-agent logs into one transcript.

## What is actually available locally

This was a read-only inventory; counts are a 2026-07-31 snapshot, not product guarantees.

| Source | Local evidence |
| --- | --- |
| Claude Code | `~/.claude/projects/` contains 3,881 `.jsonl` transcripts totaling about 1.1 GB. A sampled transcript from Claude Code 2.1.193 contains `user`, `assistant`, `system`, `attachment`, `file-history-snapshot`, `mode`, `queue-operation`, `ai-title`, and `last-prompt` records. Its message blocks include text, tool calls such as `Bash`, `Read`, `Edit`, `Skill`, and `Agent`, and tool results. |
| Codex | `~/.codex/sessions/` contains 182 live `.jsonl` rollouts totaling about 250 MB; `~/.codex/archived_sessions/` contains 9 totaling about 14 MB. Local Codex is `codex-cli 0.146.0`. |
| Threadlight cwd | Three Codex rollouts currently identify `/Users/eluckey/Developer/Prototypes/Wayfinder`; no Claude transcript row currently identifies that exact cwd. The closest Claude sample is a session for `/Users/eluckey/Developer/Prototypes` using the VS Code entrypoint. |
| Active-file test | The active Codex rollout `rollout-2026-07-31T13-16-59-019fb964-cde4-7f10-8d98-d31616de4eb1.jsonl` grew from 1,042,708 to 1,050,401 bytes during a two-second observation and was open by the `codex` process. The newest sampled Claude file did not change and had no open handle; that does not establish that Claude cannot be followed live. |

The local permissions are materially different: Claude's projects directory is owner-only and
the sampled transcript is owner-only; Codex's sessions directory and sampled rollout were
world-readable (`drwxr-xr-x` and `-rw-r--r--`). Threadlight must request/read only the user's
chosen local sources and must treat imported content as sensitive. Claude's own documentation
also says these transcripts are plaintext and that anything passing through a tool can land in
the transcript ([Claude application data](https://code.claude.com/docs/en/claude-directory#application-data)).

## Claude Code

### Canonical local source

Anthropic documents that Claude Code writes each message, tool use, and result to a plaintext
JSONL file under `~/.claude/projects/`, and that each conversation is a session tied to the
current directory ([How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works#work-with-sessions)).
The application-data table identifies `projects/<project>/<session>.jsonl` as the full
conversation transcript and separately identifies `subagents/` and `tool-results/` sidecars
([Claude application data](https://code.claude.com/docs/en/claude-directory#application-data)).

The local files support the following observed envelope, but Threadlight should not make every
field mandatory across Claude Code versions:

```text
{ type, sessionId, uuid?, parentUuid?, timestamp?, cwd?, gitBranch?, message?, ... }
```

In the sampled 2.1.193 transcript, `message.content` is an array containing ordinary text,
`tool_use` blocks with a tool name, and `tool_result` blocks. Other record types do not carry a
message. The filename is a UUID and the repeated `sessionId` field matched it in the sampled
primary transcript. Anthropic documents that `--resume` continues under the same session ID and
appends new messages, while a fork creates a new session ID ([session resume/fork behavior](https://code.claude.com/docs/en/how-claude-code-works#resume-or-fork-sessions)).

**Adapter rule:** use the transcript filename/session ID as the native session identity; retain
`uuid`/`parentUuid`, timestamps, cwd, branch, entrypoint, and Claude version as metadata. Keep
unknown record types and unknown message blocks as raw JSON instead of dropping them.

### Live behavior and boundaries

The first-party description is strong enough to support a local tailer: the transcript is
written “as you work,” and each message/tool/result is written to the JSONL file. It does not
document a public file-watcher protocol, flush cadence, or stable event schema. Therefore the
first implementation should tail only complete JSONL lines, tolerate a partial final line, and
label live state as best-effort rather than claiming an event-stream guarantee.

The local adapter should include the primary transcript and discover related `subagents/` logs
as separate source files or linked child Sessions. It should not treat these as additional rows
of the parent Session. Large `tool-results/`, file-history snapshots, `history.jsonl`, plans,
tasks, debug logs, and session-env data are sidecars or indexes; link/read them lazily as
Execution evidence rather than importing them as Sessions. The documented `sessions/` directory
is a small running-session/crash marker, not the transcript source
([Claude application data](https://code.claude.com/docs/en/claude-directory#application-data)).

Claude Code has local, cloud, and Remote Control execution environments. Remote Control follows
the local data flow because execution and files stay on the user's machine; cloud execution runs
in Anthropic-managed VMs ([execution environments](https://code.claude.com/docs/en/how-claude-code-works#execution-environments),
[Claude data access](https://code.claude.com/docs/en/data-usage#data-access)). Threadlight should
support a cloud/remote source only after an explicit export/API source is established. Do not
pretend that a Claude web/cloud/Slack/CI session is available under the local projects directory
without observing that file.

## Codex

### Canonical local source

The first-party Codex rollout lister documents this layout exactly:

```text
~/.codex/sessions/YYYY/MM/DD/rollout-YYYY-MM-DDThh-mm-ss-<uuid>.jsonl
```

([Codex rollout lister](https://github.com/openai/codex/blob/main/codex-rs/rollout/src/list.rs#L2972-L2978)).
The recorder describes these as canonical session rollouts written as JSONL and exposes the
rollout path, record, persist, flush, and load operations
([Codex rollout recorder](https://github.com/openai/codex/blob/main/codex-rs/rollout/src/recorder.rs#L2362-L2374),
[recorder lifecycle](https://github.com/openai/codex/blob/main/codex-rs/rollout/src/recorder.rs#L3841-L4064)).

Local rollouts have this observed envelope:

```text
{ timestamp, type, payload }
```

The sampled 0.146.0 files contain `session_meta`, `event_msg`, `response_item`, `turn_context`,
and `world_state` records. Payloads include messages, reasoning, user/agent messages, custom
tool calls and outputs, function calls and outputs, patch events, token counts, and task
start/complete events. These are observed/versioned shapes, not a promise that the set is
closed; preserve the raw `type` and `payload`.

The recorder's session metadata includes separate `session_id`, thread `id`, `forked_from_id`,
`parent_thread_id`, cwd, originator, CLI version, source, thread source, model provider, and
history/instruction metadata ([Codex session metadata construction](https://github.com/openai/codex/blob/main/codex-rs/rollout/src/recorder.rs#L3763-L3817)).
This distinction matters locally: a spawned Codex child rollout had its own filename/`id` but
the parent's `session_id`. Threadlight must use the rollout/thread ID (filename UUID and
`SessionMeta.id`) as the Session identity and retain `session_id` for lineage.

### Archives, variants, and ephemeral runs

Codex's first-party app-server documentation says that archiving moves the persisted JSONL
rollout into an archived sessions directory, and that unarchiving moves it back into the
sessions directory ([archive/unarchive](https://github.com/openai/codex/blob/main/codex-rs/app-server/README.md#example-archive-a-thread)).
Threadlight should scan both locations and represent archive state, without creating a second
Session for the same rollout.

The local inventory shows persisted rollouts from Codex TUI (`source: cli`), Codex Desktop/VS
Code (`source: vscode`), automation, and spawned/guardian threads. These are one rollout format
with source metadata, so source/originator/thread-source should be indexed rather than split into
unverified adapters.

The Codex CLI documents `codex exec --ephemeral` as the mode that runs without persisting session
rollout files ([Codex CLI README](https://github.com/openai/codex/blob/main/codex-rs/README.md#codex-exec-to-run-codex-programmaticallynon-interactively)).
An ephemeral run is therefore not an ingestible local Session after the fact unless another
explicit output/export is provided.

### Live behavior

Two supported approaches exist, with different boundaries:

1. **Filesystem follow:** the local rollout is an appendable JSONL source. The recorder owns a
   background writer task, queues canonical items, exposes `persist()`/`flush()`, and loads the
   file line by line. The local two-second size/open-handle observation above confirms this is
   live in the installed CLI. Threadlight should read from the last complete line, retain byte
   or line offsets, and re-scan a partial line after the file changes.
2. **Codex app-server events:** `thread/start` auto-subscribes to turn/item events; `turn/start`
   streams `turn/*` and `item/*` notifications; loaded-thread status is exposed separately
   ([app-server API overview](https://github.com/openai/codex/blob/main/codex-rs/app-server/README.md#api-overview),
   [live thread status](https://github.com/openai/codex/blob/main/codex-rs/app-server/README.md#track-thread-status-changes)).
   This is the preferred live path when Threadlight is the app-server client or owns the session
   connection. The same documentation says only one app-server process can hold a paginated
   thread open for writing, so Threadlight should not claim that it can attach read/write to any
   arbitrary existing Codex UI process ([ownership boundary](https://github.com/openai/codex/blob/main/codex-rs/app-server/README.md#resume-a-thread)).

## Minimum common representation

The common representation should be deliberately smaller than either native format:

| Field | Meaning |
| --- | --- |
| `source_kind` | `claude_code` or `codex_rollout` |
| `source_path` and `source_file_id` | Canonical local file and stable file/native identity; never silently merge files |
| `native_session_id` / `native_thread_id` | Claude session ID; Codex rollout/thread ID. Preserve Codex `session_id` separately as lineage |
| `started_at`, `last_record_at`, `cwd` | Source metadata when present |
| `source_variant` | Claude version/entrypoint/branch or Codex originator/source/thread source/CLI version/provider |
| `records[]` | Ordered `record_index`, byte/line offsets, source timestamp, native type, actor/payload kind, raw JSON, and parse status |
| `relations[]` | Parent/fork/child links from native metadata; never flatten child logs |
| `sidecars[]` | Lazy references to Claude tool-results, subagents, file history, or Codex indexes/archives |

Do not make `turn` the common primary unit: Claude's local transcript records and Codex's
`turn_context`/`turn` events are not established as equivalent. Moments and Phases should point
to ordered record ranges in the source Session, which preserves surrounding context without
rewriting the source log.

## First scope versus fog

### First scope

- Read-only local import of Claude Code primary JSONL transcripts.
- Read-only local import of Codex live and archived rollout JSONL files.
- Best-effort live file follow for readable active files, with offset-based incremental parsing.
- Codex app-server live events only as an explicit integration mode with a valid connection.
- One source file to one Session; raw records retained; unknown native records preserved.
- Native metadata indexed for search, including skill/plugin/tool names when present, while large
  tool payloads/results stay behind lazy Execution evidence.
- Parent/child and fork relationships retained without transcript merging.

### Fog / not supported yet

- Claude Code cloud/web/Slack/CI sessions without a documented local export or API source.
- Codex cloud sessions or any other provider/application log format not found in the local
  source trees or first-party sources above.
- Codex `--ephemeral` sessions after the process ends.
- Treating `history.jsonl`, SQLite state/index files, file snapshots, plans, tasks, or debug logs
  as Sessions.
- A public Claude live event API, or arbitrary read-only attachment to an existing Codex TUI or
  Desktop process; the sources reviewed establish local file writes and Codex app-server events,
  not those broader attachment guarantees.
- Whether Claude/Codex child-agent logs should be first-class Library results or initially be
  reachable only through a Session's Execution evidence panel.
