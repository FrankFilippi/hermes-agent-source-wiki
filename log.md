# Wiki Log

> Chronological record of all wiki operations. Append-only, never modify.
> Format: `## [YYYY-MM-DD] action | subject`
> Actions: ingest, update, query, lint, create, archive, delete
> When this file exceeds 500 entries, rotate: rename to log-YYYY.md and start fresh.

## [2026-06-02] sync | hermes-agent b9646276f → c47b9d126 (104 commits, Dashboard Channels + Admin Panel v2 + Gateway Stream-Event Protocol + runtime_cwd + Fuzzy Picker comprehensive hardening)
- Sync range: hermes-agent/main `b9646276f` (2026-06-01 09:57 -0700) → `c47b9d126` (2026-06-02 16:51 -0400), **104 commits**, ~28-hour window
- Verification baseline: `/tmp/hermes-agent` blobless clone + `git checkout origin/main -- .` full checkout @ `c47b9d126f2f820f41059813a2c5b16ea4742bf8`, every commit hash / file:line / path empirically verified via `grep -n` / `git show --stat` / `Read`
- Version: still v0.15.1 (`pyproject.toml:7 version = "0.15.1"` unchanged, **no new release tag**); continued maintenance + several relayed deferred PRs
- Commit-type distribution: 43 fix / 23 feat / 7 test / 6 refactor / 5 docs / 5 chore / 1 ci (+ ~14 Merge PR nodes, ~22% feat reflecting high throughput)
- New file: `changelog/2026-06-02-update.md` (864 lines, 29 sections)
- Updated files:
  - `README.md` — version badge `v0.15.1 (b9646276) → v0.15.1 (c47b9d12)`, Changelogs 34 → 35, statistics block tracking HEAD and last-updated date synced to 2026-06-02, new changelog list entry (17-cluster combined summary)
  - `index.md` — top tracking fields (HEAD `c47b9d126` / Total pages 34 → 35 changelogs / Last updated 2026-06-02), new 2026-06-02 entry in the changelog list
  - `log.md` — this entry
