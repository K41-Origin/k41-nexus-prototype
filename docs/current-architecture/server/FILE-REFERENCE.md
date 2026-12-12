# Server File Reference

**Status:** STATIC INVENTORY RECONCILED — 135 tracked files under `server/`  
**Baseline:** `f1af3e0c36573e4317143969cf43dde642877ba6`  
**Counts:** 74 files in `server/src/`; 57 files in `server/__tests__/` (including 1 fixture and 1 setup); 4 root support/config files.

This reference covers every tracked blob in the server subtree at the baseline. All 74 runtime source files were fetched and reviewed; all 57 test/support files were fetched and their suites/cases inventoried; all 4 root support/config files were reviewed. Responsibilities are summarized from source, imports, comments and inspected call paths. Test descriptions identify their apparent scope; they do **not** assert that tests were executed or passed. See [Deep Audit Findings](DEEP-AUDIT.md) for architectural findings and remaining verification.

## Runtime source — `server/src/` (74 files)

### Agent state and lifecycle

| File | Responsibility and relationship |
|---|---|
| `agentRuntime.ts` | Shared lifecycle coordinator used by VS Code and standalone. Wires hook handler, scanners, timers, dismissal tracker, subagent watch, team/background callbacks, restoration and cleanup. |
| `agentState.ts` | Canonical `createAgentState()` initializer for runtime defaults across launch/adoption/restore paths. |
| `agentStateStore.ts` | In-memory agent Map owner; typed events, broadcast fan-out, StateAdapter persistence and optional diagnostic broadcast log. |
| `types.ts` | Server runtime `AgentState` and related mutable state shapes; richer than persisted/core agent contracts. |
| `agentPersistence.ts` | Converts runtime agents to/from core `PersistedAgent`; filters derived spawn children and supports legacy fields. |
| `agentMessages.ts` | Builds the canonical `agentCreated` wire message for both host surfaces. |
| `agentActivityResend.ts` | Replays current team/tool/status/context activity to a newly connected client in required order. |
| `agentDiagnostics.ts` | Builds filesystem/transcript diagnostics payloads for Debug View. |
| `backgroundSpawns.ts` | Tracks live async spawns, classifies teammate/subagent, persists spawn identity, parses completion/pause notices and judges paused fate. |
| `subagentWatch.ts` | Shadow AgentStateStore watches unnamed spawn transcripts and translates normal tool activity into existing subagent protocol messages. |
| `teamUtils.ts` | Pure lead/teammate relationship helpers, inline teammate checks and promoted-spawn detection. |
| `sessionRouter.ts` | Session-ID mapping, pending external sessions and short-lived buffer for hook events arriving before agent registration. |
| `hookEventHandler.ts` | Consumes provider-normalized AgentEvent, routes lifecycle/tool/permission/team events, invokes runtime callbacks and emits store broadcasts. |
| `transcriptParser.ts` | Parses JSONL records for tools, progress, usage, teams and spawn state; owns process-level active HookProvider and injected callbacks. |
| `timerManager.ts` | Waiting/permission heuristic timers and activity clearing; hook-delivered state suppresses selected fallbacks. |
| `dismissalTracker.ts` | Tracks temporary user dismissals, permanent /clear dismissals, seeded mtimes and pending clear files. |
| `pathKey.ts` | Canonical filesystem path keys and PathSet; case-folds on Windows to unify hook/scanner path identity. |
| `fileWatcher.ts` | JSONL polling, project/global/external scans, session adoption/reassignment, teammate/background discovery and watcher/timer orchestration. Large mixed-responsibility module. |
| `contextUsage.ts` | Extracts context tokens from transcripts, maps model windows, seeds from transcript tail and applies CLI-reported context. |

### HTTP, client protocol and host runtime

| File | Responsibility and relationship |
|---|---|
| `server.ts` | `PixelAgentsServer` lifecycle; embedded/standalone capability reuse, Fastify creation, legacy + multi-server discovery records and cleanup. |
| `httpServer.ts` | Fastify composition; health, hook, usage, office WebSocket and terminal routes; socket/store event bridge and logging redaction. |
| `clientMessageHandler.ts` | Central client command dispatcher and webviewReady state handshake; composes agents, settings, assets, profiles, directories, consent, conversations, usage and terminal launch. |
| `serverConfig.ts` | Server discovery/standalone access types, validation and compatibility predicates. |
| `serverToken.ts` | Reads/creates/rotates persisted standalone privilege token. |
| `wsAuth.ts` | Shared token, Origin, Host allowlist and standalone privilege predicates; token query redaction. |
| `cli.ts` | Standalone CLI parsing, startup composition, asset/provider/runtime/PTY initialization, consent/hook setup, scan start, URL output and signal shutdown. |
| `constants.ts` | Server timing, limits, persistence filenames, registry version, WebSocket close codes and PTY defaults; re-exports core constants. |

