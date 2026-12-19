# codex-switch

[中文文档](README.md) | [Changelog](CHANGELOG.EN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-macOS-lightgrey.svg)]()
[![Shell](https://img.shields.io/badge/shell-bash-4EAA25.svg)]()
[![Codex](https://img.shields.io/badge/tested-Codex%200.153.4-blue.svg)]()


One-click provider switching for Codex (the CLI bundled with the ChatGPT desktop app) on macOS: switch instantly between **OpenAI official** (ChatGPT subscription), **DeepSeek**, and **Kimi Code** — with **seamless cross-provider conversation resume**.

Built for a real workflow: when your GPT quota runs out or expires, fall back to a third-party model; when quota resets, switch back — **old conversations continue in both directions**, no new windows, no re-explaining context.

> All findings verified by hands-on testing on Codex 0.153.4 + CC Switch 3.20.1 (Sep 2026), not speculation.

## Features

- One-click switch: quit Codex app → write config → sync session visibility flags → relaunch
- **Automated cross-provider resume** (the core value — two empirically discovered pitfalls, both handled):
  1. **Model-name rewriting**: on resume, codex's pre-sampling compaction pins the model name recorded in the session metadata, ignoring your current config. Cross-provider resumes get rejected with `invalid_request_error`. On every switch, the script batch-rewrites `"model":"..."` in all historical rollout files to the target provider's model name.
  2. **Third-party residue cleanup** (only when switching to OpenAI): history items produced by a third-party direct `/responses` endpoint trip four official-API validations — a reasoning `content` array (`array_above_max_length`), a locally Fernet-encrypted `encrypted_content` (`invalid_encrypted_content`), a third-party `rs_` reasoning id (`Item with id 'rs_...' not found`, since the official store=false has no record), and `tool_`-prefixed tool-call ids (`invalid_id_prefix`; the official API requires `fc`). When switching to openai, the script recursively strips reasoning content/encrypted_content/id and rewrites tool-call id prefixes to `fc` (including items nested in `compacted` payloads); OpenAI receives summaries only and resume works.
  3. **GUI projection-cache invalidation**: the Codex GUI reads conversations from a projection in `thread_history_1.sqlite` that indexes rollout files by byte offset. In-place rewrites invalidate those offsets, leaving the GUI stuck showing stale content. After any rewrite/cleanup, the script deletes the affected threads' projection rows; the app rebuilds them from the jsonl on next launch.
  4. **Forked-session `history_base` remapping**: a forked session file embeds `history_base.end_byte_offset` in its header, pointing at a byte position in the source rollout file. After an in-place rewrite changes the source's length, the offset falls past the end and the app fails with `invalid paginated history lineage: cutoff byte offset is past the source rollout` — the conversation won't open, and cache invalidation can't help because the offset lives in the jsonl, not the database. `remap-history-base.py` relocates the same line via `end_ordinal_exclusive` in the source file and updates the cutoff to its current byte offset; it supports multi-level fork chains, is idempotent, runs automatically on every switch, and can also run standalone (`python3 remap-history-base.py ~/.codex`) to repair existing breakage. Since 2026-10-21 it also handles `.jsonl.zst` sources: app 0.163.x validates offsets against the **compressed byte size**, so any source compressed by the maintenance task inevitably fails validation (symptom: the session reconnects repeatedly and the tab reports it can't open the file) — the script decompresses `.zst` sources back to `.jsonl` before computing offsets (original kept as `.zst.bak-lineage`), and self-heals on the next run if the app re-compresses them.
  5. **Current Responses resume and compaction compatibility** (v1.6.3): current Codex always uses `store=false` and replays full history; upstream removed `disable_response_storage`. The third-party templates drop this obsolete key, while the openai / kimi templates enable experimental `async_compaction`. Verified on Codex 0.178.0-alpha.5 by resuming a fork that references previously compacted history twice; the second run used `--strict-config`. This targets `Rustponses cannot replay`; histories exceeding the target model's hard context limit still require trimming or compaction. Upstream references: [PR #3212](https://github.com/openai/codex/pull/3212), [issue #46470](https://github.com/openai/codex/issues/46470).
- **Incremental + streaming rewrites** (2026-09-18): each rewrite pass keeps its own processed-timestamp and only scans files modified since the last run (archived sessions are processed once and skipped forever); all I/O is line-by-line streaming, never loading a whole file into memory. Switch time no longer grows with session history (tested against a 14 GB / 448-file library with a 464 MB single file). The first switch after upgrading performs one final full scan to establish the baseline.
- **Default-model presets** (2026-09-18): no need to re-pick a model in the UI after switching — openai→`gpt-6.3-astra` (the official bundled-catalog default since CLI 0.177.3, adopted in v1.6.2; legacy pinned names like `gpt-5.6-terra` are rewritten automatically), kimi→`k3.1-pro` at high effort (since v1.7.0; `k3` / `k3-256k` were retired by Kimi on 2026-12-18 and legacy names in history are rewritten to `k3.1-pro` automatically — K3.1 Pro is thinking-only, with official tiers low/high/max and Codex's xhigh mapped to max), deepseek→`deepseek-flash` (the current official name since v1.7.0; the legacy `deepseek-v4-flash` name is still routed for compatibility). Besides the new-session default in config, the script also flips the pinned `model` / `reasoning_effort` of every thread in the `threads` table — otherwise reopening an old conversation still runs on the old model and fails (adjust `DEF_MODEL` in the script and the `model` field in each config template as needed).
- **Smart trimming of giant sessions** (2026-10-21, `trim-rollout-output.py`): long-running sessions fail to resume with `Your input exceeds the context window of this model` because the app replays the full history to the model. The bulk is not conversation text but accumulated tool output — image-generation base64, MCP tool output, command output, pasted base64 images, and the `guardian_history` audit copy inside compacted window records (measured: in one 2.7MB window record the replayed replacement_history was only 66KB while guardian_history held 2.2MB). The tool trims only old tool outputs and pasted bulk; user/assistant message text is never touched, so the model still remembers what was done and concluded. Base64 images are swapped for a 1x1 placeholder PNG (keeps structure valid), oversized text keeps a 500-char head plus a placeholder note, and text in the last 2MB "recent working zone" is left untouched (compacted window records excepted; since v1.5.2, base64 images inside the zone are swapped too — images are pure bulk, their context lives in the text). The original is backed up as `.bak-trim-<timestamp>` and affected threads' projection caches are invalidated. Trimming shifts byte offsets, so **always run `remap-history-base.py` afterwards**. Measured: a 20.8MB session trimmed to 7.6MB, replay payload down from ~2.7MB to ~181KB. Usage: `python3 trim-rollout-output.py <rollout.jsonl> [--keep-recent-mb 2] [--max-field-chars 4000] [--force]`. **7-day safety window** (v1.6.1): the creation date is parsed from the `rollout-YYYY-MM-DD` filename and sessions younger than 7 days are refused by default (recent histories are still active and costly to mis-trim); pass `--force` to override. **Exception**: young sessions whose replay payload (latest compacted window + tail) is estimated to exceed the 1M-token context window are auto-approved as rescue trims — they cannot run at all without trimming
- First-touch backups before any rewrite/cleanup (`.bak-model` / `.bak-reasoning` / `.bak-switch`)
- If CC Switch is installed, its "in use" flag is synced automatically (panel display only)

## Why not just CC Switch

Clicking "Enable" in CC Switch **only flips a flag in its own database — it does not write Codex's actual config**. Verified on v3.19.2 (issue #6236) and v3.20.1 (both takeover and normal modes): the log says "taken over" while `~/.codex/config.toml`'s mtime never changes. CC Switch is fine as a config vault and usage panel; real switching requires this script.

## Installation

```bash
git clone https://github.com/aipmer/codex-switch.git
cd codex-switch
chmod +x codex-switch.sh *.command codeproxy-kimi.sh
```

1. Edit `config-deepseek.toml`, replace `YOUR_DEEPSEEK_API_KEY` with your key
2. For Kimi, set up the local proxy first (next section)
3. Run `./codex-switch.sh openai|deepseek|kimi`, or double-click a `.command`

## Kimi local proxy (codeproxy)

Recent Codex versions only speak the Responses API and forcibly attach a `tool_search` tool, which Kimi's `/responses` endpoint rejects: `invalid_request_error: tool type "tool_search" is not supported`. The official workaround is a local proxy (<https://www.kimi.com/zh-hans/resources/codex-api>):

1. Install codeproxy per the Kimi Code docs: <https://www.kimi.com/code/docs/>
2. Edit `codeproxy-kimi.sh`, replace `YOUR_KIMI_API_KEY`, copy it to `~/.codex/` (launchd may not have access to Documents etc.)
3. Edit `com.codexswitch.codeproxy-kimi.plist`, replace both `REPLACE_WITH_HOME` with your absolute home path, copy to `~/Library/LaunchAgents/`
4. Load: `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.codexswitch.codeproxy-kimi.plist`
5. Codex Desktop's built-in MCP tool schemas are rejected by Kimi's validator (`moonshot flavored json schema` error), so a schema shim is also required: copy `schema-shim-kimi.py` to `~/.codex/`, edit the two `REPLACE_WITH_*` placeholders in `com.codexswitch.schema-shim-kimi.plist`, install it under LaunchAgents and bootstrap. The chain is Codex → shim(8788) → codeproxy(8787) → Kimi; `config-kimi.toml`'s `base_url` points at 8788. Since v1.6.1 the shim also drops fully empty reasoning / empty assistant items from the input (they would otherwise be converted by codeproxy into a bare assistant message with `content=null`, which Kimi rejects: `the message at position N with role 'assistant' must not be empty`, also breaking auto-compaction); the switch script's kimi branch syncs the new shim and restarts the service automatically

After that, `codex-switch.sh kimi` ensures the proxy is running automatically.

## Browser control in third-party mode (optional)

Codex's embedded browser / Computer Use is an OpenAI cloud service and always fails with `Codex auth token is unavailable` in third-party mode. If you have [Kimi WebBridge](https://www.kimi.com/features/webbridge) installed (Kimi's official browser extension; local daemon at 127.0.0.1:10086), this repo ships two bridges that let Codex drive your real browser — with your login sessions — in third-party mode:

1. **Codex Skill (recommended)**: copy `skills/webbridge-browser/SKILL.md` to `~/.codex/skills/webbridge-browser/`. Codex learns to call WebBridge via `exec_command` curl (navigate / snapshot / click / fill / evaluate). Note: `codex exec` sandboxes networking by default — use `-s danger-full-access`, or full-access GUI profiles.
2. **MCP bridge (fallback)**: append to `config-kimi.toml` / `config-deepseek.toml` (adjust the path):
   ```toml
   [mcp_servers.webbridge]
   command = "/usr/bin/python3"
   args = ["/path/to/webbridge-mcp.py"]
   startup_timeout_sec = 20
   tool_timeout_sec = 180
   ```
   Note: in Codex 0.153.4, `tool_search_always_defer_mcp_tools` is marked removed and hardcoded to true, so MCP tools are hidden behind tool_search and invisible to the model in exec mode — the GUI can still surface them via tool_suggest, but the skill remains the primary path.

## Split model catalogs (optional but recommended)

If both third-party configs share one model catalog (`model_catalog_json`), Codex's model picker lists everyone's models — picking a Kimi model in DeepSeek mode gets rejected by the API. Split the catalog per provider so DeepSeek mode shows only `deepseek-flash / deepseek-v4-pro` and Kimi mode shows only Kimi models.

Generate a catalog from `codex debug models` output, split it per provider, and point `model_catalog_json` in `config-deepseek.toml` / `config-kimi.toml` at the respective files.

## Caveats

- **Switching overwrites `~/.codex/config.toml` entirely**: merge your trusted projects, plugins, notify hooks etc. into the three templates in this repo, or they will be lost on switch
- Rewriting applies at switch time; sessions created afterwards already carry the current model name
- Switching back and forth rewrites model names both ways (e.g. gpt-5.6-luna → deepseek-flash → gpt-5.6-sol) — attribution precision degrades but functionality is unaffected; originals live in `.bak-model`
- Stripped reasoning text is unrecoverable (originals in `.bak-reasoning`); when switching back to third-party, those reasoning items carry empty summaries — DeepSeek/Kimi tolerate this in testing
- Archived sessions need `codex unarchive <session-id>` before resuming

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Failed to restore conversation: `cutoff byte offset is past the source rollout`; or the session reconnects repeatedly and reports it can't open the file | A forked session's embedded `history_base` byte offset is out of bounds: history rewriting changed the source file's length, or app 0.163.x compressed the source to `.jsonl.zst` and now validates against the compressed size. Run `python3 remap-history-base.py ~/.codex` (auto-decompresses sources and remaps) and restart the app; newer scripts handle this automatically after every switch |
| Resume fails with `Your input exceeds the context window of this model` | Full-history replay exceeds the model window. Run `python3 trim-rollout-output.py <that session's rollout.jsonl>` to trim old tool outputs (conversation text untouched, automatic backup), then `python3 remap-history-base.py ~/.codex` to repair fork offsets, and restart the app |
| After a model switch, context shows 100% used, or resume fails with `Persisted response contains ... Rustponses cannot replay` | Since v1.6.3, the openai / kimi templates enable `async_compaction` and drop the obsolete `disable_response_storage`. Update, re-run the switch script for the target mode, then resume the original conversation. Verified on Codex 0.178.0-alpha.5 with a fork referencing previously compacted history. If the history still exceeds the target model's hard context limit, trim or compact it as above |
| kimi mode: Connection refused | `launchctl print gui/$(id -u)/com.codexswitch.codeproxy-kimi`; `tail ~/.codex/codeproxy-kimi.log`; restart with `launchctl kickstart -k gui/$(id -u)/com.codexswitch.codeproxy-kimi` |
| kimi mode: 401 | Key expired — regenerate in the Kimi Code console, update `--apikey` in `~/.codex/codeproxy-kimi.sh`, kickstart |
| kimi mode: `not a valid moonshot flavored json schema` | Config bypassed the shim (8788) and hit codeproxy (8787) directly — check `base_url` |
| kimi mode: `the message at position N with role 'assistant' must not be empty` (often with "compaction interrupted") | History contains fully empty reasoning/assistant items that codeproxy converts into a bare assistant message Kimi rejects. Since v1.6.1 the shim cleans these automatically; if you still see this, the shim is outdated — re-run the switch script to sync it (no need to touch session files) |
| kimi mode: tool_search not supported | Config bypasses the proxy — check `base_url = "http://127.0.0.1:8787/v1"` in `~/.codex/config.toml` |
| Third-party mode browser control fails with `Codex auth token is unavailable` | Embedded browser / Computer Use is an OpenAI cloud service — never available in third-party mode. Use the WebBridge bridge in "Browser control in third-party mode" |
| History sessions invisible after switch | Provider flags out of sync — just re-run the switch script |
| Conversation shows stale content after switch (latest messages missing) | The GUI's projection cache (`thread_history_1.sqlite`) indexes rollout files by byte offset; in-place rewrites invalidate it — the script now auto-invalidates projections for rewritten threads; with older versions, delete that thread's projection rows (or clear the tables) and restart the app — it rebuilds from the jsonl, which is never touched destructively |
| Official mode resume fails with `array_above_max_length` / `invalid_encrypted_content` / `invalid_id_prefix` / `Item with id 'rs_...' not found` | Third-party history residue (reasoning content/encrypted_content/rs_ id, `tool_`-prefixed tool-call ids) — auto-cleaned on switch to openai; if it persists, the session was created after the switch, re-run the script |
| Third-party resume of official session fails with `passed gpt-5.x` | Session model names not rewritten — re-run the switch script |
| Picker shows another provider's models | Catalogs not split — see "Split model catalogs" |
| Verify proxy health | `curl -s http://127.0.0.1:8787/v1/responses -H "Content-Type: application/json" -d '{"model":"kimi-for-coding","input":"hi","stream":false}'` |

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `CODEX_HOME` | `~/.codex` | Codex config directory |
| `CODEX_SWITCH_APP` | `ChatGPT` | Desktop app name |
| `CODEX_SWITCH_CLI` | `/Applications/ChatGPT.app/Contents/Resources/codex` | CLI path (version display) |
| `CODEX_SWITCH_LAUNCHD_LABEL` | `com.codexswitch.codeproxy-kimi` | launchd label for the Kimi proxy |

## Files

- `codex-switch.sh` — main switch script
- `remap-history-base.py` — forked-session history_base offset remapping (auto-called on switch, runnable standalone)
- `trim-rollout-output.py` — smart trimming of giant sessions: cuts old tool output / pasted images, keeps conversation text (use together with remap)
- `config-openai.toml` / `config-deepseek.toml` / `config-kimi.toml` — config templates
- `切换到*.command` — double-click launchers
- `codeproxy-kimi.sh` + `com.codexswitch.codeproxy-kimi.plist` — Kimi local proxy templates
- `schema-shim-kimi.py` + `com.codexswitch.schema-shim-kimi.plist` — Kimi schema shim templates (fixes $ref sibling fields; since v1.6.1 also drops empty reasoning / empty assistant items that would otherwise become bare assistant messages)
- `webbridge-mcp.py` + `skills/webbridge-browser/SKILL.md` — browser-control bridge for third-party mode (requires Kimi WebBridge)

## License

MIT