- Core conclusions (all verified against source, each `file:line` reference is the current source's actual line number @ `c47b9d126`, all 17 clusters listed):
  - **Dashboard Channels page** (#37211, `3c1d066a`): `web/src/pages/ChannelsPage.tsx +429` (`:34-49 STATE_BADGE` 5-state badge / `:51 export default function ChannelsPage()` / `:72 load()` / `:83 openConfig()` / `:126 handleToggle()` / `:146 handleTest()`) + `web/src/App.tsx:81,135,176` (import + route + Radio icon tab) + `web/src/lib/api.ts:476-490` (3 client methods) + `:871-913` (4 types: `MessagingPlatformEnvVar` / `MessagingPlatform` / `MessagingPlatformUpdate` / `MessagingPlatformTestResult`)
  - **Dashboard full admin panel v2** (#36736, `bd8e2ec1`): 10 files +2597 / -210; `hermes_cli/web_server.py +665` adding 6 endpoint categories — `:757 get_system_stats()` GET /api/system/stats / `:4578 class MCPEnabledToggle` / `:4583 set_mcp_server_enabled()` PUT /api/mcp/servers/{name}/enabled / `:4602 list_mcp_catalog()` GET /api/mcp/catalog / `:4903 set_webhook_enabled()` PUT /api/webhooks/{name}/enabled / `:5242 list_hooks()` GET /api/ops/hooks / `:5496 search_skills_hub(q, source, limit)` GET /api/skills/hub/search; 6 frontend pages extended `McpPage`/`SystemPage`/`SessionsPage`/`SkillsPage`/`WebhooksPage`/`CronPage`; `tests/hermes_cli/test_dashboard_admin_endpoints.py +191`
  - **Dashboard `nous-blue` theme + bulk sessions + schedule picker** (#37383, `6d14a24b`): 41 files +3299 / -213; LENS_5I overlay system ported to `DashboardTheme` + foreground inversion raised to `z-index:200` fixing long-standing hover/loading visual artifacts; the old `"lens-5i"` in `localStorage`/API is rewritten to `"nous-blue"` on first read as a seamless upgrade; new `--series-input-token` / `--series-output-token` CSS variables; consumed by the Analytics+Models charts; 14 i18n locales synced (fr/ga/hu/it/ja/ko/pt/ru/tr/uk/zh/zh-hant + types.ts); `web/src/lib/schedule.ts +382` new; `web/src/pages/SessionsPage.tsx +407` bulk; CronPage / AnalyticsPage / ModelsPage / SystemPage / themes/{context,presets,types} synced and reworked
  - **Dashboard auth refresh-token rotation** (#37247, `c10ccaaf`): 4 files +428 / -55; `plugins/dashboard_auth/nous/__init__.py:244-302 refresh_session(refresh_token)` POST grant_type=refresh_token to Portal /token + `:263-266` empty-RT fast-fail without going online + `:269-291` body + `x-nous-refresh-token` header + `:298-302` 400→`RefreshExpiredError` / network error→`ProviderError` + `:304-326 _token_response_to_session()` parameterized exceptions + `:207-242 complete_login()` capturing the initial RT; `hermes_cli/dashboard_auth/middleware.py:236 _attempt_refresh()` + `:255 refresh_token=new_session.refresh_token` + `:302 _attempt_refresh(request, *, refresh_token)` —— **key fix**: AT absent + RT present no longer hard 401, instead goes the refresh path for transparent renewal + writes a new cookie; 3 regression cases (AT evicted + RT present / both cookies missing / RT-only + dead RT)
  - **Gateway structured stream-event protocol** (#37250, `787936d1`): 8 files +740 / -29; **new** `gateway/stream_events.py 171 lines` 7 frozen dataclasses (`:44 MessageChunk(text)` / `:56 MessageStop(final:bool)` / `:72 Commentary(text)` / `:85 ToolCallChunk(tool_name, args, preview)` / `:104 ToolCallFinished` / `:122 LongToolHint` / `:135 GatewayNotice`); **new** `gateway/stream_dispatch.py 132 lines` `:40 class GatewayEventDispatcher(adapter, sink, enqueue_tool_line, tool_mode, preview_max_len, on_long_tool, on_notice)` + `:88-129 dispatch(event)` routing + mode filtering (`all`/`new`/`verbose`/`off`); `gateway/platforms/base.py:1873 supports_draft_streaming()` defaults False + `:1934 render_message_event(event, sink)` mapping MessageChunk→on_delta, MessageStop→on_segment_break, Commentary→on_commentary + `:1955 format_tool_event(event, mode, preview_max_len)` returning emoji+name+preview (or None to swallow the event); Telegram `gateway/platforms/telegram.py:2498 send_draft()` applying `format_message()` + `parse_mode=MARKDOWN_V2` + `:2535-2542` MarkdownV2-first with BadRequest fallback to plain text — **ending the format jump between the draft streaming animation and the final sendMessage**; `gateway/config.py streaming.transport` default → `"auto"` so adapters with supports_draft_streaming==True auto-use native draft; `tests/gateway/test_stream_events.py +182` + `tests/gateway/test_telegram_send_draft_format.py +114`; **presentation-layer contract**: does not write to conversation history, preserving cache / message-flow invariants
  - **Per-platform streaming defaults** (#37303, `195c4d2a`): 2 files +86 / -1; `hermes_cli/config.py:1355-1364` comment (Telegram native sendMessageDraft is smooth→default on; Discord/Slack repeated editMessage flickers→default off); `:1365-1368 "platforms": {"telegram": {"streaming": True}, "discord": {"streaming": False}}`; deep-merge: user values win, the global `streaming.enabled` master gate still in effect; **does not bump `_config_version`**; dashboard auto-exposes the toggle (schema generated by DEFAULT_CONFIG); `tests/hermes_cli/test_per_platform_streaming_defaults.py +65`; accompanied by `d78d77e4 feat(config): surface gateway streaming block in DEFAULT_CONFIG (#37285)` + `134643a2 fix(desktop): reflect active toolset provider in config panel`
  - **TUI single `/model` command + unified Sessions overlay** (#37112, `fabca0bd`): 17 files +480 / -347; `hermes_cli/commands.py:126 CommandDef("model", ...)` still present + `/provider` alias removed + `apps/desktop/src/lib/desktop-slash-commands.ts` synced to drop `/provider` from PICKER_OWNED_COMMANDS + `tests/test_tui_gateway_server.py` flipped assertion; `ui-tui/src/components/activeSessionSwitcher.tsx 394 lines` merges /resume cold-start and /sessions live into one overlay — `:60-66 sessionRowKindAt(index, liveCount)` three states (new/live/history) + `:68-84 relativeSessionAge(ts)` today/yesterday/Nd ago + `:87-89 resumableHistory(history, live)` dedup by id; **armed-delete follows session id rather than row index** preventing mis-kill on 1.5s live-state polling reorder; `ui-tui/src/app/slash/commands/session.ts:99-122` /resume + /sessions + /session + /switch all open the overlay, with id resuming cold immediately, `new` creating live without guard, bare without guard
  - **Agent `runtime_cwd` single source of truth** (8 commits `4bc72960`+`16047655`+`f90777a6`+`75f47875`+`ac0cce5f`+`128da688`+`2564760d`+`eadfeef6`, all by emozilla `2026-06-01 16:55 -0700` committed within the same minute): **new** `agent/runtime_cwd.py 62 lines` 5 functions — `:20 _SESSION_CWD = ContextVar("HERMES_SESSION_CWD", default=_UNSET)` + `:23 set_session_cwd(cwd) -> Token` pinning for multi-session gateway + `:28 clear_session_cwd()` + `:32 _session_cwd_override()` + `:39-50 resolve_agent_cwd()` primary chain ContextVar override→TERMINAL_CWD (**isdir guard**)→getcwd (**propagating OSError, not swallowing it**) + `:53-62 resolve_context_cwd() -> Path|None` used by context-files, not guarding isdir (**leaves** None=getcwd fallback for local CLI, avoiding the gateway wrongly latching onto the install directory); `agent/system_prompt.py:43 from agent.runtime_cwd import resolve_context_cwd` + `agent/prompt_builder.py:17 from agent.runtime_cwd import resolve_agent_cwd` + `:806 host_lines.append(f"Current working directory: {resolve_agent_cwd()}")` + `:805-808` OSError guard; **fixing the multi-year unresolved issue cluster** #24882/#24969/#27383/#29265 — the configured working directory not entering the system prompt; `tests/agent/test_runtime_cwd.py 40 tests` (agent path / context path / SESSION_CWD override three sections, including OSError propagation, tilde, whitespace, asymmetric-design pin); accompanied by `f90777a6 refactor` switching existing callsites + `c79b80a8 test` into TestEnvironmentHints + `128da688 test(tools)` TERMINAL_CWD contract + `eadfeef6`+`75f47875` doc calibration of the None semantics; `31c40c72 fix(desktop)` project-folder session stabilization based on this (14 files +493 including `tests/agent/test_runtime_cwd.py +52` desktop-side regression)
  - **Model picker fuzzy search** (3 commits `7527e7ae`+`53f598e7`+`0fdab53e`): 5 files +696 / -55; **new** `web/src/lib/fuzzy.ts 192 lines` + mirror `ui-tui/src/lib/fuzzy.ts 177 lines` + `ui-tui/src/lib/fuzzy.test.ts 109 lines 15 tests`; `:19-24 interface FuzzyMatch{score, positions[]}` + `:53-119 fuzzyScore(target, query)` subsequence-match scoring exact(+20)/prefix(+8)/word-boundary(+3)/contiguous(+5)/first(+5)/gap penalty(-3 cap), returns null if not a subsequence + `:126-157 fuzzyScoreMulti(target, query)` whitespace-split AND semantics + `:168-192 fuzzyRank<T>(items, query, toText)` generic ranker returning RankedItem[] with positions; `web/src/components/ModelPickerDialog.tsx:12,160-165,171-178` provider+model rank + `<mark>` highlighting; `ui-tui/src/components/modelPicker.tsx 197 lines` type-to-filter live sorting + Backspace editing + Ctrl+U clear + Esc clears only (not returns) when the filter is non-empty; query `g4o` matches `gpt-4o`, `clad snnt` matches `claude-sonnet`
  - **Desktop session hygiene/archive/media streaming + connecting overlay** (#37099, `85b65e29`): 26 files +1000 / -77; `tui_gateway/server.py:2771-2824 session.create()` no longer creates a DB row, preventing "Untitled" session leakage (comment `:2819-2824` confirms the row is created lazily by `_ensure_session_db_row` + prompt.submit); `hermes_state.py:267 archived INTEGER NOT NULL DEFAULT 0` + `:1434-1448 set_session_archived(session_id, archived)` soft-hide + `:1569-1629 list_sessions(archived_only|include_archived)` three-state filter + `:3270-3292 count_empty_sessions()` guards `message_count=0 AND ended_at IS NOT NULL AND archived=0` preventing mis-deletion of empty sessions the user deliberately archived + `:3294-3309 delete_empty_sessions()` orphaning child sessions instead of cascading; `apps/desktop/electron/main.cjs:375-427 hermes-media://` custom-protocol secure/standard/stream/supportFetchAPI permissions + STREAMABLE_MEDIA_EXTS allowlist (.mp4/.webm/.mp3/.m4a etc.) returning 415 for non-allowlisted + electronNet.fetch Range support — **removing the 16 MB data-URL cap + enabling video seek**; `apps/desktop/src/app/settings/sessions-settings.tsx +168 :42 listSessions(200, 0, 'only')` pulling archived-only; `apps/desktop/src/components/gateway-connecting-overlay.tsx +183 :48-97` ASCII decode animation fading out on successful connection, bailing on boot.error; 9 follow-up fixes — `42392309 cancellable first-launch install` (`desktop-install-overlay.tsx +79`) + `5b71f7dd session search in sidebar` (138 lines) + `135c6509 stable in-workspace ordering + No-workspace default` + `de8bdf52 keep pinned + recent visible across compression` + `5e55b35c refactor: model management Command Center→Settings` + `a2b8e430 refactor: merge skills+tools pane` + `c2050183 content-hash build stamp --build-only/--force-build` (`tests/hermes_cli/test_gui_command.py +163`) + `ac76bbe2 GUI quality-of-life triage` 38 files +1638 / -2227 (including `apps/desktop/src/lib/ansi.ts +175` + `ansi.test.ts +123`) + `31c40c72 stabilize project folder sessions` based on runtime_cwd (14 files +493) + `134643a2 reflect active toolset provider in config panel`
  - **Skills Hub browse-cap fix + source links + copy button** (#37143, `59510d7b`): `hermes_cli/skills_hub.py:343 _PER_SOURCE_LIMIT` adds `"hermes-index": 5000` — **fixing the silent 50-item cap**; `:407-410` browse table adds an Identifier column (overflow=fold for copying long slugs) + `:429 r.identifier` row; `:451-456` replaces the generic Tip→actionable hint; `:741-746 parallel_search_sources` wired into `browse_skills()` fixing double-counting; `:748-752` **skips the external API** when the index is available; web portal `website/scripts/extract-skills.py` synthesizing sourceUrl (github/clawhub/skills.sh/lobehub/browse.sh) + `website/src/pages/skills/index.tsx` View source button + install Copy button + `tests/website/test_extract_skills.py 13 regression tests` (_source_url synthesis, priority, _guess_category cleanup 430→173 categories)
  - **Cron skill invisible-unicode changed to sanitization rather than hard-block** (#37245, `2c0d6483`): `tools/cronjob_tools.py:184-210 _strip_invisible_unicode(prompt) -> (cleaned, removed)` preserving legitimate emoji ZWJ; `:235-266 _scan_cron_skill_assembled(assembled)` returning `(cleaned_prompt, error)`; `:255-261` sanitize + record codepoints + skill body is install-time vetted and safe to sanitize; `:262-265` **re-scan** for directives after sanitization — **genuine injection directives still match**, not missed; `cron/scheduler.py:1184-1194` uses the cleaned prompt instead of the raw one; the raw `_scan_cron_prompt` path keeps hard-blocking; `tests/cron/test_cron_prompt_injection_skill.py:212-230` + `tests/tools/test_cronjob_tools.py:113-154`
  - **MCP HTTP fast-fail** (`c914e4a3` + `64f7f367`): `tools/mcp_tool.py:1475-1478 _MCP_CONTENT_TYPES = ("application/json", "text/event-stream")` + `:1480-1553 async _preflight_content_type()` HEAD/GET probe ≤5s detecting HTML and raising `NonMcpEndpointError` + `:1526-1531` HEAD-first falling back to GET on 405/501 + `:1537-1544` silent pass-through for DNS/timeout without second-guessing the SDK, **only judging 2xx**, missing/empty content-type or MCP-shaped → pass-through + `:1546-1552` error includes URL + actual content-type + actionable hint; `tests/tools/test_mcp_preflight_content_type.py 137 lines`; **no more waiting out the full connect_timeout on a wrong URL** + **no retry, avoiding repeatedly hammering the target**
  - **Kanban workspace inheritance** (`72e82f88` + `272c2f30`): `hermes_cli/kanban_db.py:4355-4370 decompose_triage_task` takes the root `workspace_kind`+`workspace_path` (previously forced scratch) + `:4365-4370` stores root_ws_kind/path for children + `:4381-4392` per-child override still wins + guards against the worktree path wrongly pointing + `:4393-4408` INSERT uses child_ws_kind/path; `272c2f30` `kanban_create` makes the worker inherit and see its own context clearly via the `HERMES_KANBAN_TASK` env; `tests/hermes_cli/test_kanban_decompose_db.py +62`
  - **File-safety sandbox-mirror double-layer soft guard** (`162c7856` + `1495f0cc`): `agent/file_safety.py:498-531 classify_sandbox_mirror_target(path)` path-shape detection `…/sandboxes/<backend>/<task>/home/.hermes/…` + `:520-521 _find_sandbox_mirror_segments()` backend-agnostic needing no resolver / no file existence + `:524-525` returns a dict (target/mirror_root/inner_path, the host path the user most likely wants to address) + `:534-563 get_sandbox_mirror_warning()`; `:582-610 classify_container_mirror_target(path, mirror_prefix)` inner-container case bind-mount stripping the sandboxes/ prefix + `:613-640 get_container_mirror_warning()`; wired into `tools/file_tools.py:328-376 _check_cross_profile_path()` existing write_file + v4a patch picking it up automatically with no API change; preventing the docker backend from writing two divergent copies of SOUL.md #32049/#32213/#32407
  - **Telegram observed-group media cache → platform-agnostic primitive** (`f768e75e` + `fa3b06b0`): `gateway/platforms/base.py:1313-1366 cache_media_bytes(data, filename, mime_type, default_kind)` platform-agnostic helper reusable by any adapter + `:1330-1332` resolving the extension from filename+MIME + sanitize + `:1334-1366 is_image/video/audio/document` dispatch returning CachedMedia with a sandbox-translated agent-visible path + `:1328 to_agent_visible_cache_path()` preventing leakage of paths with spaces; `gateway/platforms/telegram.py` observed-group path size-gate→download→cache_media_bytes→annotate + `_media_message_type()` helper consolidating the addressed-media type ladder
  - **Gateway extract-stripped tool-response recovery + final-delivery convergence** (#29346 `a1f76ba7` + `8bf498c2`): `gateway/platforms/base.py:1748-1761 _strip_media_directives(text)` stripping `[[audio_as_voice]]`/`[[as_document]]`/`MEDIA:<path>`; `:4082-4083 _response_pre_extract = response` **snapshotting before** extract_media/extract_images/extract_local_files; `:4114-4126` after extraction, **text empty + no attachments** → recover from the post-`extract_media` body (the MEDIA syntax already stripped the space-bearing path) + `:4120-4125 response_delivery_recovered` WARNING including pre-extract size + chat_id; `:4179-4200` text present + not `_tts_caption_delivered` → send; `:4333 response_delivery_dropped` ERROR guarding the "response non-empty but nothing sent" invariant; `tests/gateway/test_tool_response_drop_recovery.py +258`
  - **Weixin `asyncio.wait_for` replacing aiohttp ClientTimeout** (`56666901` + `765790a2`): `gateway/platforms/weixin.py:370-390 _api_post()` `asyncio.wait_for(_do(), timeout=timeout_ms/1000)` + `:393-414 _api_get()` same pattern + `:405-407` comment pinning the cron `run_coroutine_threadsafe()` scenario where aiohttp finds no running task; `:417-435 _get_updates()` + `:562-591 _do_upload/_download()` already on wait_for, now unified; `tests/gateway/test_weixin.py +145` regression cron→wechat
  - **MiniMax-M3 ≤204,800 stale-cache active invalidation** (#36726, `1ffa22ee`): `agent/model_metadata.py:204-208 "minimax-m3": 1_000_000` + `:1130-1140 _model_name_suggests_minimax_m3(model)` returning `"minimax-m3" in model.lower()` covering native + OpenRouter + Nous variants + `:1554-1567` step-1 cached-value hit then checks `cached ≤ 204_800 AND _model_name_suggests_minimax_m3(model)` → `_invalidate_cached_context_length(model, base_url)` + logs "Dropping stale MiniMax-M3 cache entry %s@%s -> %s"; **M3 is 1M context; the 204800 persisted pre-catalog via the generic 'minimax' catch-all no longer sticks forever**
  - **Bluebubbles group-message mention gating** (`05022066`): `gateway/config.py +16` + `gateway/platforms/bluebubbles.py +97` + `tests/gateway/test_bluebubbles.py +132` + user doc `website/docs/user-guide/messaging/bluebubbles.md +27`; following on from `abe0e19c refactor: simplify mention-gating helpers`, enabling "only reply when @-mentioned" config in groups
  - **xAI video routing by modality** (`8104b202`): `plugins/video_gen/xai/__init__.py +89` video / video-with-image split + `plugins/video_gen/xai/plugin.yaml` modality metadata + 4 tests + `tools/video_generation_tool.py +1`
  - **Gateway miscellany**: `f7a3509b fix(gateway): honor WECOM_ALLOWED_USERS in env-only WeCom DM allowlist` (`gateway/platforms/wecom.py:165-171` adding env fallback `os.getenv("WECOM_ALLOWED_USERS", "")` + `tests/gateway/test_wecom.py +33`) + `0cd5867b fix(whatsapp): honor dm_policy and group_policy open at the gateway` + `eee32cdd fix(gateway): fall back to in-process heartbeat when s6 sleep is missing #36208` (`hermes_cli/gateway.py +59` + `tests/hermes_cli/test_gateway_s6_dispatch.py +143/-34`) + `b14e15c48 fix(gateway): clean service restart notifications` (9 files +378/-34 + `gateway/run.py +198` + `gateway/platforms/telegram.py +6` + `tests/gateway/test_restart_notification.py +42` + `tests/gateway/test_telegram_thread_fallback.py +29`)
  - **Docker/CI maintenance**: `15cb4e22 install python3-venv` + `81dd43a8 preserve docker -w workdir in main-wrapper #35472/#36259` + `40ae1706 ci(docker): registry-backed build cache for arm64` + `4f7fe9bc fix(dashboard): surface Docker update guidance #34347/#37085`
  - **Installer**: `b34ee807 rename macOS installer to "Hermes" launcher #37516` + `1d9aacbd make commit pinning opt-in default to branch-follow` + `bb0619db align Codex OAuth persistence paths #37517` + `f600352e` merge `installer-optional-commit-pin` + `0c29cfd1 clarify desktop install retry guidance`
  - **TUI status bar 10-in-a-row**: `2f171743` pin status/model/whole-segment tail/smaller cwd + `e59b815c` prioritize status/model over cwd on narrow screens + `899e8b90` keep fmtCwdBranch default cap cwd at call site + `1d7a1c00` busy reservation /indicator-style aware + `13a2350c` pass indicatorStyle FaceTicker + `9cb7d40d` derive busy/duration from fmtDuration + `e25b2a6e` address Copilot review + `7d51cd75` merge bb/tui-statusbar-responsive + `038ed94a fix(cli): reset terminal input modes on TUI exit` + `a6b6afdf` merge maxmilian fix
  - **Model picker multiple fixes**: `afea650e fix(model-picker): OpenAI shows curated models; OpenRouter no longer phantom-shows #37404` (`hermes_cli/models.py +23` + `tests/hermes_cli/test_openai_picker_curated.py +96`) + `21f55af7 stop routing OpenAI selection to OpenRouter #37175` + `79bfddd3 restore gemini-3-flash-preview to Gemini OAuth picker #37606` + `e946f49a add gemini-3.5-flash to Gemini OAuth + API-key pickers #37046`
  - **CLI/Memory/Simplex minor fixes**: `043350df fix(cli): prepend queued notes safely to multimodal messages` + `c35ede78 refactor(cli): normalize note avoid blank lines in prepend helper` + `a26a12ad test(cli): cover _prepend_note_to_message str/list handling` + `32032e1e fix(simplex): avoid reconnecting healthy idle websocket` + `f24b7ed9 fix: make Honcho startup fail open` + `fc995634 feat(dashboard): add terminalBackground field to DashboardTheme` + `34468ed0 fix: normalize terminalBackground default and drop unrelated lockfile churn` + `d4b533de fix: batch of small robustness/correctness fixes from @kyssta-exe`
  - **Docs/chore**: `92273e4f docs: add 25 new community user stories #37048` + `c45593ce docs: expand quickstart Skills section #37047` + `3eb6bd7f docs: add Desktop App guide #37457` + `7450bee8 fix(docs): update desktop app docs` + AUTHOR_MAP 4 entries (`f1237aa9`/`d967e744`/`3a8d643d`/`ddc22866`) + `d183f75e chore: uptick` + `8977bf28` Potential fix + `267e7fd3`/`23c0578b` merge
- Verification strategy: every conclusion has at least one `grep -n` / `Read` / `git show <sha> --stat` hit in the `/tmp/hermes-agent` checkout @ `c47b9d126`; every `file:line` references the current source's actual line number; functional descriptions cross-checked against the corresponding PR title + commit body + actual hunk content; at the 104-commit scale with 22% feat share, focus on the 17 core clusters (4 dashboard + 1 streaming protocol + 1 per-platform stream + 1 TUI sessions + 1 runtime_cwd + 1 fuzzy picker + 1 desktop hygiene + 1 skills cap + 1 cron unicode + 1 MCP fast-fail + 1 kanban inherit + 1 file-safety mirror + 1 telegram media cache + 1 gateway extract recover + 1 weixin asyncio + 1 minimax-m3 + 1 bluebubbles + 1 xai-modality) + ~26 standalone fix/refactor clusters

## [2026-06-01] sync | hermes-agent eb3cf9750 → b9646276f (58 commits, Desktop App + Dashboard Admin Panel + /undo [N] three major features landed)
- Sync range: hermes-agent/main `eb3cf9750` (2026-05-31 12:13 -0700) → `b9646276f` (2026-06-01 09:57 -0700), **58 commits**, ~22-hour window
- Verification baseline: `/tmp/hermes-agent` full-history clone (`git fetch --unshallow origin main`) @ `b9646276f`, every conclusion has at least one `grep -n` / `Read` / `git show <sha> --stat` hit
- Version: still v0.15.1 (`pyproject.toml:7 version = "0.15.1"` unchanged, **no new release tag**); but two long-deferred mega-PRs landed
- Commit-type distribution: 36 fix / 16 feat / 4 chore / 1 revert / 1 merge (27% feat, including two mega-integrations and 7 standalone features)
- New file: `changelog/2026-06-01-update.md` (550+ lines, 18 sections)
- Updated files:
  - `README.md` — version badge `v0.15.1 (eb3cf975) → v0.15.1 (b9646276)`, Changelogs 33 → 34, statistics block tracking HEAD and last-updated date synced to 2026-06-01, new changelog list entry (three major features + 7 standalone feats + security + Docker etc. combined summary)
  - `index.md` — top tracking fields (HEAD `b9646276f` / Total pages 33 → 34 changelogs / Last updated 2026-06-01), new 2026-06-01 entry in the changelog list
  - `log.md` — this entry
- Core conclusions (all verified against source, each `file:line` reference is the current source's actual line number):
  - **Hermes Desktop App** (#20059, `51c68d4ab`): 442 files +114,155 / -3,124; directory structure `apps/desktop/{electron,src,scripts,assets,public}` + `apps/bootstrap-installer/` Tauri Windows installer + `apps/shared/` workspace shared; CLI entry `hermes_cli/main.py:14716-14759 subparsers.add_parser("desktop", aliases=["gui"], ...)` with `--skip-build`/`--source`/`--build-only`/`--fake-boot`/`--ignore-existing` 5 flags; remote-backend mode `HERMES_DESKTOP_REMOTE_URL` + `HERMES_DESKTOP_REMOTE_TOKEN` short-circuiting the local Python spawn (WSL2/Windows GUI cross-boundary)
  - **Dashboard full admin panel** (#36704, `b571ec298`): 9 files +3,189 / -1; 4 new pages `web/src/pages/{McpPage,PairingPage,WebhooksPage,SystemPage}.tsx` (446+276+447+663 lines); `web/src/App.tsx:78-81,131-134` routing; `hermes_cli/web_server.py +786` (6300→7079 lines) adding 17 endpoints (MCP 4 + Pairing 4 + Webhooks 3 + Gateway 3 + Credentials 3 + Memory 3 + Ops 6); 228-line `test_dashboard_admin_endpoints.py`
  - **`/undo [N]` three-layer landing** (#21910 SaguaroDev + #36699 Teknium): 5 commits
    - State (`3e59be0c4`): `hermes_state.py:288 active INTEGER NOT NULL DEFAULT 1` + `:315-316` deferred index + `:2426 rewind_to_message` soft-delete + `:2513 restore_rewound` undo-of-undo + `:2537 list_recent_user_messages` + read API `:2001 include_inactive=False` opt-in audit + `:863-870` v12 backfill
    - Memory hook (`31cfa08c6` + `e1951ce70`): `agent/memory_provider.py:175 on_session_switch(*, rewound=False, ...)` distinguishing user switch vs undo implicit rewind; not forwarded when the caller doesn't pass it
    - TUI (`243e836dc`): `tui_gateway/server.py +51` command.dispatch undo branch
    - CLI (`3f7d1c801`): `cli.py:7106 undo_last(n, prefill)` in-memory truncate + soft-delete + agent surgery + memory notify + editable buffer prefill; `:8721-8728` slash parsing
    - Gateway (`0622a70eb`): `gateway/run.py:8022` parsing N + `:11630+ _handle_undo_command` echoing the backed-up text (messaging has no composer); `gateway/session.py SessionStore.rewind_session`; 16 `locales/*.yaml` synced `undo.removed{turns}` + `undo.invalid_count`
  - **Curator inactivity pruning + full skill-usage telemetry** (#36701, `70e1571d8`): `agent/curator.py +53` default off + days-since-last-use **computed forward from enablement** (avoiding mass-prune the moment the toggle is turned on) + hub installs never pruned; `tools/skill_usage.py +326` telemetry decoupled from curation-eligibility + new `usage_report()` + `provenance()`
  - **Blank-slate skills** (#36228, `2ed96372a`): `scripts/install.sh --no-skills` + `hermes profile create --no-skills` + runtime `hermes skills opt-out`/`opt-in` + marker `.no-bundled-skills`; `hermes_cli/skills_hub.py:1075/1145/1550-1553`; `tools/skills_sync.py:43,464,753 set_bundled_skills_opt_out()`
  - **Setup inline explanations** (#36227, `9074a154c`): `hermes_cli/setup.py +8/-4` "Quick Setup (Nous Portal) — free OAuth login, no API keys" vs "Full setup — BYO keys"
  - **Free tool pool entitlement** (#36153, `e1c7a9aa7`): `hermes_cli/nous_account.py:17,64,111,152` byte-for-byte aligned with Portal `tool-pool-eligibility.ts` + decoupled from paid/billing; `nous_subscription.py:889,903` per-tool checklist; `tools_config.py +40`
  - **MiniMax-M3 1M context** (#36214, `e3b3d4d75`): `agent/model_metadata.py DEFAULT_CONTEXT_LENGTHS['minimax-m3']=1_000_000` (longest-key-first, M2.x still 204,800); `a8526a415` openrouter+nous catalogs default to m3
  - **Model picker group-layer description**: `47d2d0589`/`84d82453a`/`c9a28dfb0` 3 commits
  - **Security: double gate on agent writes to `~/.hermes/config.yaml`**
    - Tool layer (`8f2931e3e`): `tools/file_tools.py:256 _hermes_config_resolved` + `:287` error message pointing to the `hermes config` CLI
    - Terminal layer (`4e9d886d9`): `tools/approval.py:131` comment "~/.hermes/config.yaml IS the security policy" + `:139 _HERMES_CONFIG_PATH` + `:166-170 _SENSITIVE_WRITE_TARGET` + `:369-370 tee/>/>>` + `:413-414 sed -i / sed --in-place` all gated; 9 regression tests
  - **Skills guard benign content + ignore honeypot** (`ba6ffd4ff`): `tools/skills_guard.py +137`, `.skillignore` / `.clawhubignore` (gitignore-style) excluding dev/docs; `SKILL.md` never ignorable; 80 tests passing (64 old + 16 new)
  - **Gateway MEDIA tag 4-in-a-row**: `e8827ef70` (JSON string values) / `fb1b681b3` (JSON-embedded verbatim) / `521d06975` (restrict auto-append to producer tools) / `3ccf4fdc6` (code blocks + blockquotes) / `6c73e8ffa` (mask-as-locator mode, "masking is a locator, not a text rewrite"); `tests/gateway/test_platform_base.py +16` inline-code-survives
  - **Gateway service restart-notification cleanup** (`b14e15c48`): 9 files +378 / -34; new tests `test_restart_notification.py +42` + `test_telegram_thread_fallback.py +29`
  - **Streaming broken-stream no longer falsely reporting output truncation** (#36705, `023149f66`): `agent/conversation_loop.py +64` distinguishing broken stream (retry-bump) vs output_length truncation (length-resume); `tests/run_agent/test_run_agent.py +75`
  - **Desktop / Dashboard 9 follow-up fixes**: `3ef97a61b`/`fa4ebaa8b`/`77bb64813`/`7fbe9b79a`/`0bc616ecf`/`79f7e7a1e`/`359f2be12` (drop files anywhere new `chat-drop-overlay.tsx` + `use-file-drop-zone.ts`) / `c1a531d06`/`e1eba6f8c`
  - **Docker s6 / startup-permissions 10-in-a-row**: `b3aaf2676`+`e3998d471` (Playwright headless_shell #35717) / `f106e58af` (s6 envdir before browser path #34601) / `bdceedf78` (chown top-level state #35098) / `380ce4789` (non-root no longer drops privs #34837) / `064875a54` (s6 /init image #34628) / `a60bff282` (tini compat shim #34192) / `740fb28d0` (chown ensure_hermes_home #34107) / `1031031de` (skip boot chown when volume already remapped #35027) / `758454d1e` (**HERMES_UID/GID validation preventing stage2-hook privilege escalation #35340**) / `dcbf62e26` (s6 gateway state legacy run cmd #34829)
  - **Miscellany**: `b9646276f` (HEAD, `os.fchmod` Windows guard atomic_json_write) / `92a567db2` (CI #36687) / `cd8aa389c` (revert WSL terminal clamp #36096) / `cf328723d` (Windows native GA removes early-beta #36093) / `9a82cd33d`+`4e530f1a2` (Windows installer GitHub Action signing #36190) / `a75a45414`+`e2ee9177f` (forwarded secret fallback `.hermes/.env` #35583) / `a5371b3e6`+`ef3a650f0`+`ec6261ae2` (AUTHOR_MAP)

## [2026-05-31] sync | hermes-agent 689ef5e2 → eb3cf9750 (141 commits, v0.15.1 maintenance window)
- Sync range: hermes-agent/main `689ef5e2` (2026-05-29 13:30 -0700) → `eb3cf9750` (2026-05-31 12:13 -0700), **141 commits**, ~47-hour maintenance window
- Verification baseline: `/tmp/hermes-agent` full-history clone @ `eb3cf9750`, commit-by-commit + `grep -n` + `git show <sha> --stat` verified
- Version: still v0.15.1 (`pyproject.toml:7 version = "0.15.1"` unchanged, **no new release tag**, pure incremental maintenance)
- Commit-type distribution: 97 fix / 11 feat / 11 test / 5 chore / 4 perf / 2 docs / 2 refactor / 1 security / 1 revert (≈ 69% fixes, characteristic of the cooldown period after v0.15.1)
- New file: `changelog/2026-05-31-update.md` (450+ lines, 28 sections)
- Updated files:
  - `README.md` — version badge `v0.15.1 (689ef5e2) → v0.15.1 (eb3cf9750)`, Changelogs 32 → 33, tracking HEAD and last-updated date synced, new changelog list entry
  - `index.md` — top tracking fields (HEAD `eb3cf9750`), Total pages 32 → 33 changelogs, new 2026-05-31 entry in the changelog list (141-commit overview)
  - `concepts/context-compressor-architecture.md` — top frontmatter `updated/tags/sources` synced; new section "2026-05-31 increment — `/compress here [N]` boundary-aware + Compressor 4-in-a-row fixes" (`hermes_cli/partial_compress.py` 235 lines + 4 compressor fixes + status-bar token clamp + docs threshold clarification)
  - `concepts/kanban-multi-agent-board.md` — top adds 2026-05-31 two-feature + three-reliability-fix paragraph (task_attachments table + `goal_mode`/`goal_max_turns` fields + legacy TEXT-PK rebuild + iteration-budget fix + recompute_ready failure_limit alignment); file-index table appends 4 new rows
  - `concepts/cli-architecture.md` — frontmatter synced; new section "v0.15.1 maintenance window increment" covering Quick Setup→Nous Portal + Full Setup happy-defaults + curses-picker migration + `hermes prompt-size` + `/compress here` entry + Tool Gateway always shown + Model picker 3-in-a-row + CLI status cluster + Update/install 8 clusters + process title + MCP discovery non-blocking + TUI cluster; related-files table adds 3 rows
  - `concepts/messaging-gateway-architecture.md` — frontmatter synced; new section "v0.15.1 maintenance window increment": Telegram DM topic double fix (synthetic notification preserving metadata + `_get_dm_topic_info` class-level resolution) + WhatsApp/WeChat text debounce batching + `/stop` across participants + `_HERMES_GATEWAY` self-instruction-loop three-layer defense + nested `gateway.platforms` merge + watcher batching + LRU cap + httpx pool retry + send_message email + 12 others + media-delivery path neutralization four-layer
  - `concepts/security-defense-system.md` — frontmatter synced; new section "v0.15.1 maintenance window increment": CVE-2026-48710 Starlette pin (3 places + comment) + mutation-verifier footer path-neutralization five-layer defense + self-instruction-loop defense + Dashboard chat WS insecure-non-loopback + Discord mention not redacted + Skills rmtree read-only + interrupt state-leak fix + checkpoint preflight priority
  - `concepts/fuzzy-matching-engine.md` — frontmatter synced; new section "2026-05-31 increment — file IO robustness 3-in-a-row": write/patch atomicity (`_atomic_write` line 772) + UTF-8 BOM handling (`_UTF8_BOM` line 127-143 + `_file_has_bom` property) + compact gutter (`<n>|content` ~14% token savings, removing the `HERMES_READ_GUTTER` env escape hatch) + relative-path anchored to absolute base
  - `concepts/session-search-and-sessiondb.md` — frontmatter synced; new section "v0.15.1 maintenance window increment": FTS5 graceful degradation (`hermes_state.py:452 _sqlite_supports_fts5` + 4-commit cluster + uv-managed Python ensuring FTS5 + warning text pointing to supported install) + mid-session model switching persisted (`SessionDB.update_session_model`)
  - `concepts/agent-loop-and-prompt-assembly.md` — frontmatter synced; new section "2026-05-31 increment — Turn-Completion Explainer + max-iterations summary-path fix" (`conversation_loop.py:4493-4540` + `run_agent.py:2179 _turn_completion_explainer_enabled` + `config.py:1255 display.turn_completion_explainer` default True + max-iter summary path schema-foreign keys strip #34436)
  - `concepts/auxiliary-client-architecture.md` — frontmatter synced; new section "v0.15.1 maintenance window increment": cumulative-resend tool-arg fix → reverted 6h later, two-commit tug-of-war (streaming saga) + Anthropic thinking-signature degradation after orphan-strip (Opus 4.8 extended-thinking) + default no max_tokens cap + custom provider 4-tuple runtime main
  - `concepts/browser-tool-architecture.md` — frontmatter synced; new section "2026-05-31 increment — CDP DOM-node serialization fallback + Vision 4 MB earlier cap" (`browser_supervisor.evaluate_runtime` auto-retry `returnByValue=false` + `_browser_eval` subprocess actionable hint + vision 4 MB embed cap preventing session wedge + 4xx no retry)
  - `concepts/prompt-builder-architecture.md` — frontmatter synced; new section "2026-05-31 increment — `hermes prompt-size` diagnostic command" (`hermes_cli/prompt_size.py:141 cmd_prompt_size` + 6-category breakdown + `--platform` / `--json` flags + offline run)
  - `concepts/mcp-and-plugins.md` — frontmatter synced; new section "v0.15.1 maintenance window increment": stdio MCP descendants reclaimed via process-group signal (`tools/mcp_tool.py:2270-2281 _stdio_pgids` + `:3699 killpg`) + agent-capable startup MCP discovery non-blocking (**new module** `hermes_cli/mcp_startup.py` 59 lines) + OAuth reconnect poll changed to `await asyncio.sleep` + TUI startup not blocked by slow/dead MCP + mcp_serve into py-modules + tool_output_limits no longer cached
  - `concepts/terminal-backends.md` — frontmatter synced; new section "2026-05-31 increment — cwd persistence + spawn_via_env preventing double wrapping" (`tools/terminal_tool.py:1738 _resolve_command_cwd` ACP→env.cwd→init priority + `tools/environments/base.py:843-846 rewrite_compound_background=False` skipping the second rewrite)
  - `concepts/lsp-integration.md` — frontmatter synced; new section "2026-05-31 increment — Windows .cmd shim double fix" (spawn probing `.cmd/.bat` going through shell + installer probe sweep `[name, name+".exe", name+".cmd", name+".bat", name+".ps1"]`)
  - `concepts/voice-mode-architecture.md` — frontmatter synced; new section "2026-05-31 increment — allow voice over SSH (probe PulseAudio / PipeWire socket)" (probing `PULSE_SERVER` unix path / `PULSE_RUNTIME_PATH/native` / PipeWire socket)
  - `concepts/smart-model-routing.md` — frontmatter synced; new section "2026-05-31 increment — Model picker UX 3-in-a-row" (multi-endpoint provider merged into one line + catalog TTL 24h→1h + deepseek-v4-flash into curated + grouped by maker + mirror test cleanup)
  - `log.md` — this entry
- Core conclusions (all verified against source, key `file:line` references are the current source's actual line numbers):
  - **Setup**: `hermes_cli/setup.py:3010` menu text + `:3064 _run_first_time_quick_setup` calling `hermes_cli.main._model_flow_nous`; `/tmp/hermes-agent` `git show de4f40ed0 --stat` verified
  - **`/compress here [N]`**: `hermes_cli/partial_compress.py` 235 lines, 5 functions (`:55 parse_partial_compress_args` / `:111 _coerce_keep` / `:124 split_history_for_partial_compress` / `:180 rejoin_compressed_head_and_tail`); `cli.py:10006-10019` routing (verified)
  - **`hermes prompt-size`**: `hermes_cli/prompt_size.py:141 cmd_prompt_size` (153 lines) + `hermes_cli/main.py:14467-14486` subparser registration (verified)
  - **Kanban attachments**: `hermes_cli/kanban_db.py:399 attachments_root` / `:429 task_attachments_dir` / `:889 class Attachment` / `:1044-1079 CREATE TABLE task_attachments` / `:2535-2620` accessors + `plugins/kanban/dashboard/plugin_api.py:638-640 _MAX_ATTACHMENT_BYTES=25*1024*1024` / `:687-727` POST / `:763 root.resolve()` (verified)
  - **Kanban goal_mode**: `hermes_cli/kanban_db.py:737 goal_mode: bool=False` / `:740 goal_max_turns: Optional[int]` / `:974,977` CREATE TABLE INTEGER NOT NULL DEFAULT 0 / `:1616-1624` additive migration / `:813-817` row→Task deserialization (verified)
  - **read_file gutter**: `tools/file_operations.py:707-713` documents the compact gutter; `grep -r HERMES_READ_GUTTER` zero hits repo-wide (env fully removed)
  - **write/patch atomicity**: `tools/file_operations.py:772 _atomic_write` + `:1192-1207` patch path temp + mv (verified)
  - **UTF-8 BOM**: `tools/file_operations.py:127 _UTF8_BOM` + `:131 _strip_leading_bom` + `:142 _starts_with_utf8_bom` + `:848 _file_has_bom` + `:947` read comment (verified)
  - **FTS5**: `hermes_state.py:452 _sqlite_supports_fts5` + `:441-444` warning + `:514 _ensure_fts_schema` + `:747-812` v10 trigram same gate (verified)
  - **Starlette CVE**: `pyproject.toml:86,118,125` three pins `starlette==1.0.1` + `:178` comment (verified)
  - **process title**: `hermes_cli/main.py:68 _set_process_title` + `:84-86 setproctitle` + `:11505 main()` entry call (verified)
  - **MCP pgid**: `tools/mcp_tool.py:2270-2281 _stdio_pgids: Dict[int,int]` + `:3699-3700 killpg` docs (verified)
  - **MCP startup**: `hermes_cli/mcp_startup.py` 59-line new file (verified)
  - **Telegram DM topic**: `gateway/run.py:12897 getattr(type(adapter), "_get_dm_topic_info", None)` + `:14232,14251 _is_telegram_dm_topic_target` + `gateway/platforms/telegram.py:1292,1318,1469` (verified)
  - **`_HERMES_GATEWAY` self-instruction loop**: `gateway/run.py:740 os.environ["_HERMES_GATEWAY"]="1"` + `hermes_cli/gateway.py:5427,5512` rejection detection + `cli.py:598-600` defense (verified)
  - **Watcher batching**: `gateway/run.py:4475-4490` atomic separation + `await asyncio.sleep(0)` every 100 (verified)
  - **Telegram cli alternation curses**: `hermes_cli/setup.py:3010` Quick Setup menu text
  - **Terminal cwd**: `tools/terminal_tool.py:1738 _resolve_command_cwd` + `:2034 effective_cwd` + `:2255 cwd field` (verified)
  - **spawn_via_env preventing double rewrite**: `tools/environments/base.py:843-846` comment + `rewrite_compound_background=False` path (verified)
  - **Turn-completion explainer**: `agent/conversation_loop.py:4493-4540` + `run_agent.py:2179-2204 _turn_completion_explainer_enabled` + `hermes_cli/config.py:1255` default True (verified)
- Key commits sampled with `git show <sha> --stat`: `de4f40ed0` (Quick Setup Nous Portal) / `bcc830100` (`/compress here` 235-line new module) / `61268ff7a` (prompt-size 153 lines) / `b47cb1bbf` (Kanban attachments 13 tests) / `0cd7d54b0` (Kanban goal_mode additive migration) / `ea6eaabd8`+`b1a25404b` (gutter compact + env removal) / `39f6b6e9d` (atomic write) / `5f84c9144` (UTF-8 BOM) / `5ad2b4c6d`+`97ecfa0fc`+`a7421dc7d`+`355af2c20`+`4fa20f9a8`+`ec67def5b` (FTS5 graceful degradation 6 clusters) / `0437137ff` (Starlette CVE) / `84ee80eb5` (process title) / `93e6a05ef`+`e1293bde4`+`50db2d9c1`+`7b0915037` (model picker four clusters) / `64628ea89` (Anthropic thinking signature) / `ca03486b6`→`2b5268f71` (streaming saga) / `4259bab7d`+HEAD `eb3cf9750` (Telegram DM topic double fix) / `b0ce47daa`+`cddb7283d` (WhatsApp/WeChat debounce) / `42bbd221e`+`56b8dccf2`+`020601d41`+`e38b0b55d` (compressor 4-in-a-row) / `a29d64e50` (MCP pgid) / `0c6e133c0` (MCP startup) / `eb9bfd392` (asyncio.sleep) / `cbf851ae1` (TUI MCP) / `a57cc0008` (packaging) / `92ad7cc62` (Browser CDP) / `0ffbcbbe7`+`b4cf114f6` (Vision 4 MB cap + fail-fast) / `d4e7b2fc1` (Voice SSH) / `1fc7bdc5e` (Tool Gateway) / `5a72e82fd`+`9d2571c86`+`e481b1533` (TUI agents nudge) / `b1d34cf6e`+`cd067ab91`+`64998fa93`+`16882cfde` (TUI miscellany) / `59b0ea98c`+`fb0ab2764` (explainer) / `9b78f411c`+`4ec0adebe`+`bdfba4524`+`02d1da49d`+`c2cbe2c97`+`5cd6c1717`+`bd72d333d`+`e8076c1eb`+`234ac0093` (security wave 9 commits) / `96643b4a5`+`7a315bd70`+`6f8975dcd` (file/terminal/spawn) / `296fcdfa5`+`460771bf0` (LSP Windows) / `794519c6a`+`e1945ff69` (state model switching) / `1bdb29d93`+`2334228ec`+`14517ac1f`+`2475244ca`+`9ed9af2f7`+`bb79bcde6`+`c1b2d0917`+`bebd4f851` (update 8 clusters) / `1044d9f25`+`32899279a`+`0036c7292`+`dc4de1437`+`3c21fed09`+`e8cacb57d`+`44f3e5186`+`6d2727ef1`+`0bfe19ba1`+`d3724c0be`+`bfc4a2603`+`8bd00607d`+`9d4c81130`+`2259c15e4`+`45bc65abb`+`91a98d151`+`45465b0d5`+`2b16b756a`+`51d165a8e`+`1b955450e`+`20d073fd0`+`827ce602d`+`aa32edcac`+`d27601837`+`860cf28da`+`04de307d6`+`5921d6678`+`6a72af044`+`9fbde54b5`+`433bffff5`+`f2d4cf4f7`+`897f9533e`+`bede3cf12`+`182739fcd`+`6baf0016b`+`8ae0802d5`+`83a7d0b60`+`6a08fd3c3`+`8e5a6854c`+`6ab71d3bb`+`c70dca3a8`+`10dec7c6d`+`40fcb9658`+`622e53437`+`2062a8400`+`54aa4db1d`+`636ff636d`+`b4cf114f6`+`9d2571c86`+`e481b1533`+`5a72e82fd`+`8738cb92c`+`87e ...` and so on, ~100+ miscellaneous fix/perf/test/chore/refactor commits
- Verification strategy: every conclusion has at least one `grep -n` / `Read` hit in the `/tmp/hermes-agent` clone @ `eb3cf9750`; every `file:line` references the current source's actual line number; functional descriptions cross-checked against the corresponding PR title + commit body + actual hunk content; at the 141-commit scale with 97% fix share, focus on verifying the 11 feat + 4 perf + 1 security + 1 revert upstream PRs + large code additions (235 / 153 / 59-line three new modules)

## [2026-05-29] sync | hermes-agent 963d22c → 689ef5e2 (275 commits, v0.15.0 + v0.15.1)
- Sync range: hermes-agent/main `963d22c` (2026-05-27) → `689ef5e2` (2026-05-29), 275 commits
- Verification baseline: `/tmp/hermes-src` blobless clone @ `689ef5e2`, commit-by-commit + git grep + Read verified
- New file: `changelog/2026-05-29-update.md` (374 lines)
- Updated files:
  - `README.md` — version badge `v0.14.0 (963d22c) → v0.15.1 (689ef5e2)`, new changelog badge, web-tools row corrected (crawl removed), new 2026-05-29 entry in the changelog list
  - `index.md` — top tracking fields, new 2026-05-29 entry in the changelog list
  - `concepts/web-tools-architecture.md` — top banner noting that the web_crawl tool and crawl-backend descriptions are all historical information (#33824 removal)
  - `concepts/mcp-and-plugins.md` — top banner adding mTLS client certificate (#33721) + tool progressive disclosure extended to MCP/plugin tools
  - `concepts/session-search-and-sessiondb.md` — top banner adding `hermes_state.py:3267 optimize_fts` / `:3306 vacuum` + `hermes sessions optimize` CLI
  - `concepts/smart-model-routing.md` — top banner adding claude-opus-4-8 + gemini-3.5-flash + step-3.7-flash model-catalog update
  - `concepts/memory-system-architecture.md` — top banner adding the `sync_turn` new `messages` parameter (`agent/memory_provider.py:115-133`)
  - `concepts/kanban-multi-agent-board.md` — top adding the 2026-05-29 reliability wave (terminate endpoint + per-profile concurrency + SQLite tear-resistance + close-FD etc.)
  - `log.md` — this entry
- Core conclusions (all verified against source):
  - Dual-version release v0.15.0 (`0c859a1c0` #34008) + v0.15.1 (`e71a2bd11` #34222), `pyproject.toml:7 version = "0.15.1"`
  - claude-opus-4-8/4-8-fast: `agent/anthropic_adapter.py:98` / `agent/model_metadata.py:144-145` / `agent/usage_pricing.py:92,104` / `hermes_cli/models.py:35-36,144`
  - tool progressive disclosure extended to MCP+plugins: `tools/tool_search.py` + 5 companion files (`369075dc9`)
  - MCP mTLS: `tools/mcp_tool.py:573-625 _resolve_client_cert` (`87e5b2fae` #33721)
  - web_crawl removal: 23 files changed (`5e1f793430` #33824), non-test `*.py` no longer reference `web_crawl`
  - SessionDB optimize_fts + vacuum: `hermes_state.py:3267,3306` + `hermes_cli/main.py:13414,13596` (`38695254f`)
  - Kanban terminate: `plugins/kanban/dashboard/plugin_api.py:1317` (`9d4fda995`), full path `/api/plugins/kanban/runs/{run_id}/terminate`
  - Memory `sync_turn` adds `messages` parameter: `agent/memory_provider.py:115-133` (`5a95fb2e1`), not a new standalone hook
  - Context Engine pluggable ABC: `agent/context_engine.py:32 class ContextEngine(ABC)` (`9b5dae17a`), plugin directory `plugins/context_engine/<name>/`
  - Krea 2: enters `FAL_MODELS` in `tools/image_generation_tool.py` (`6d947e4d7` #33506); the existing `plugins/image_gen/krea/` direct backend already existed as of the previous sync
  - FAL video via the Nous gateway: `plugins/video_gen/fal/__init__.py:326-331` (`d04b3c193`)
  - Skills: skills.sh 858→19,932 (sitemap, #34025), ClawHub 200→20k+ (#33748), NVIDIA tap, new `optional-skills/autonomous-ai-agents/{antigravity-cli,grok}/`
  - Docker s6: persist-across-processes (#20561) + orphan reclamation, config `terminal.docker_persist_across_processes`
  - Security: Nous JWT-only, AWS subprocess credential stripping, code-exec approval-bypass regression cluster (`108397726`/`21aeefe5f`/`655090b3d`/`4bdae3477`), `API_SERVER_KEY` required

## [2026-04-07] create | Wiki initialized
- Domain: Hermes Agent — Skills System and Memory
- Structure created with SCHEMA.md, index.md, log.md
- Directory structure: raw/{articles,papers,transcripts,assets}, entities, concepts, comparisons, queries

## [2026-04-07] create | Batch-created 8 wiki pages
Based on an in-depth analysis of the hermes-agent codebase (814 files):

**Concept pages (6):**
- skills-system-architecture — progressive disclosure architecture
- memory-system-architecture — frozen-snapshot pattern
- agent-loop-and-prompt-assembly — agent loop and prompt construction
- skills-and-memory-interaction — the complementary relationship between Skills and Memory
- toolsets-system — tool grouping system
- session-search-and-sessiondb — FTS5 cross-session search
- messaging-gateway-architecture — unified gateway for 14+ platforms
- context-compression — context compression

**Entity pages (2):**
- aiagent-class — AIAgent core class
- memorystore-class — MemoryStore core class

## [2026-04-08] create | 16 thematic system analyses
Based on in-depth source analysis, completed 16 topics:

**Core Architecture (6):**
- skills-system-architecture — progressive disclosure architecture
- memory-system-architecture — frozen-snapshot pattern
- agent-loop-and-prompt-assembly — agent loop and prompt construction
- skills-and-memory-interaction — the complementary relationship between Skills and Memory
- toolsets-system — tool grouping system
- session-search-and-sessiondb — FTS5 cross-session search

**Performance and Optimization (5):**
- parallel-tool-execution — smart concurrency-safety detection
- prompt-caching-optimization — Anthropic caching strategy
- fuzzy-matching-engine — 8-strategy chain fuzzy matching
- model-metadata-and-routing — model-metadata caching
- large-tool-result-handling — large-result handling

**Security and Reliability (4):**
- security-defense-system — 5-layer defense system
- interrupt-and-fault-tolerance — interrupt propagation and fault tolerance
- credential-pool-and-isolation — credential pool and isolation
- iteration-budget-and-delegation — iteration budget and delegation

**Platform and Extensibility (7):**
- cli-architecture — CLI architecture
- gateway-multi-platform — multi-platform gateway
- configuration-and-profiles — configuration and Profile
- mcp-and-plugins — MCP and plugins
- terminal-backends — terminal backends
- cron-scheduling — Cron scheduling
- trajectory-and-data-generation — trajectory saving

- index.md updated to 24 pages, organized by category
- SCHEMA.md has defined the complete tag taxonomy

## [2026-04-08] update | Tool Registry wiki page created
- File: concepts/tool-registry-architecture.md
- Source: tools/registry.py (10KB/275 lines)
- Core content: central tool registry system, declarative registration + centralized dispatch, circular-import-safe design, __slots__ memory optimization, MCP dynamic-deregistration support
- Created cron job: Hermes Wiki topic authoring (one per hour), repeated 8 times
- index.md updated to 25 pages

## [2026-04-08] update | Auxiliary Client wiki page created
- File: concepts/auxiliary-client-architecture.md
- Source: agent/auxiliary_client.py (85KB/2127 lines)
- Core content: auxiliary LLM client router, multi-provider resolution chain (8-level fallback), adapter pattern (Codex/Anthropic unified to the chat.completions interface), client caching + event-loop safety, payment/quota-exhaustion automatic fallback, task-level independent configuration
- index.md updated to 26 pages

## [2026-04-08] update | Browser Tool automation wiki page created
- File: concepts/browser-tool-architecture.md
- Source: tools/browser_tool.py (84KB/2202 lines)
- Core content: multi-backend browser automation (local/Cloud/CDP/Camofox), accessibility-tree textual page representation, three-layer security defense (SSRF/injection/policy), concurrent-session isolation (independent socket directories), background cleanup thread + atexit double safeguard
- index.md updated to 27 pages

## [2026-04-08] update | Web Tools search/extract wiki page created
- File: concepts/web-tools-architecture.md
- Source: tools/web_tools.py (85KB/2099 lines)
- Core content: multi-backend search/extract/crawl (Firecrawl/Exa/Parallel/Tavily), LLM smart content compression (single-pass + chunked-parallel + synthesis), Firecrawl dual-path architecture (direct API + Nous Gateway), four-layer security defense, standardization layer unifying output format
- index.md updated to 28 pages

## [2026-04-08] update | Two wiki pages created (Prompt Builder + Context Compressor)
- File: concepts/prompt-builder-architecture.md
  - Source: agent/prompt_builder.py (40KB/959 lines)
  - Core content: modular system-prompt assembly, context-file injection defense (10 threat patterns + 11 invisible Unicode), skill-index caching + snapshot persistence, platform-prompt adaptation, model-specific execution guidance
- File: concepts/context-compressor-architecture.md
  - Source: agent/context_compressor.py (30KB/696 lines)
  - Core content: automatic context compression, structured summary template (Goal/Progress/Decisions/Files/Next Steps), iterative updates, tool-output trimming, tool-call-pair integrity guarantee, failure cooldown
- index.md updated to 30 pages

## [2026-04-08] update | Last 2 wiki pages created (Model Tools + Gateway Session)
- File: concepts/model-tools-dispatch.md
  - Source: model_tools.py (22KB/577 lines, refactored from 2400 lines)
  - Core content: tool orchestration and dispatch, three async-bridging paths, dynamic schema adjustment (execute_code/browser_navigate), parameter-type coercion, agent-level tool interception, three-layer tool-discovery mechanism
- File: concepts/gateway-session-management.md
  - Source: gateway/session.py (41KB/1081 lines)
  - Core content: multi-platform session management, SessionSource unified abstraction, SessionKey construction rules, PII redaction (Discord exception), dynamic system-prompt injection, dual-storage strategy (SQLite+JSON), atomic save, session-reset strategy
- index.md updated to 32 pages

## [2026-04-08] update | Multi-Agent system wiki page created
- File: concepts/multi-agent-architecture.md
- Source: tools/delegate_tool.py (40KB/978 lines), batch_runner.py (54KB/1285 lines), tools/send_message_tool.py (39KB/952 lines)
- Core content: hierarchical subagent delegation (single-task/parallel up to 3), security sandbox (5 categories of forbidden tools + depth limit), credential inheritance and pool sharing, ACP heterogeneous-agent orchestration, batch-processing engine, cross-platform message delivery
- index.md updated to 35 pages
## [2026-04-08] update | Three wiki pages created (Prompt Caching + Smart Model Routing + Hook System)
- File: concepts/prompt-caching-optimization.md (updated)
  - Source: agent/prompt_caching.py (2KB/72 lines)
  - Core content: Anthropic system_and_3 caching strategy, 4-breakpoint rolling window, pure-function design
- File: concepts/smart-model-routing.md
  - Source: agent/model_metadata.py (36KB/941 lines), agent/models_dev.py (25KB/781 lines), hermes_cli/model_switch.py (32KB/927 lines)
  - Core content: 10-level context-length resolution chain, models.dev 4000+ model database, local-server auto-detection (4 kinds), alias system, token estimation
- File: concepts/hook-system-architecture.md
  - Source: gateway/hooks.py (170 lines), hermes_cli/plugins.py (609 lines)
  - Core content: Gateway Hooks event-driven (8 event types + wildcard), Plugin System three-level sources (user/project/pip), PluginContext API (tool registration/message injection/CLI commands/hooks), cache-friendly context injection
- index.md updated to 37 pages

## [2026-05-21] update | Synced hermes-agent v0.12.0 / v0.13.0 / v0.14.0 (~2700-commit increment)
- Comparison baseline: previously tracked v2026.4.23 (v0.11.0), latest main reaching v2026.5.16 (v0.14.0) + 5 days of patches
- Created 3 changelogs (split by release, all referenced file:line cross-checked against source):
  - **changelog/2026-04-30-update.md** — v0.12.0 Curator Release (1096 commits)
    - Verification: agent/curator.py (1781 lines), hermes_cli/curator.py (598 lines), tools/lazy_deps.py, plugins/platforms/teams, gateway/platforms/yuanbao*.py, agent/lmstudio_reasoning.py, tools/environments/vercel_sandbox.py (654 lines)
  - **changelog/2026-05-07-update.md** — v0.13.0 Tenacity Release (864 commits, 13 P0/36 P1 closures)
    - Verification: hermes_cli/kanban.py (2677 lines) + kanban_db.py (6286 lines), tools/kanban_tools.py:547-580, hermes_cli/goals.py (762 lines), agent/system_prompt.py:34,120 KANBAN_GUIDANCE, providers/base.py:39 ProviderProfile ABC, plugins/model-providers/, plugins/platforms/google_chat/, tools/checkpoint_manager.py:340-362 v2 layout, gateway/run.py:3543,3565 auto-resume, tools/cronjob_tools.py:322-372 no_agent mode, hermes_cli/config.py:4439,4482 redaction ON, gateway/platforms/discord.py:508 dm_role_auth_guild
  - **changelog/2026-05-16-update.md** — v0.14.0 Foundation Release (808 commits, 12 P0/50 P1 closures)
    - Verification: pyproject.toml:6 hermes-agent PyPI, tools/lazy_deps.py (613 lines), hermes_cli/auth.py:201 SuperGrok OAuth, agent/model_metadata.py:217 grok-4.3 1M, hermes_cli/proxy/, tools/x_search_tool.py, tools/microsoft_graph_*.py, plugins/platforms/{teams,line,simplex}, agent/lsp/ (11 modules), tools/clarify_gateway.py, gateway/platforms/discord.py:3683 history backfill
- Updated 14 core concept pages (sorted by impact):
  - messaging-gateway-architecture: 22 platforms (+Teams/Google Chat/LINE/SimpleX), allowlist for all platforms, Discord guild-scoped, WhatsApp dm_policy, [[as_document]], clarify button
  - multi-agent-architecture: added the 4th/5th mechanisms — persistent Kanban + /goal Ralph loop; /handoff/steer/queue control plane
  - skills-system-architecture: Curator promoted to a background agent (12 subcommands) + bump_use multi-callpath + consolidated vs pruned classification
  - smart-model-routing: GMI/Azure Foundry/LM Studio/Tencent Tokenhub/MiniMax OAuth (v0.12) + xAI SuperGrok OAuth/grok-4.3 1M/NovitaAI/Codex app-server/Qwen Cloud rename (v0.14) + hermes proxy + Pareto min_coding_score
  - prompt-caching-optimization: prompt_caching.cache_ttl config, cross-session 1h Claude prefix cache
  - security-defense-system: v0.13 8 P0 closures + v0.14 sudo brute-force/dangerous-command bypass/tool error sanitization
  - web-tools-architecture: SearXNG, Brave free, DDGS, backend split by capability, x_search, video_analyze, vision_analyze pixel passthrough, video_generate pluggable
  - browser-tool-architecture: 180x CDP persistent WebSocket, cloud-metadata SSRF hard reject
  - voice-mode-architecture: TTS provider registry + Piper local, xAI Custom Voices voice cloning
  - mcp-and-plugins: MCP SSE transport + OAuth forwarding, transform_llm_output hook, ctx.llm + tool_override
  - cron-scheduling: no_agent watchdog mode, prompt-injection scan
  - interrupt-and-fault-tolerance: Checkpoints v2 (1638 lines, max_snapshots pruning, disk guardrails), gateway auto-resume
  - cli-architecture: hermes -z / proxy / acp / curator{archive,prune,list-archived} / kanban subcommands, /goal /subgoal /handoff /steer /queue /reload /reload-skills /mouse slashes, PyPI + Windows beta + OSC8 + 16-locale i18n
  - terminal-backends: lazy-install Modal/Daytona/Vercel SDK
  - code-execution-sandbox: Delta lint (v0.13) → LSP semantic diagnostics (v0.14, agent/lsp/ 11 modules) → file-mutation footer three-layer post-write validation
  - provider-transport-architecture: ProviderProfile ABC + plugins/model-providers/ 20+ providers pluginized
  - auxiliary-client-architecture: auxiliary.curator unified config, auxiliary.prompt_caching.cache_ttl
- README.md: badge upgraded to v2026.5.16, changelog index 5→8, tracked version v2026.4.23→v2026.5.16, last-updated date 2026-04-29→2026-05-21
- Verification baseline: /tmp/hermes-agent clone at 2026-05-21 (HEAD 0ce12a9), git tags v2026.5.16 / v2026.5.7 / v2026.4.30 three release notes fully cross-checked

## [2026-05-23] update | Merged 21 daily-sync branches + cleaned up duplicate naming

Merged all claude/kind-gates-* scheduled-task branches into master (2026-05-02 ~ 2026-05-22, 21 daily syncs total):
- Strategy: `git merge --no-ff -X theirs` (newer branch wins, aligning with hermes-agent's latest source)
- Kept 21 merge commits, each corresponding to one daily snapshot

Cleaned up duplicate naming (one concept with multiple filenames → keep the latest version):
- Ralph Loop: 6 variants → `goal-and-ralph-loop.md` (deleted persistent-goals-ralph-loop / persistent-goals / goals-and-ralph-loop / goal-loop-architecture / goal-loop-and-steering)
- Kanban: 8 variants → `kanban-multi-agent-board.md` (deleted kanban-multi-profile-board / kanban-collaboration-board / kanban-multi-agent / kanban-architecture / kanban-system / kanban-orchestration / multi-agent-kanban)
- i18n: 2 variants → `i18n-and-locales.md` (deleted i18n-localization)
- Provider plugin: 2 variants → `provider-plugin-system.md` (deleted provider-profile-plugins)

New pages (from scheduled tasks, source-verified as still valid):
- tool-loop-guardrails (v0.12.0)
- checkpoints-architecture (v0.13.0)
- lsp-integration (v0.14.0)
- i18n-and-locales (v0.13.0)
- provider-plugin-system (v0.13/v0.14)
- hermes-proxy (v0.14)
- kanban-multi-agent-board (v0.13+)
- goal-and-ralph-loop (v0.13/v0.14)

Final state: 45 concept pages + 2 entity pages + 26 changelogs, tracking hermes-agent v0.14.0

## [2026-05-24] update | Synced hermes-agent/master HEAD `186bf25` (84-commit daily delta)

- Comparison baseline: wiki master HEAD `4a950eb` (2026-05-23 sync at `874c2b1`), hermes-agent/master HEAD `186bf25` (2026-05-24 04:33 -0700)
- Span ~24 hours, **84 commits** (45 fix / 9 feat / 12 test / 5 docs / 5 chore / 3 refactor / 5 security), version still v0.14.0; verification baseline `/tmp/hermes-agent` clone @ `186bf25`
- **Created changelog/2026-05-24-update.md** (11 chapters + file matrix), all file:line references landed via grep / Read
  - Security Wave 2 (17 commits concentrated at 04:24–04:54 -0700) —— Webhook fail-closed + Svix + 403, Dashboard WebSocket forced loopback, Docker dashboard default loopback, Feishu/QQBot/Discord/DingTalk/MSGraph approval-authorization chain, API server placeholder secret, `response_store.db` + `webhook_subscriptions.json` 0o600, CodeQL log minimization
  - ntfy 23rd platform (3-commit chain: feat → refactored into a plugin → robustness hardening)
  - Plugin `register_auxiliary_task()` new hook API
  - cross-Profile file-write soft guardrail (`agent/file_safety.classify_cross_profile_target` + three-layer wiring)
  - Streaming completion-visibility 3-in-a-row (guardrail halt pushed to stream / `response_transformed` edited in-place / partial-stream `finish_reason=length`)
  - Kanban `promote` subcommand (including `--ids` bulk) + `promoted_manual` event type
  - Skills AST deep diagnostics (`audit --deep` / `inspect`) —— diagnostic hints don't affect the install gate
  - Bitwarden EU + self-hosted server URL support
  - `config.yaml model.provider` single source of truth (removed the `HERMES_INFERENCE_PROVIDER` env override)
  - platform/tooling fix cluster (WeCom flush race / WeCom-callback token refresh / DingTalk finalize streaming / Telegram group slash / TUI viewport resize / Windows taskkill /T /F / browser process-tree termination / mcp stdio ImportError / `.env` null-byte / Qwen refresh / TUI slash dropdown / TTS indicator / tool failure suffix / todo fraction / `tool_progress` decoupled from verbose)
- **Updated 12 concept pages**:
  - security-defense-system — appended "v0.14 incremental security wave 2" at the end, covering 17 security commits + cross-profile soft guardrail (citing `webhook.py:383-395, 690+ + feishu.py:3293-3306 + msgraph_webhook.py:133-145, 316 + web_server.py:3296-3305 + auth.py:553-560 + api_server.py:337-385 + qqbot/adapter.py + base.py:4-7 + file_safety.py:312-373`)
  - messaging-gateway-architecture — 22→23 platforms (ntfy plugin), added a 2026-05-24 platform-detail-fix cluster section
  - hook-system-architecture — added the `register_auxiliary_task` API reference at the top; v2026.5.x section appended detailed description (`hermes_cli/plugins.py:703-784`)
  - auxiliary-client-architecture — added a "Plugin registers a new auxiliary task slot" subsection (including the `gateway/run.py:780-820` bridging code)
  - kanban-multi-agent-board — added a 2026-05-23 update note at the top; CLI table added the `promote` subcommand (including `--ids` / `--force` / `--dry-run` / `--json`)
  - skills-system-architecture — added an AST deep-diagnostics section at the end (`tools/skills_ast_audit.py:84` + separation-of-responsibilities note with Skills Guard)
  - cli-architecture — tool-call preview section added concrete failure errors + todo fraction; new table `hermes kanban promote` / `hermes skills audit --deep`; added a "Security/UX tweaks" section
  - terminal-backends — added the `background=true` silent hint + Windows `taskkill /T /F` section
  - interrupt-and-fault-tolerance — added the "Streaming completion-visibility 3-in-a-row" section (guardrail halt + response_transformed chain + partial-stream finish_reason)
  - mcp-and-plugins — added the v0.14.0 stdio SDK ImportError fix after the v0.13.0 table
  - context-compressor-architecture — added an ABC compliance-fix section (`total_tokens` / `api_mode` / 31 logger switches)
  - smart-model-routing — added the `config.yaml model.provider` single-source-of-truth section
  - agent-loop-and-prompt-assembly — added 3 sections: cross-Profile soft guardrail / Plugin `transform_llm_output` streaming anti-conflict / Background reviewer allowed to edit pinned
- **README.md / index.md / log.md**: tracking HEAD `874c2b1` → `186bf25`, last-updated 2026-05-23 → 2026-05-24, changelog 27 → 28
- Verification strategy: every conclusion has at least one grep / Read hit in `/tmp/hermes-agent`; every file:line references the current source's actual line number; functional descriptions cross-checked against the corresponding PR title + commit body + actual hunk

## [2026-05-23] update | Synced hermes-agent/master HEAD `874c2b1` (49-commit daily delta)

- Comparison baseline: wiki master HEAD `2c31589` (2026-05-22 evening sync), hermes-agent/master HEAD `874c2b1` (2026-05-23 13:31 -0500)
- Span ~24 hours, 49 commits, version still v0.14.0 (no minor crossed); verification baseline `/tmp/hermes-agent` clone @ `874c2b1`
- **Created changelog/2026-05-23-update.md** (10 chapters by topic + file matrix), all file:line cross-checked via grep / Read
  - Nous Portal as a first-class citizen (PR #30860, b4cf5b6)
  - Kanban DB poison resistance (#30858 + #30862 + #30949 + #30952)
  - Memory.md/USER.md external-drift protection (#30877 / #26045)
  - approval "silence ≠ consent" contract (#30879 / #24912)
  - TLS FD reclamation three-layer defense (#29507)
  - GHSA-5qr3-c538-wm9j second-round Plugin RCE (#29156)
  - Gateway/Provider/platform-detail fix cluster (webhook INSECURE_NO_AUTH, telegram in-place edit, whatsapp JID/LID, qqbot intent+op7/9+SILK, opencode-go reasoning, xAI OAuth WKE)
  - TUI 3-in-a-row (composer burst / lifecycle log / late thinking deltas)
  - Skills guard `--force` wording correction
- **Updated 6 concept pages**:
  - cli-architecture.md — added a `hermes setup --portal` + `hermes portal` three-subcommand section + subcommand table + file index; citing `portal_cli.py:39-181` + `setup.py:3063-3173` + `main.py:11877-11880`
  - kanban-multi-agent-board.md — added two sections "DB poison resistance" + "Scratch workspace visibility"; citing `kanban_db.py:1010-1132` (`KanbanDbCorruptError` + `_guard_existing_db_is_healthy`) + `:1029-1074` backup hardening + `:3109-3181` scratch tip
  - memory-system-architecture.md — inserted an "external-drift protection" subsection before security scanning; citing `memory_tool.py:482-530 _detect_external_drift` dual-signal + `:108-130 _drift_error` + three mutator rejection paths
  - security-defense-system.md — appended "v0.14 incremental security wave (2026-05-23)" 4 subsections at the end (silence contract / Plugin RCE double safeguard / webhook dynamic routing INSECURE_NO_AUTH / skills_guard wording); citing `approval.py:1301-1330` + `web_server.py:4050,4547` + `webhook.py:329-339`
  - interrupt-and-fault-tolerance.md — added the "TLS FD reclamation-race three-layer defense" section; citing `agent_runtime_helpers.py` shutdown-only + `chat_completion_helpers.py:97-141,1312-1345` thread-aware close
  - messaging-gateway-architecture.md — Telegram section added `send_or_update_status` in-place edit; WhatsApp section added JID/LID alias; QQBot section added intent/op7-9/SILK fix cluster
  - provider-plugin-system.md — added an OpenCode Go reasoning-controls subsection
- **README.md / index.md** badge & changelog index: 26 → 27 changelogs, "last updated" 2026-05-22 → 2026-05-23, tracking HEAD marked as `874c2b1`
- Verification strategy: every conclusion has at least one grep / Read source hit; functional descriptions cross-checked against the corresponding PR title + commit body + actual hunk content

## [2026-05-25] ingest | Multi-day sync hermes-agent 175 commits (`186bf25` → `b62af47`)
- Input: `git clone NousResearch/hermes-agent` @ `b62af47` (`2026-05-25 19:30 -0700`, msg "drop stale line-number reference in PRIORITY path comment")
- Range: 175 new commits since wiki HEAD `9ea95c0` = hermes `186bf25` (90 `fix`, 22 `test`, 19 `chore`, 18 `feat`, 9 `docs`, 3 `ci`, 1 `perf`, 1 `refactor`, 1 `harden`), spanning 2026-05-23 ~ 2026-05-25 three days, of which 79 commits concentrated on 05-25
- Added 1 changelog page:
  - changelog/2026-05-25-update.md (~350 lines) —— Topics: **Docker s6-overlay PID 1 BREAKING + containerized runtime supervision**, **security wave 3** (25 commits: symlink/`.env`/`/proc/*`/YOLO frozen/GHSA-rhgp-j443-p4rf second-round compliance/credential persistence ×7), **`hermes security audit` OSV.dev one-shot supply-chain scan** (feat), **CLI cold-start -63%** (Bitwarden disk L2 cache), **`register_tts_provider()` / `register_transcription_provider()` plugin hook** (feat ×2), **`openai-api` new Provider** (`/v1/models` direct pull + gpt-5.5-pro), **CredentialPool weekly-quota rotation correctness** (fix), **Gateway in-flight subagent busy-mode interrupt resistance** (PR #30170), **Mattermost migrated to bundled plugin**, **MCP OAuth headless paste-back 3-in-a-row**, **Codex Responses-API TTFB watchdog + context-token estimation fix**, **mid-tool-call partial-stream-stub via `finish_reason=length` resume**, **Auxiliary unified main-model fallback** (PR #31845), **Nous OAuth 401 actionable guidance**, **`/resume` numbered selection + recap tuning keys**, **`/q` reassigned to `/queue`**
- Source verified to exist:
  - `hermes_cli/security_audit.py` 576 lines (`OSV_BATCH_URL` line 35, severity ord, Component dataclass)
  - `hermes_cli/security_advisories.py` 451 lines
  - `agent/tts_registry.py` 133 lines (`_BUILTIN_NAMES` = `{edge,elevenlabs,openai,minimax,xai,mistral,gemini,neutts,kittentts,piper}` line 48)
  - `agent/transcription_registry.py` 122 lines (`_BUILTIN_NAMES` = `{local,local_command,groq,openai,mistral,xai}` line 40)
  - `hermes_cli/service_manager.py` 886 lines (`ServiceManager(Protocol)` line 54, `S6ServiceManager` line 536, `_seed_supervise_skeleton` line 351-440 resolving non-privileged EACCES)
  - `hermes_cli/container_boot.py` 218 lines
  - `plugins/platforms/mattermost/adapter.py` 1192 lines (plugin.yaml + `register(ctx)` + 5-hook model)
  - `tools/approval.py:29 _YOLO_MODE_FROZEN: bool = is_truthy_value(os.getenv("HERMES_YOLO_MODE", ""))` (evaluated once at module import, gates @ line 948 + 1089)
  - `tools/tts_tool.py:339 BUILTIN_TTS_PROVIDERS` (mirrors the registry)
  - `tools/transcription_tools.py:226 BUILTIN_STT_PROVIDERS`
  - `hermes_cli/providers.py:63 "openai-api": HermesOverlay(...)` + `hermes_cli/models.py:202,943,2245`
  - `hermes_cli/main.py:6212-6215 cmd_security_audit` registration
  - `hermes_cli/plugins.py:645,683,785` PluginContext API (`register_tts_provider` / `register_transcription_provider` / `register_auxiliary_task`)
  - `hermes_cli/config.py:1026 "resume_skip_tool_only": True`
  - `docker/main-wrapper.sh` 30 lines + `docker/stage2-hook.sh` 142 lines + `docker/s6-rc.d/{main-hermes,dashboard,user}/`
- Key commits sampled and cross-checked with `git show <sha> --stat` + `head -50`: `e0e9c895d` (s6 BREAKING) / `2afefc501` (per-profile s6) / `7ab167736` (security audit, 943-line addition) / `0219b0408` (perf -63%) / `4117fc364` (cred-pool weekly quota, 4 files 189+/50-) / `99d62f6ba` (subagent interrupt protection) / `af973e407` (mattermost plugin, 1244 NEW) / `4cb3eb03c` (YOLO frozen) / `3ab7e2aa9` (GHSA filter) / `dbe5d8497` (universal main-model fallback) / `ac5359a3f` (partial-stream length) / `2d422720b` + `8601c4d44` (Codex Responses-API)
- Test increment ~+2200 lines (security_audit 299 / container_boot 235 / profiles_s6_hooks 190 / container_restart 168 / gateway_s6_dispatch 117 / yolo+approval ~120 / Codex ~200 / others)
- **README.md / index.md** badge & changelog index: 28 → 29 changelogs, "last updated" 2026-05-24 → 2026-05-25, tracking HEAD marked `186bf25` → `b62af47`
- Verification strategy: every conclusion has at least one `grep -n` / `Read` source hit; functional descriptions cross-checked against the corresponding PR title + commit body + actual hunk content


## [2026-05-26] ingest | Multi-day sync hermes-agent 37 commits (`b62af47` → `556bf7c5c`)
- Input: `git clone NousResearch/hermes-agent` @ `556bf7c5c` (`2026-05-26 23:23 -0700`, msg "test(cron): guard schedule-required description text on CRONJOB_SCHEMA")
- Range: 37 new commits since wiki HEAD `c112148` = hermes `b62af47` (18 `fix`, 7 `feat`, 6 `chore`, 4 `test`, 1 `refactor`, 1 `harden`), version still v0.14.0; verification baseline `/home/user/hermes-agent` clone @ `556bf7c5c`
- Added 1 changelog page:
  - changelog/2026-05-26-update.md (~19 chapters + file matrix) —— Topics: **Promptware defense — shared threat-pattern library 252 lines + Memory load-time scan + `<untrusted_tool_result>` tool-result delimiter** (feat #32269), **Nous-approved MCP catalog + interactive picker** (feat #30870, `optional-mcps/{n8n,linear}` + `hermes_cli/mcp_catalog.py` 776 lines + `mcp_picker.py` 322 lines + `mcp_config.py` 803 lines), **Skills Hub health check + freshness badge + 4h watchdog cron** (feat #32345), **3 new optional skills** (`web-pentest` #32265 / `openhands` #477 / `code-wiki` #486), **Patch tool 3-in-a-row** (indentation preservation + CRLF preservation + per-file failure escalation, feat #507/#32273), **Cron scanner two-tier split** (strict user prompt + loose skill assembled, fix #32339), **Skill install rejects symlinks** (fix), **Dashboard plugin-resource suffix-allowlist + subprocess-affecting env-variable denylist** (fix #32277), **Markdown link scheme tightened + WeCom callback defusedxml** (harden), **AGENTS.md loaded only within the working directory** (fix), **Telegram DM topic delivery 6-in-a-row** (direct routing / anchor requirement / auto-create / refresh expired thread / simplified refresh / `reply_to_mode=off` exemption), **Anthropic API-key path skips OAuth autodiscovery** (fix), **external secrets applied only once per HERMES_HOME per process** (fix #32271), **Gateway `/model --global` scalar→dict coerce** (fix #32272), **Agent outer-loop ERROR + traceback** (fix #32264), **Cron schedule required in create mode** (fix #32427), **qwen3.6-plus → qwen3.7-max** sync / removed grok-4-1-fast, **TTS double `[pause]` fix** (fix #29417), **CLI fallback paste collapse** (fix #32447), **Telegram table row-group spacing tightened** (fix)
- Source verified to exist:
  - `tools/threat_patterns.py` 252 lines (`_PATTERNS` line 49-115, `INVISIBLE_CHARS` line 116-137, `scan_for_threats` line 188-225, `first_threat_message` line 228-244, 3 scopes all/context/strict)
  - `tools/memory_tool.py:133-208` (`load_from_disk` + `_sanitize_entries_for_snapshot` replacing `[BLOCKED: ...]` in the frozen snapshot; live state keeps the original text)
  - `agent/tool_dispatch_helpers.py:320-396` (`make_tool_result_message` line 320, `_UNTRUSTED_TOOL_NAMES = {"web_extract", "web_search"}` line 354, `_UNTRUSTED_TOOL_PREFIXES = ("browser_", "mcp_")` line 358-361, `_UNTRUSTED_WRAP_MIN_CHARS = 32` line 363, `_maybe_wrap_untrusted` line 371-396)
  - `hermes_cli/mcp_catalog.py` 776 lines (`_parse_manifest` line 151, `install_entry` line 670, `uninstall_entry` line 755)
  - `hermes_cli/mcp_picker.py` 322 lines (`_Row` line 55, `run_picker` line 274, `_handle_row` line 160-228)
  - `hermes_cli/mcp_config.py` 803 lines
  - `hermes_cli/main.py:13023-13046` (mcp picker / catalog / install subcommand registration)
  - `optional-mcps/n8n/manifest.yaml`, `optional-mcps/linear/manifest.yaml` (manifest_version: 1, stdio+api_key+git-bootstrap / http+native OAuth)
  - `scripts/build_skills_index.py:330-348` (`EXPECTED_FLOORS` + `MIN_TOTAL=1500` + sys.exit(2))
  - `.github/workflows/skills-index-freshness.yml` 149 lines (cron every 4h)
  - `tools/skills_hub.py:3046-3058` (`install_from_quarantine` rglob + `_is_path_redirect` rejecting symlinks)
  - `optional-skills/security/web-pentest/SKILL.md`, `optional-skills/autonomous-ai-agents/openhands/SKILL.md`, `optional-skills/software-development/code-wiki/SKILL.md` + 4 templates (templates/README.md / architecture.md / getting-started.md / module.md)
  - `tools/fuzzy_match.py:185-258 _reindent_replacement` + line 274 non-exact-only call
  - `tools/file_operations.py:77-103, 741-760, 1047, 1167` (`_detect_line_ending` + 4096-byte probe + write/patch CRLF normalize)
  - `tools/file_tools.py:257-292, 1080-1095` (`_patch_failure_tracker` + failure #3+ escalation hint)
  - `tools/cronjob_tools.py:186-227` (`_scan_cron_prompt` strict + `_scan_cron_skill_assembled` loose) + `cron/scheduler.py:1170-1191` (routing by `has_skills`)
  - `hermes_cli/web_server.py:4546-4612` (`/dashboard-plugins/<name>/<path>` allows only 17 suffixes → 404)
  - `hermes_cli/config.py:117-152` (`_ENV_VAR_NAME_DENYLIST` frozenset of 37 entries + `_reject_denylisted_env_var`)
  - `gateway/platforms/wecom_callback.py:20-24` (defusedxml.ElementTree + `DEFUSEDXML_AVAILABLE` flag)
  - `web/src/components/Markdown.tsx:324-345` (link scheme allowlist http(s)/mailto)
  - `agent/subdirectory_hints.py:49-57, 169-220` (`is_relative_to(working_dir)` enforcement + `_is_ancestor_or_same` fallback)
  - `gateway/delivery.py` (`_looks_like_telegram_private_chat_id` + DM topic direct-delivery branch)
  - `hermes_cli/env_loader.py:32-40 _APPLIED_HOMES` (per-HERMES_HOME dedup set)
- Key commits sampled and cross-checked with `git show <sha> --stat` + `--format=full`: `0dee92df2` (promptware defense three modules) / `8b69ec03a` (MCP catalog 1901-line addition) / `d8703e27f` (skills-hub health workflow 149 lines) / `cea87d913` (catalog source full display) / `5671461c0` / `386f245d9` / `263e008d6` (three new skills) / `6bd0be30b` (patch 3-in-a-row) / `ccd899318` (cron scanner two-tier) / `c26af4681` (skill symlink reject) / `30928f945` (dashboard allowlist + env denylist) / `5744b1757` + `31c8d5ff5` (markdown scheme + WeCom defusedxml + extras) / `f4953bc64` (subdir hints scope) / `415be5539` + 5 follow-ups (Telegram DM topic) / `e3236e99a` (Anthropic API-key skip OAuth) / `de76f4dbc` (external secrets once) / `2c6bbaf35` (gateway /model scalar coerce) / `c2aa23532` (outer-loop logger) / `51013268c` + `556bf7c5c` (cron schedule required) / `ccd3d04fc` + `bbc8f2f96` (model swap/drop) / `1d73d5fac` + `5caeb65a0` (TTS [pause]) / `2517917de` (CLI paste collapse) / `9d10c45e3` (Telegram table row-group)
- Updated 9 concept / docs pages:
  - security-defense-system.md — added a major section "v0.14 increment — 2026-05-26 Promptware defense + Posture-hardening cluster", covering the shared threat-pattern library + Memory load-time scan + `<untrusted_tool_result>` tool-result delimiter + symlink rejection + Dashboard suffix-allowlist + env denylist + Markdown scheme + WeCom defusedxml + AGENTS.md scope + Anthropic API-key skip OAuth + Cron scanner two-tier split (citing `threat_patterns.py:49-115` + `memory_tool.py:174-208` + `tool_dispatch_helpers.py:320-396` + `skills_hub.py:3046-3058` + `web_server.py:4546-4612` + `config.py:117-152` + `wecom_callback.py:20-24` + `subdirectory_hints.py:49-57,169-220`); frontmatter sources / updated synced
  - memory-system-architecture.md — "security scanning" section upgraded to "double-layer + Load-Time Snapshot sanitization", added Layer A / Layer B dichotomy + BLOCKED placeholder + live-state dual-track principle + prefix-cache invariant + threat-model poison sources + scope strict set examples
  - prompt-builder-architecture.md — "context-file injection defense" section migrated to the shared `tools/threat_patterns.py`, added a scope three-way table + pattern philosophy + 17 invisible-unicode codepoints
  - mcp-and-plugins.md — new major section "Nous-Approved MCP Catalog", covering the three CLI entries + manifest schema + two in-repo reference entries + design principles + three-module split table
  - skills-system-architecture.md — new "Skills Hub health monitoring" section (`EXPECTED_FLOORS` + watchdog cron) + "Skill Install rejects symlinks" section + "new Optional Skills" table (web-pentest / openhands / code-wiki)
  - cron-scheduling.md — "prompt-injection scanner two-tier split" section upgraded (strict vs loose table + scheduler.py:1170 routing) + "Cron Schedule required — Schema description made explicit" section
  - messaging-gateway-architecture.md — "Telegram DM Topic delivery 6-in-a-row" section + "Telegram table row-group spacing tightened" + "WeCom Callback defusedxml + Lazy Dep" section; frontmatter sources added `gateway/delivery.py` + `wecom_callback.py`
  - agent-loop-and-prompt-assembly.md — "high-risk tool-result `<untrusted_tool_result>` wrapping" section (high-risk toolset + wrap format + 5 wrapping strategies + design trade-offs) + "Agent Outer-Loop exception logging" section
  - fuzzy-matching-engine.md — major section "2026-05-26 Patch tool 3-in-a-row enhancement" (indentation-preservation algorithm + CRLF preservation + per-file failure escalation + test increment)
- README.md / index.md badge & changelog index: 29 → 30 changelogs, "last updated" 2026-05-25 → 2026-05-26, tracking HEAD marked `b62af47` → `556bf7c5c` (badge uses short hash `556bf7c`)
- Verification strategy: every conclusion has at least one `grep -n` / `Read` hit in the `/home/user/hermes-agent` clone; every file:line references the current source's actual line number; functional descriptions cross-checked against the corresponding PR title + commit body + actual hunk content


## [2026-05-27] ingest | Multi-day sync hermes-agent 645 commits (`556bf7c5c` → `963d22c`)
- Input: `git clone NousResearch/hermes-agent` @ `963d22c` (`2026-05-27 13:55 -0700`, msg "test(install): harden uv-python-path regression test against future drift"), hermes remote default branch renamed `master` → `main`
- Range: 645 new commits since wiki HEAD `e4d2175` = hermes `556bf7c5c` (312 fix, 79 feat, 78 chore, 42 test, 27 docs, 19 refactor, 11 infographic, 10 perf, 7 ci, 3 security), several long-lived feature branches merged together; version still v0.14.0; verification baseline `/tmp/hermes-agent` clone @ `963d22c`
- Added 1 changelog page:
  - changelog/2026-05-27-update.md (~19 chapters + file matrix) —— Topics: **Dashboard OAuth authentication gate Phase 0-7 landed end to end** (`hermes_cli/dashboard_auth/` 10 files 1868 lines + Nous Portal Provider 582 lines + WS 30s single-use ticket), **Honcho AI-native cross-session user-modeling MemoryProvider** (5 files 5158 lines + identity-mapping single/multi/hybrid wizard), **Krea image-generation Provider plugin** (548 lines, Krea 2 Medium/Large), **security-guidance plugin** (25 dangerous-pattern Apache-2.0 fork #33131), **TUI Session Orchestrator** (in-TUI multi-session same-screen 635 lines), **API Server 3-in-a-row** (Session CRUD + GET /v1/skills + /v1/toolsets #33016), **Windows native support finalized v0.14 beta** (UTF-8 stdio shim / Scheduled Task / install.ps1 hardening / 79+63 skill platforms), **Docker wave** (Node 22 LTS multi-stage + chown chain + s6 env translation), **Codex Responses-API 14 fixes** (drop responses.stream() helper + null/large/encrypted_content recovery), **xAI model-retirement migration toolchain** (hermes migrate xai + ruamel round-trip), **xAI Web Search provider plugin** (8th web provider), **Telegram 19 fixes** (in-place edit + DM topic + heartbeat in-place + 2GB skip-STT + ignore_root_dm), **performance wave** (agent-loop -47% via load_config_readonly + terminal poll -195ms + cold start -19s), **Bitwarden EU + self-hosted server URL #31378**, **BrowseShSource 8th skill catalog** (Browserbase 200+ sites), **hermes update --branch + post-pull syntax-validate auto-rollback #28669/#26172**, **Nix #messaging / #full package variants #33108**
- Added 1 concept page:
  - concepts/dashboard-auth-oauth-gate.md (~280 lines) —— Full new architecture page: DashboardAuthProvider ABC + Session/LoginStart dataclass + 3 exception-mapping categories, Registry process-level singleton, Middleware gate allowlist, cookie system (__Host-/__Secure-), WS single-use ticket, Nous Portal Provider protocol points, Phase 0-7 timeline, fail-closed and hardening, loopback vs gated comparison, test matrix; citing `hermes_cli/dashboard_auth/{base.py:65,middleware.py:32,routes.py,ws_tickets.py:30,cookies.py,login_page.py,prefix.py,audit.py,registry.py}` + `plugins/dashboard_auth/nous/__init__.py` + `hermes_cli/plugins.py:558`
- Updated 7 concept pages:
  - hook-system-architecture.md — added a "2026-05-27 new hooks" table at the top (`register_dashboard_auth_provider:558` + `standalone_sender_fn`), full table of the 8 PluginContext register_* (image_gen/dashboard_auth/video_gen/web_search/browser/tts/transcription/auxiliary_task); `register_auxiliary_task` line corrected from 703 to 825
  - memory-system-architecture.md — added a large block "2026-05-27 increment — Honcho Memory Provider full identity-mapping wave" at the top, covering the 5 honcho_* tools + config chain + identity-mapping three shapes + `pinUserPeer ↔ pinPeerName` alias chain + 6 honcho fix clusters + gateway integration; frontmatter sources / updated / tags synced
  - security-defense-system.md — appended the major section "v0.14 increment — 2026-05-27 Wave 4" at the end, covering Dashboard OAuth + security-guidance + credentials/Webhook/file-safety hardening cluster + v0.14 incremental info summary table (Wave 1-4 time-period classification); frontmatter sources added the dashboard_auth + security-guidance file paths
  - cli-architecture.md — added the major section "v0.14 increment — 2026-05-27", covering hermes migrate xai command + hermes update --branch + Dashboard OAuth config surface + TUI Session Orchestrator + Bitwarden EU + Nix package variants + API Server 3-in-a-row + performance tweak (load_config_readonly)
  - messaging-gateway-architecture.md — added the major section "2026-05-27 wave": Telegram 19-fix table + API Server CRUD + Signal/Google Chat/Slack minor fixes + voice-mode containerized audio bridge + SQLite NFS fallback; frontmatter sources added api_server.py
  - auxiliary-client-architecture.md — added the major section "v0.14 increment — Codex Responses API fix cluster (2026-05-27 wave)": 14-Codex-fix table + Provider fallback credential-pool isolation + switch_model failure rollback; `register_auxiliary_task` line corrected from 703 to 825
  - web-tools-architecture.md — provider table 7 → 8 adding the xAI Web Search row + Firecrawl integration-tag comment
  - skills-system-architecture.md — added the major section "BrowseShSource — 8th catalog source (2026-05-27 NEW)" + "Skills fix cluster (2026-05-27 NEW)" table (atomic lock / preserve packages / backfill provenance / nested install paths etc. 7 entries) + "7 Linux/macOS-only Skills gated on Windows" section
- Source verified to exist (key samples):
  - `hermes_cli/dashboard_auth/base.py:65 DashboardAuthProvider` + `:9 Session` + `:125 assert_protocol_compliance` (158 lines total)
  - `hermes_cli/dashboard_auth/middleware.py:32 _GATE_PUBLIC_PREFIXES` (207 lines total)
  - `hermes_cli/dashboard_auth/ws_tickets.py:27 TTL_SECONDS=30` + `:32 mint_ticket` + `:55 consume_ticket` (87 lines total)
  - `hermes_cli/dashboard_auth/registry.py:23 register_provider` + `:49 list_providers` (58 lines total)
  - `plugins/dashboard_auth/nous/__init__.py` (582 lines, RS256 + JWKS 5min cache + agent_dashboard:access scope + agent_instance_id claim validation)
  - `hermes_cli/plugins.py:558 register_dashboard_auth_provider` (explicit hook + ABC type validation + try/except degrading to warning so the host doesn't crash)
  - `plugins/memory/honcho/__init__.py:191 HonchoMemoryProvider` + `:33-188` 5 tool schemas (1327 lines)
  - `plugins/memory/honcho/client.py:495-505 pinUserPeer/pinPeerName` 4-key alias-chain resolution (840 lines)
  - `plugins/memory/honcho/cli.py:431 cmd_setup` + `:512-600` deployment-shape three-shape wizard (1650 lines)
  - `gateway/run.py:1791,15109-15121` honcho session managers + doctor surfacing
  - `plugins/image_gen/krea/__init__.py:50 _MODELS` + `:161 KreaImageGenProvider` + `:546-548 register(ctx)` (548 lines; Krea 2 Medium/Large)
  - `plugins/security-guidance/patterns.py:53 SECURITY_PATTERNS` (25 entries; 368 lines)
  - `plugins/security-guidance/__init__.py` (259 lines; transform_tool_result + pre_tool_call hook)
  - `ui-tui/src/components/activeSessionSwitcher.tsx` (635 lines)
  - `tui_gateway/server.py` +221 lines (TUI session orchestrator backend RPC)
  - `gateway/platforms/api_server.py` +476 lines (session controls + /v1/skills + /v1/toolsets)
  - `hermes_cli/config.py:4579 load_config_readonly` + `hermes_cli/timeouts.py:22,51` (agent-loop -47% performance fix)
  - `hermes_cli/xai_retirement.py` (253 lines, pure logic) + `hermes_cli/migrate.py:cmd_migrate_xai` + `hermes_cli/main.py:11265-11297 migrate_xai` subcommand registration
  - `plugins/web/xai/plugin.yaml` + `provider.py` (8th web provider)
  - `tools/skills_hub.py:2429 BrowseShSource(SkillSource)` (catalog https://browse.sh/api/skills + skillMdUrl CDN)
- Key commits sampled with `git show <sha> --stat`: `8773bbf` / `2dc6d03` / `c32b17f` / `848baeb` / `b69fce9` / `2fc4615` / `848baeb` / `c310419` / `4272977` / `b3dc539` (dashboard auth Phase 0-7); `2e3c662` / `0bac880` / `1a8e670` / `c03960d` / `eccbbe4` (honcho 15 sub-fixes); `9919caf` (Krea) / `249534e` (security-guidance) / `0a83247` (TUI orchestrator) / `f7527b0` (api_server session) / `25f43d3` (api_server /v1/skills #33016) / `cb38ce2` + `b6ca56f` + `e8955f2` (Codex fixes); `0ec052c` (cold start -19s) / `544c31b` (47% agent-loop perf) / `6bd4311` (terminal poll -195ms); `12842d3` + `9ff98da` + `6f3a020` (xAI migrate); `a0c0312` (xAI Web Search); `57145ca` (BrowseShSource); `bc3f1f4` (Bitwarden EU)
- README.md / index.md badge & changelog index: 30 → 31 changelogs, "last updated" 2026-05-26 → 2026-05-27, tracking HEAD marked `556bf7c5c` → `963d22c` (badge short hash `963d22c`), tracked remote branch changed from `master` to `main`, **concept pages 45 → 46** (added [[dashboard-auth-oauth-gate]])
- Verification strategy: every conclusion has at least one `grep -n` / `Read` hit in the `/tmp/hermes-agent` clone @ `963d22c`; every file:line references the current source's actual line number; functional descriptions cross-checked against the corresponding PR title + commit body + actual hunk content; at the 645-commit scale, focus on verifying the 19 feat + 3 security + 11 perf upstream PRs
</content>