### Provider registry and consent

| File | Responsibility and relationship |
|---|---|
| `providers/index.ts` | Bundled provider registry; currently registers only Claude Code. |
| `providers/hook/consentGate.ts` | Provider-agnostic first-run consent ask policy and choice-to-action mapping. |
| `providers/hook/consentExecutor.ts` | Serialized per-process consent action executor; delegates host effects and persists answer state. |

### Claude Code provider

| File | Responsibility and relationship |
|---|---|
| `providers/hook/claude/claude.ts` | Claude HookProvider implementation: tool formatting, session paths, launch command, raw hook normalization, context windows and provider composition. |
| `providers/hook/claude/constants.ts` | Claude-specific hook names/events, context windows, subagent tools and settings mutation constants. |
| `providers/hook/claude/bundledScripts.ts` | Canonical installed script paths and copy/chmod of bundled scripts into user home. |
| `providers/hook/claude/claudeHookEntries.ts` | Constructs owned Claude hook entries and determines command/entry identity without touching disk. |
| `providers/hook/claude/commandIdentity.ts` | Parses first command token and checks whether it runs an owned absolute script path. |
| `providers/hook/claude/claudeHookInstaller.ts` | Installs/uninstalls Pixel Agents hook entries while preserving foreign entries and refusing malformed settings. |
| `providers/hook/claude/claudeSettingsFile.ts` | Shared guarded settings.json read-modify-write, one-time backup, file-mode preservation, atomic rename and concurrent-write retry. |
| `providers/hook/claude/consentCopy.ts` | User-facing consent disclosure text derived from installed event list. |
| `providers/hook/claude/sessionEnv.ts` | Identifies Claude session-specific environment markers that must not be inherited by nested launched sessions. |
| `providers/hook/claude/conversationTitle.ts` | Reads custom/AI/last-prompt title records from bounded transcript head/tail windows. |
| `providers/hook/claude/claudeTeamProvider.ts` | Claude-specific team metadata, sidecar and transcript discovery, spawn result and completion-notice parsing, team membership. |
| `providers/hook/claude/claudeUsageBridge.ts` | Normalizes Claude status-line rate-limit and context reports; composes status-line bridge installer. |
| `providers/hook/claude/statusLineBridge.ts` | Encodes/decodes the user's wrapped status-line command and recognizes owned status-line shapes. |
| `providers/hook/claude/statusLineInstaller.ts` | Installs/uninstalls/refreshes status-line wrapper through guarded settings mutation. |
| `providers/hook/claude/hooks/claude-hook.ts` | Bundled executable hook producer: reads stdin, discovers servers and POSTs hook payload to all live servers. |
| `providers/hook/claude/hooks/claude-statusline.ts` | Bundled status-line wrapper: runs user's command and sends minimized usage/context payload. |
| `providers/hook/claude/hooks/serverRegistry.ts` | Shared bundled-script discovery/validation of live server records and bounded local HTTP POST helper. |

### Persistence, directories, assets and user-facing data

| File | Responsibility and relationship |
|---|---|
| `configPersistence.ts` | Shared machine-wide config schema, defensive parsing, hooks consent/preferences, atomic config write. |
| `fileStateAdapter.ts` | Core StateAdapter implementation; namespace-specific settings and persisted agents/seats/card order. |
| `jsonFileWatcher.ts` | Atomic JSON writer and cross-process fs.watch + polling watcher with own-write suppression marks. |
| `layoutPersistence.ts` | Reads/writes layout, applies bundled revision reset and watches external changes. |
| `characterProfilesStore.ts` | Cached validated characters/wardrobe JSON under home directory. |
| `characterProfilesPersistence.ts` | Saves/watches profiles and wardrobe; handles client messages and palette/reference remapping. |
| `characterRemap.ts` | Remaps agent looks, saved seats, Directory defaults, recent roster and conversation looks after profile changes. |
| `cardOrder.ts` | Parses, filters and persists agent card order through StateAdapter. |
| `paletteAssigner.ts` | Server-authoritative palette/repeat selection using core chooser, profiles, external sprite count and Directory reservations. |
| `recentCharacters.ts` | Machine-wide most-recently-used character roster. |
| `directories.ts` | Merges host/user directories, validates paths, persists CRUD and dispatches Directory messages. |
| `hostDirectory.ts` | Standalone host's cwd contribution and path display-name helper. |
| `directorySuggestions.ts` | Recovers recently used working directories from provider transcript roots. |
| `conversations.ts` | Lists/searches/resumes provider transcripts and persists per-session character/seat looks. |
| `usageLimits.ts` | Persists provider usage windows, emits privileged usage messages and toggles UsageBridge. |
| `assetLoader.ts` | Loads bundled/external sprite, furniture, tile, pet and layout assets; inspect source for exact loader/merge behavior. |
| `assetReload.ts` | Shared load/merge orchestration and construction of standalone AssetCache. |

### Standalone terminal subsystem

| File | Responsibility and relationship |
|---|---|
| `terminal/terminalSessions.ts` | Terminal session/session-manager contracts, replay shape and shared event emitter. |
| `terminal/terminalEnv.ts` | Builds sanitized inherited environment, TERM/locale defaults and session marker unsets. |
| `terminal/ptyModule.ts` | Dynamically resolves optional native PTY module and probes spawn viability. |
| `terminal/ptySessionManager.ts` | In-process PTY ownership, headless xterm mirror, serialized replay, resize/write/kill and shutdown. |
| `terminal/terminalRoutes.ts` | Privileged terminal WebSocket attach, replay/live output handoff and client input/resize frames. |
| `terminal/standaloneAgentLauncher.ts` | Launches/resumes Claude in PTY, registers agent/transcript, persists, restores surviving PTY-host agents. |
| `terminal/ptyHostProtocol.ts` | Versioned newline-delimited JSON protocol, message types, decoder and Unix socket path helpers. |
| `terminal/ptyHost.ts` | Long-lived development PTY host process; owns sessions and serves local socket requests. |
| `terminal/ptyHostMain.ts` | PTY host executable entry point and signal/idle shutdown. |
| `terminal/remotePtySessions.ts` | Server-side TerminalSessions proxy to detached PTY host; startup, request correlation, reconnect state and survivor tracking. |

## Tests and test support — `server/__tests__/` (57 files)

These files are part of the tracked server inventory. Their names indicate focused test areas; assertions and current pass status require running/reviewing the test suite.

| File | Apparent test scope |
|---|---|
| `agentActivityResend.test.ts` | Replaying agent activity on client connection |
| `agentDiagnostics.test.ts` | Agent filesystem/runtime diagnostics |
| `agentRuntime.restoreDirectoryName.test.ts` | Restoring directory labels |
| `agentRuntime.restorePalette.test.ts` | Restoring agent appearance |
| `agentRuntime.test.ts` | Shared runtime lifecycle |
| `agentStateStore.test.ts` | Store events, broadcast and persistence |
| `assetReload.test.ts` | Asset reload/cache composition |
| `backgroundAgents.test.ts` | Background agent/teammate lifecycle |
| `backgroundSpawns.test.ts` | Spawn classification, persistence and completion |
| `characterProfiles.test.ts` | Character profile behavior |
| `characterProfilesPersistence.test.ts` | Profile/wardrobe persistence and watcher flow |
| `characterRemap.test.ts` | Palette/reference remapping |
| `claude-hook.test.ts` | Bundled hook script delivery |
| `claude-statusline.test.ts` | Bundled status-line wrapper/reporting |
| `claude.test.ts` | Claude provider normalization and helpers |
| `claudeHookInstaller.test.ts` | Hook install/uninstall and preservation rules |
| `claudeSettingsOwnership.test.ts` | Claude settings ownership/backup/concurrency rules |
| `claudeTeamProvider.test.ts` | Claude team and sidecar parsing |
| `cli.test.ts` | CLI arguments and startup-related behavior |
| `clientMessageHandler.test.ts` | WebSocket client command dispatch and handshake |
| `configPersistence.test.ts` | Shared config parse/write/consent behavior |
| `consentCopy.test.ts` | Consent disclosure content |
| `consentFlow.test.ts` | End-to-end consent decision effects |
| `consentGate.test.ts` | Consent policy decision table |
| `contextUsage.test.ts` | Transcript/bridge context calculations |
| `conversations.test.ts` | Conversation list/search/resume/look persistence |
| `coreGuards.test.ts` | Guard against server imports in core |
| `directories.test.ts` | Directory validation/union/CRUD |
| `directoryCharacters.test.ts` | Directory default character handling |
| `directorySuggestions.test.ts` | Transcript-derived directory suggestions |
| `fileStateAdapter.test.ts` | Adapter namespace persistence |
| `fileWatcherDismissal.test.ts` | Dismissal and file watcher adoption behavior |
| `fixtures/taskNotifications.ts` | Shared task notification test fixture data |
| `hookEventHandler.test.ts` | Hook routing and normalized event handling |
| `httpServerLog.test.ts` | HTTP request log token redaction |
| `httpServerWs.test.ts` | WebSocket connection/message behavior |
| `initialReadOffset.test.ts` | Transcript initial read offset behavior |
| `isolateHome.setup.ts` | Test setup isolating HOME and user files |
| `jsonFileWatcher.test.ts` | JSON watcher and own-write suppression |
| `migrateVsCodeState.test.ts` | VS Code state migration coverage from server test harness |
| `mockClaudeRunner.test.ts` | Mock Claude process/runner helpers |
| `paletteAssigner.test.ts` | Character palette assignment |
| `ptyHost.test.ts` | PTY host socket protocol/lifecycle |
| `ptySessionManager.test.ts` | In-process PTY session lifecycle/replay |
| `recentCharacters.test.ts` | Recent character roster |
| `seatedFrame.test.ts` | Seated frame helper coverage |
| `server.test.ts` | PixelAgentsServer start/reuse/registry/stop |
| `sessionRouter.test.ts` | Session registration, pending sessions and buffering |
| `standaloneAgentLauncher.test.ts` | Standalone launch/restore/reattach |
| `statusLineInstaller.test.ts` | Status-line install/uninstall behavior |
| `teamUtils.test.ts` | Lead/teammate relationship helpers |
| `terminalFrames.test.ts` | Core terminal frame integration |
| `terminalRoutes.test.ts` | Terminal WebSocket auth and frame forwarding |
| `transcriptParser.test.ts` | JSONL transcript record parsing |
| `usageLimits.test.ts` | Usage bridge persistence/privileged reporting |
| `wardrobeItems.test.ts` | Wardrobe item validation |
| `wsAuth.test.ts` | Token, Origin and Host privilege predicates |

## Root support/config files (4 files)

| File | Responsibility |
|---|---|
| `server/package.json` | Workspace package metadata, server test scripts and direct runtime/test dependencies. |
| `server/tsconfig.test.json` | TypeScript test compilation settings and included source/test paths. |
| `server/vitest.config.ts` | Vitest discovery, timeout, setup, default reporter and optional Allure output. |
| `server/manual-hook-events.http` | Manual HTTP request examples for exercising provider hook endpoint. |

## Inventory reconciliation

The recursive Git tree at the baseline returned `truncated: false`. The 135 blobs are reconciled as 74 runtime source files + 57 test/support files under `__tests__` + 4 root support/config files. Directory entries are not counted as files. No tracked blob under `server/` is intentionally omitted from the tables above.


## 2026-12-12 — GOV-EVIDENCE-RECON-001

Current identity ledger: `main@9bae9d46d536674f0e66152a8836038b31819b32`. All paths match the historical module baseline (zero added/removed/changed). Review scope is inherited from the existing record, not newly performed. Tests remain unexecuted.

| Path | Blob SHA | Evidence |
|---|---|---|
| `server/__tests__/agentActivityResend.test.ts` | `f058f03a888af24f60e73e66fdb5cad21eca8284` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/agentDiagnostics.test.ts` | `23c5c6f618ef35c9a3fdf3c26f3076e210ed5f78` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/agentRuntime.restoreDirectoryName.test.ts` | `0545c8cd6878e6cbcbbbfbfcaf314484774033b4` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/agentRuntime.restorePalette.test.ts` | `29a287639ce278d624c281f5c7579885ba52d371` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/agentRuntime.test.ts` | `49cf514c54c85c6ef17087885194b0618f00ff3c` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/agentStateStore.test.ts` | `cdf5d47748f32abbf2c832293d7ade1d0e65e082` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/assetReload.test.ts` | `bc9ecd612b0a6fd0fd4194ac6a6404e626d5f475` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/backgroundAgents.test.ts` | `3f127ca639c9031cf2f2c62e1a38f4a09fe8e116` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/backgroundSpawns.test.ts` | `1280a88e26016e16fd10e8c210c84f371864e522` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/characterProfiles.test.ts` | `31e24d2ab1d6576b312d46664ed02da8ca0e4373` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/characterProfilesPersistence.test.ts` | `e2db955854aaf304487a7aa1a67c96be58c58447` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/characterRemap.test.ts` | `dc1dd69317efbdd601699e0755aeff4909645077` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/claude-hook.test.ts` | `bb73472dfac4b6a7958448c8b6082c596a4d7b16` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/claude-statusline.test.ts` | `17237928f81b3d67b700c66c0614e3de5c4a63fc` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/claude.test.ts` | `28f3b2803fe1f85d4f9e34f19cf93ec9f525a9a4` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/claudeHookInstaller.test.ts` | `9b1f2a87a997579a53c3d1ceeca365897b79f692` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/claudeSettingsOwnership.test.ts` | `9f677cc01e3c0bed7909ab37f432554f6a710b54` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/claudeTeamProvider.test.ts` | `ab6015d2aea2cfd1c6eb896104b066ce4715ba06` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/cli.test.ts` | `e38f249827d4245d7dda6e4811f04b417a732606` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/clientMessageHandler.test.ts` | `aa5580d28c631992f489d7deeffde3f0635daf14` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/configPersistence.test.ts` | `7243a27dd23620f185f7ae31416cdc7efaf11459` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/consentCopy.test.ts` | `d41b79786e6b2184291295621460f5ce1bc528d0` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/consentFlow.test.ts` | `79d34b056d95f6ae3f5322d8803d57545cc5aa17` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/consentGate.test.ts` | `8a53d49b7486ae9baa15174327025120bbc47f9d` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/contextUsage.test.ts` | `8cda047ebf85a5617a6e30474cab3c411a19742d` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/conversations.test.ts` | `e11b8f2105e98ed8f9605fe5f166b322c0f36f39` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/coreGuards.test.ts` | `353dcc7875a8f22b9102bdfec7a7d995660323f3` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/directories.test.ts` | `91ae6965936d0d5f24ec1cab8755a62421f1034d` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/directoryCharacters.test.ts` | `0b84d9b8f5452b9b19f21ad4db931aa7f31321ca` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/directorySuggestions.test.ts` | `5b4615ce5cb3f16847ed4af9a49f0d9e8b0ba911` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/fileStateAdapter.test.ts` | `1bd7698e1d7829b8d3d1d87957f2a516926e7275` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/fileWatcherDismissal.test.ts` | `a2990af6ec67fa850522565adc9e6e11ac60e19a` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/fixtures/taskNotifications.ts` | `1472fa56a941e82ee31431099b112f4ac58fd20c` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/hookEventHandler.test.ts` | `16021ba99cb9a670bfde26c142e7d5a613474fef` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/httpServerLog.test.ts` | `1f435ce1161eace889cabbd2568bf0f48cc666c5` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/httpServerWs.test.ts` | `a442a04657a667e9e200fc711189ddb3cc32dce9` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/initialReadOffset.test.ts` | `f58c5e8ac598ab323980ff61826b431d81ab9003` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/isolateHome.setup.ts` | `dfa77ead89170a118c43ddb82d466699feaabc2a` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/jsonFileWatcher.test.ts` | `d66aabaee06318ef49ce0d7eefcf17b771fe0441` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/migrateVsCodeState.test.ts` | `b5bef25473ec225c8382f674d83bc3939e64151a` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/mockClaudeRunner.test.ts` | `a350ec6e7046a4d83187e5e117e60b54639f2f51` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/paletteAssigner.test.ts` | `d4d11e51687f630a2361e457da1b67141c69ac03` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/ptyHost.test.ts` | `60a84875dde97ab3d5ef4eaecb12df80c058d5e7` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/ptySessionManager.test.ts` | `6bc07de673a6981e5040e90b08f3e5b230e4df4d` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/recentCharacters.test.ts` | `698ac5b19b0595fe38570b6a73f33c321fc9d39b` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/seatedFrame.test.ts` | `0efb9dc0107c9aa1e8b40b6efe324cc49cea09c3` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/server.test.ts` | `bee550faec3ed062223e2920ff9e172769fc65e0` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/sessionRouter.test.ts` | `653e1a38e262f9747f39823372b13fbaf4608992` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/standaloneAgentLauncher.test.ts` | `5da91b561fccef32d566967158ee361168edd171` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/statusLineInstaller.test.ts` | `d6aaf47490c1295bb8c31ed73f2a560627576df7` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/teamUtils.test.ts` | `c462f79caf897bda911c29c66fbde52fcef1f607` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/terminalFrames.test.ts` | `aa5ee2a6e761961021665129240bcc8e432c3df0` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/terminalRoutes.test.ts` | `13a15b625c3ec6adbd99fe49e3a8173e13d38696` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/transcriptParser.test.ts` | `607125394b8d07eb8db0e8705f3800126b95c14b` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/usageLimits.test.ts` | `3ad3cc171b10bb430f1ce65b115b8adc07d3c7f6` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/wardrobeItems.test.ts` | `b29b5a0754551c5fad74d87836098a2f93134fd9` | TREE-VERIFIED; historical fetched/inventoried |
| `server/__tests__/wsAuth.test.ts` | `f311453a991a040f4c5bc259ba127eb1f9e721d6` | TREE-VERIFIED; historical fetched/inventoried |
| `server/manual-hook-events.http` | `67488f6108ee682c9de4316064e58fa57c3c6187` | TREE-VERIFIED; historical static review |
| `server/package.json` | `f3e7e63e1920d6804eec70c5104914c436269351` | TREE-VERIFIED; historical static review |
| `server/src/agentActivityResend.ts` | `f0c6fe190f9d259c6c172cfd7a4198ecc64dfb77` | TREE-VERIFIED; historical static review |
| `server/src/agentDiagnostics.ts` | `5a2ab405675085a0f9aec301452d4873798b8cf0` | TREE-VERIFIED; historical static review |
| `server/src/agentMessages.ts` | `df521f7a6d9ddbad8d7ee0c567df4054c500b9ea` | TREE-VERIFIED; historical static review |
| `server/src/agentPersistence.ts` | `0dcced81be9762d924ebed02aeea3c6c24ece0bf` | TREE-VERIFIED; historical static review |
| `server/src/agentRuntime.ts` | `875efec343faada4763a2f4d75c336f9b625d54a` | TREE-VERIFIED; historical static review |
| `server/src/agentState.ts` | `d7b55b0368ed152d66aea0ca50aba493b19d022a` | TREE-VERIFIED; historical static review |
| `server/src/agentStateStore.ts` | `e73e5e47550cdfb1560ecdd0514b75be3688c5c1` | TREE-VERIFIED; historical static review |
| `server/src/assetLoader.ts` | `007702e339d613c02b6ddce12f6825637a2fe6da` | TREE-VERIFIED; historical static review |
| `server/src/assetReload.ts` | `c607672f7250a71816aec78016ca8446fb387b6c` | TREE-VERIFIED; historical static review |
| `server/src/backgroundSpawns.ts` | `2da6e770d845cc99cf471f39a6c0c7e5b34394ac` | TREE-VERIFIED; historical static review |
| `server/src/cardOrder.ts` | `3c4d7bd9397546dfe01081593045a9edaa57a0fa` | TREE-VERIFIED; historical static review |
| `server/src/characterProfilesPersistence.ts` | `6444df2a8a032f0023426a226244d25cd7178a85` | TREE-VERIFIED; historical static review |
| `server/src/characterProfilesStore.ts` | `ef7c22253a339414dde600e227d00157497bfde8` | TREE-VERIFIED; historical static review |
| `server/src/characterRemap.ts` | `3dd022a8e735d947880f1474d1245c50c263e41f` | TREE-VERIFIED; historical static review |
| `server/src/cli.ts` | `2ab60f30b17b856d17c68435337663aab000b7e7` | TREE-VERIFIED; historical static review |
| `server/src/clientMessageHandler.ts` | `d7ae8235ee75de63b1716a4b67f27d69023f5d96` | TREE-VERIFIED; historical static review |
| `server/src/configPersistence.ts` | `056e71dec89dd174df80d65da349cfafff57a5b7` | TREE-VERIFIED; historical static review |
| `server/src/constants.ts` | `e754918d72d2c64df3d9ae0aaa3e10dfbf013ced` | TREE-VERIFIED; historical static review |
| `server/src/contextUsage.ts` | `b77d0515bb5b806a8c2652ef4fab744bfec37757` | TREE-VERIFIED; historical static review |
| `server/src/conversations.ts` | `bb698e3ce55862309d53320841550556d0d90b7f` | TREE-VERIFIED; historical static review |
| `server/src/directories.ts` | `a27617b843733ff8eb5a6a0263324587bb57a32b` | TREE-VERIFIED; historical static review |
| `server/src/directorySuggestions.ts` | `805d7773de80a2d0e04fe4e9a7c9d87cac0b0b4a` | TREE-VERIFIED; historical static review |
| `server/src/dismissalTracker.ts` | `0ebe71b1027dc4fed16bef670db1d45b0d4b2021` | TREE-VERIFIED; historical static review |
| `server/src/fileStateAdapter.ts` | `62051790826ff7287d21dca93f42e5a86dc41908` | TREE-VERIFIED; historical static review |
| `server/src/fileWatcher.ts` | `4f409487b7593ee8f3ec5ce29cf7627f4a39a11f` | TREE-VERIFIED; historical static review |
| `server/src/hookEventHandler.ts` | `bd430b99f4abf7afea851645fe31924bf6213f43` | TREE-VERIFIED; historical static review |
| `server/src/hostDirectory.ts` | `7bbf4dab572fdb675f79a1ce8dfb0f1dbaba377d` | TREE-VERIFIED; historical static review |
| `server/src/httpServer.ts` | `ad5104a14233aa29834e008833a0f21458fc887b` | TREE-VERIFIED; historical static review |
| `server/src/jsonFileWatcher.ts` | `844be6ba9ccd866ffb994cf2583a1face118d711` | TREE-VERIFIED; historical static review |
| `server/src/layoutPersistence.ts` | `02a65d6237eec3ff6e867d1ab0548c88173a2e2b` | TREE-VERIFIED; historical static review |
| `server/src/paletteAssigner.ts` | `cbf8f150c3d3da7ee6fc82938c66fd23b870ca7c` | TREE-VERIFIED; historical static review |
| `server/src/pathKey.ts` | `a84cebe2097375e658b04ab016deefe00d326724` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/bundledScripts.ts` | `8a1cfbd2a22afa4af5b75dd68b7f399ebe091dcc` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/claude.ts` | `48dc87758c2eaaa607800fc57eb6f9b55600e7e5` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/claudeHookEntries.ts` | `c5a9a69011fe77b09674324354d8381a62ee03af` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/claudeHookInstaller.ts` | `432a388420cd24b1b95e8d1a4c43564201d7b1fa` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/claudeSettingsFile.ts` | `9edd9cc286f32030a1401ae8e4d6195ca15de27e` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/claudeTeamProvider.ts` | `0295f9b7138403e66f4920bddb72625ee0169842` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/claudeUsageBridge.ts` | `801ccf7af3e1e5ba80444a1d16c131c933836f1c` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/commandIdentity.ts` | `77543476d24dc958a272ff1ba1c366aa5502afb2` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/consentCopy.ts` | `d104ebab79088cd7b78c07696f76a5b4314c4bda` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/constants.ts` | `8234ed3d7c131a1bb66066384553102efb4928cb` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/conversationTitle.ts` | `848cee52003a3760558ec6d7c9b84a681828ba92` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/hooks/claude-hook.ts` | `3b6b9b2c11c4aed1803b0373933882786c347555` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/hooks/claude-statusline.ts` | `7b001a1bfbc2d6653a5980026b22c56c6fddeeac` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/hooks/serverRegistry.ts` | `eb960f3ea40e0646aef41b0f4bf197708e476105` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/sessionEnv.ts` | `28d4bbba6bb9a6e360a7b1c0dfac7819451a64ff` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/statusLineBridge.ts` | `bbccb731fdae222e47195215b4a7b13322193111` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/claude/statusLineInstaller.ts` | `fff0d98da783de5c3507226b9a5f558fc1a11956` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/consentExecutor.ts` | `523dbde800d275c8f070a7d44ac48956e4034b63` | TREE-VERIFIED; historical static review |
| `server/src/providers/hook/consentGate.ts` | `858a83230bdeac95d3858a3b4c1134de96ae83e8` | TREE-VERIFIED; historical static review |
| `server/src/providers/index.ts` | `005d099c09f47b19f36e41c87bc1cb1af27f8c47` | TREE-VERIFIED; historical static review |
| `server/src/recentCharacters.ts` | `7a512d2ae6a6783556a7bdb025cba7d5155553ca` | TREE-VERIFIED; historical static review |
| `server/src/server.ts` | `e3616e30f635ce5074a62829cd518af455b24009` | TREE-VERIFIED; historical static review |
| `server/src/serverConfig.ts` | `0398c28c7a35ee7a7231e988174c074f4e8823d9` | TREE-VERIFIED; historical static review |
| `server/src/serverToken.ts` | `575645fa57b36969209fd22810451a7b11963e75` | TREE-VERIFIED; historical static review |
| `server/src/sessionRouter.ts` | `df178d0eb518bd8dad8c57b4e987e2a5ae7cf515` | TREE-VERIFIED; historical static review |
| `server/src/subagentWatch.ts` | `27c65227239db87dcfefecc29ce2c320dd25c558` | TREE-VERIFIED; historical static review |
| `server/src/teamUtils.ts` | `34d1dc5a625e758c98eefb612e31d8d34cd6abcc` | TREE-VERIFIED; historical static review |
| `server/src/terminal/ptyHost.ts` | `007b00c81d0acaeb61cee2ae79f23103866aaa60` | TREE-VERIFIED; historical static review |
| `server/src/terminal/ptyHostMain.ts` | `5be0b6debf80e2c292a25752252611d1f048b388` | TREE-VERIFIED; historical static review |
| `server/src/terminal/ptyHostProtocol.ts` | `b3729d60e357a5d72bca615b2a59ebffda248839` | TREE-VERIFIED; historical static review |
| `server/src/terminal/ptyModule.ts` | `958db26ea120353e8d3dea01b794fbf8a2f1c875` | TREE-VERIFIED; historical static review |
| `server/src/terminal/ptySessionManager.ts` | `f48f6de4fb552e52d21402d7bf5db5e712eba550` | TREE-VERIFIED; historical static review |
| `server/src/terminal/remotePtySessions.ts` | `022c4df100edafa7dedbf397d2b099d3d14e7dab` | TREE-VERIFIED; historical static review |
| `server/src/terminal/standaloneAgentLauncher.ts` | `f17562fcf673e5b8db4a7bd94d9ff953c4edf0b4` | TREE-VERIFIED; historical static review |
| `server/src/terminal/terminalEnv.ts` | `507f5e91a45a20bfcb2bfeb025809f75412dbdd5` | TREE-VERIFIED; historical static review |
| `server/src/terminal/terminalRoutes.ts` | `434ac1db106d593577409b42e872331ac54e4323` | TREE-VERIFIED; historical static review |
| `server/src/terminal/terminalSessions.ts` | `f01b0343624eb05b2608619fedfef16c53f766f3` | TREE-VERIFIED; historical static review |
| `server/src/timerManager.ts` | `c01dcfc964830289b9ee8e2329da444c06fbf1b7` | TREE-VERIFIED; historical static review |
| `server/src/transcriptParser.ts` | `a706cb5549ae67fee2cbe3ec3420fda3bed0013a` | TREE-VERIFIED; historical static review |
| `server/src/types.ts` | `bb1d249b427af6ebfa061d5deeeb3b2efe82b2a7` | TREE-VERIFIED; historical static review |
| `server/src/usageLimits.ts` | `b28ebe7b43d8df3179cfb44c4abcd3b980539f8a` | TREE-VERIFIED; historical static review |
| `server/src/wsAuth.ts` | `5ae4146a9e35f2476dad58d504dcec56aee56db6` | TREE-VERIFIED; historical static review |
| `server/tsconfig.test.json` | `a49334f4a1a4793a3a4275f458c0145d0de77d90` | TREE-VERIFIED; historical static review |
| `server/vitest.config.ts` | `b8d6265259e3abcec1d93945bbf42c43618b62d0` | TREE-VERIFIED; historical static review |
