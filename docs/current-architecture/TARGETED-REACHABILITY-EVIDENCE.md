# Targeted reachability and removal-impact evidence — GOV-DEPMAP-005

**Repository:** k41x0/k41-nexus-prototype (ID 1469538823)  
**Source and documentation snapshot:** main@d9f6d990956e64ddaf0d77b33abe7e0c20b8e3a0; tree 438a5eef83718cedbc4588d7f795799b41c42ba7; 934 entries, 805 blobs, not truncated.  
**Status:** feature-level grouping and conditional removal-impact matrix complete for named scope; full independently reproducible reverse-consumer/symbol ledger and emitted artifacts OPEN. No deletion or product disposition authorized.

## Continuity and measurement boundary

Reuse GOV-DEPMAP-002/003/004 and GOV-COVERAGE-001. Previous continuation retrieved all four owning module ledgers; 630/630 paths match the same tree (28 core, 135 server, 8 adapters, 459 webview). Existing file reviews and protocol/lifecycle findings remain valid. The prior session reported lexical closures of 85 extension, 84 CLI, 23 uninstall, 9 detached PTY host (94 unique; 78 extension/CLI shared), and production webview 205 code + 13 core + 7 CSS/JSON = 225 files. Those aggregates are DOC-RECORDED results of the earlier bounded lexical scan, not independently recomputed here. The complete machine-readable edge set from that session was not retained; counts are not deletion proof. The named reverse-consumer rows below preserve source references actually returned in that continuation and selected rechecks in this session. Module assignments for all 334 source/tooling files are navigation classifications inferred from path/role, not exhaustive verified consumers or exclusivity. Type-only, dev/runtime guards, assets, host lifecycle, build and packaging are independent edge classes. No source audit repeated for its original purpose.

## 1. Feature dependency grouping and conditional removal-impact matrix

All rows are conditional recommendations, not KEEP/REMOVE decisions. No file is approved for deletion. F01–F13 are feature labels, not defect IDs.

| ID | Feature | Principal paths | Shared dependency / impact | Removal gates and protected behavior |
|---|---|---|---|---|
| F01 | Host integration / composition | adapters/vscode/extension.ts; PixelAgentsViewProvider.ts; server/src/cli.ts; server.ts | Activation, host-specific lifecycle and shared server/runtime; extension and CLI overlap | Remove a host only after target-host decision; split host-only branches; retain shared runtime, persistence, protocol; verify startup/shutdown and packaging. |
| F02 | Agent lifecycle and provider discovery | server/src/agentRuntime.ts; agentStateStore.ts; agentPersistence.ts; fileWatcher.ts; hookEventHandler.ts; transcriptParser.ts; sessionRouter.ts; timerManager.ts; teamUtils.ts | Lifecycle, background/team/subagent detection and state restoration; agent events reach cards, office and conversations | Do not remove a watcher, router or timer by folder ownership. Establish supported lifecycle/session modes; preserve restore, clear/resume, dismissal and teardown; replay existing lifecycle fixtures. |
| F03 | Provider hooks and consent | server/src/providers/index.ts; providers/hook/claude/; consentGate.ts; consentExecutor.ts; adapters/vscode/uninstall.ts | Provider registry, external Claude settings, executable hooks, usage bridge, consent and cleanup | If replacing Claude provider, migrate external settings and remove only owned entries; preserve third-party hooks and prior statusline; update provider contracts, registry routing, consent protocol and tests. |
| F04 | Terminal and PTY | server/src/terminal/; core/src/terminalFrames.ts; core/src/terminalAdapter.ts; webview-ui/src/terminal/; TerminalPane/Stack; mobile | Separate control/data plane, token, native module resolution; VS Code owns its own process; default CLI PTY and detached host share session manager | Detach optional dev host separately from default PTY. Removing browser terminal also affects conversation resume, launch, mobile, copy/link/touch; keep shared clipboard helper where consumed. Verify process ownership and supported OS/native ABI. |
| F05 | Conversation and directory navigation | server/src/conversations.ts; directories.ts; directorySuggestions.ts; hostDirectory.ts; webview-ui/src/conversations/; useDirectoryEditor.ts; useLaunchActions.ts | Search/list/resume, session look/seat, directories/area mappings and terminal launcher | Separate search/history UI from shared session identity, launch and persisted looks. Keep directory consumers and remap logic; validate no orphaned data, resume behavior and area assignments. |
| F06 | Characters, wardrobe and roster | core/src/characterProfiles.ts; wardrobeItems.ts; directoryCharacters.ts; server/src/characterProfilesPersistence.ts; characterProfilesStore.ts; characterRemap.ts; webview-ui/src/characters/ | Character studio feeds roster, picker, loading screen, sprite cache, office, directories and persisted looks; dynamic wardrobe PNG glob | Remove editor UI only after preserving renderer and profile consumers. Removing entire character feature requires new representation and explicit persisted-data migration; reconcile wardrobe/glob/asset manifests and profile save acknowledgements. |
| F07 | Office, layout, assets and editor | webview-ui/src/office/; core/src/assets/; server/src/assetLoader.ts; assetReload.ts; layoutPersistence.ts; paletteAssigner.ts | Layout, seats, furniture, pets, sprite metadata, asset build pipeline; visual assets referenced by loading and roster | Separate editable office from rendering/state. Retain serialization/migration and shared assets until replacement is validated; verify asset manifests, sidecars, seat assignment and layout round-trip. |
| F08 | Usage/statusline bridge | server/src/usageLimits.ts; providers/hook/claude/claudeUsageBridge.ts; statusLineInstaller.ts; statusLineBridge.ts; hooks/claude-statusline.ts; webview-ui/src/usage/ | Provider usage reporting, installed wrapper, settings, IntroBubble, App and uninstall; shares registry/constants/config with hook | If usage is out of target, restore user's statusline, remove usage-specific UI/config/message/installer/build output coherently; retain shared hook registry/config and user settings. Verify opt-in/out, upgrade/uninstall and artifact inventory. |
| F09 | Transport, authorization and synchronization | core/src/messages.ts; transport.ts; terminalFrames.ts; webview-ui/src/transport/; useExtensionMessages.ts; server/src/httpServer.ts; wsAuth.ts; serverToken.ts; clientMessageHandler.ts | Generated contracts, handshake, host routing, reconnect, token and read-only gate; state ingress spans features | Protect until replacement transport/contract has producer-consumer parity; update AsyncAPI source and regenerate together when authorized. Preserve terminal data-plane auth and reconnect recovery; do not delete type-only contracts. |
| F10 | Persistence and compatibility | core/src/adapter.ts; schemas.ts; server/src/fileStateAdapter.ts; configPersistence.ts; agentPersistence.ts; layoutPersistence.ts; jsonFileWatcher.ts; adapters/vscode/migrateVsCodeState.ts; layoutSerializer.ts | Host namespaces plus shared config/layout/profiles; legacy server registry, folderName/repeat and old layout formats; external user files | No destructive cleanup of user data. Decide supported migration window, backup/rollback and downgrade behavior; explicitly retain or migrate each historical field/namespace and external settings. |
| F11 | Mobile and shared UI / presentation | webview-ui/src/mobile/; touch/; components/ui/; MobileAgentBar/KeyBar/TerminalPage; shared hooks | Mobile uses terminal pane stack, conversation list, roster and common UI; touch helpers also used by desktop/music/editor | Mobile removal is a product decision; detach responsive UI without removing shared terminal, roster, gestures or primitives still used elsewhere. Preserve accessibility and supported browser/host behavior. |
| F12 | Music and notification audio | webview-ui/src/music/; notificationSound.ts; SettingsModal.tsx; VersionIndicator.tsx; terminal/clipboard.ts | Music has AudioContext/worker/localStorage and shared settings; version indicator uses radioLift, radio settings use clipboard. Notifications are separate feature | Music is an optional product candidate, not unused. Remove imports in App/settings/version and dispose audio/worker; preserve notification and clipboard consumers; decide storage retirement; validate rendering and keyboard/touch behavior. |
| F13 | Development, verification and distribution tooling | scripts/; browserMock.ts; loadingPreview.tsx; testHooks.ts; ptyHostMain.ts; esbuild.js; Vite; package.json; .github/ | Dev roots, generated protocol/inventory, package contracts, E2E hooks, release/CI and artifact outputs | Do not remove test/dev roots based on production graph. Identify retained workflows, package formats and release gates; preserve generators, test observability and compatibility cleanup until explicitly replaced. |

## 2. Shared contracts and persistence guardrails

- Generated core messages and AsyncAPI definition/generator remain the shared contract. Reuse GOV-WEBVIEW-010/011 (34 ClientMessage and 46 ServerMessage producer/consumer mapping); do not restart it. Protocol matrix records saveLayout/saveCharacterProfiles/saveAgentSeats/saveCardOrder, directory/area updates, hooks consent/usage, and launch/resume/search. Remove or replace a message only after checking both VS Code handler and standalone handler, client producer, authorization/validation, persistence and acknowledgement; keep generated output synchronized.
- Control plane is postMessage or WebSocket via transport/index.ts:8–47; terminal data plane is distinct and shares token/terminalFrames, not the whole control protocol. Keep handshake and auth boundary. Existing WV-RESYNC, F-08 and lifecycle findings remain OPEN.
- Persistence owner is documented in server/PERSISTENCE.md:7–22,27,44–46: shared config.json/layout.json/characters.json/wardrobe-items.json/conversations.json/usage-limits.json, host-specific state JSON, legacy server.json plus per-process registry, standalone-token, external Claude settings and transcripts. Do not delete user data or silently reset namespace. configPersistence.ts:29–48,76–79 separates machine-global provider settings from adapter namespace; agentPersistence.ts:68,77–83 migrates folderName/hue/repeat; layoutSerializer.ts:285–361 migrates old furniture/tile values and missing pets. Preserve or deliberately migrate these with backup/rollback and fixtures.
- Source-level asset consumers: loadWardrobe.ts:7–17 eager glob of 81 tracked art PNGs, loadingSceneArt.ts:15–23 nine inline public PNGs, index.css:3–8 font, spriteData.ts:5–7 bubble JSON; public manifest/index HTML icons; server assetLoader and Vite Node-side asset pipeline. Existing binary scope acceptance is not evidence of non-use. Actual emitted assets OPEN.
- Source guard distinction: runtime.ts:25–27 and App.tsx:54,66 use E2E runtime guard (not a compile-time production exclusion); main.tsx:16 is DEV guarded. loadingPreview is a separate development root; detached PTY host is a dev output outside package allowlist. Barrel exports and type-only files cannot be called dead merely because outside production value-import closure.
- Six barrel candidates (five UI barrels plus core/src/index.ts) need reverse checks against tests, tooling, public/API contracts and compiler resolution before removal. Existing Knip exclusions are not proof of unused code. Source-level cycles, dynamic module resolution, symbol-level elimination and actual emitted artifacts remain OPEN.

## 3. Named reverse-consumer evidence

Target-first ledger: 97 selected edges, SOURCE-VERIFIED in the previous continuation or current targeted rechecks; all named source and target path identities match the pinned tree. Line numbers identify import/re-export evidence, not necessarily execution. Full reverse adjacency for all 334 files is not claimed. Use per-file SHA table in section 4; CSS target is in the existing webview file ledger. Indirect host/build/asset edges are additionally recorded in the preserved initial evidence appendix.

| Dependency target | Consumer path:line | Edge class | Feature groups |
|---|---|---|---|
| `adapters/vscode/migrateVsCodeState.ts` | `adapters/vscode/extension.ts`:10 | value | F01/F10 |
| `adapters/vscode/PixelAgentsViewProvider.ts` | `adapters/vscode/extension.ts`:11 | value | F01 |
| `core/src/adapter.ts` | `server/src/fileStateAdapter.ts`:20 | type | F01/F10 |
| `core/src/characterProfiles.ts` | `server/src/characterProfilesStore.ts`:5 | value | F06/F10 |
| `core/src/defaultCharacterProfiles.ts` | `webview-ui/src/office/sprites/spriteData.ts`:2 | value | F06/F07 |
| `core/src/directoryCharacters.ts` | `server/src/configPersistence.ts`:5 | value | F05/F06/F10 |
| `core/src/messages.ts` | `webview-ui/src/hooks/useExtensionMessages.ts`:3 | type | F09 |
| `core/src/terminalFrames.ts` | `server/src/terminal/terminalRoutes.ts`:22 | value | F04/F09 |
| `core/src/terminalFrames.ts` | `webview-ui/src/terminal/terminalClient.ts`:13 | value | F04/F09 |
| `core/src/transport.ts` | `webview-ui/src/transport/types.ts`:2 | type re-export | F09 |
| `core/src/wardrobeItems.ts` | `server/src/characterProfilesStore.ts`:7 | value | F06/F10 |
| `server/src/agentPersistence.ts` | `server/src/agentRuntime.ts`:16 | value | F02/F10 |
| `server/src/agentRuntime.ts` | `adapters/vscode/PixelAgentsViewProvider.ts`:11 | value | F01/F02 |
| `server/src/agentRuntime.ts` | `server/src/cli.ts`:13 | value | F01/F02 |
| `server/src/agentStateStore.ts` | `adapters/vscode/PixelAgentsViewProvider.ts`:12 | value | F01/F02 |
| `server/src/agentStateStore.ts` | `server/src/cli.ts`:14 | value | F01/F02 |
| `server/src/assetLoader.ts` | `adapters/vscode/PixelAgentsViewProvider.ts`:18 | value | F01/F07 |
| `server/src/assetReload.ts` | `server/src/cli.ts`:15 | value | F01/F07 |
| `server/src/characterProfilesPersistence.ts` | `adapters/vscode/PixelAgentsViewProvider.ts`:36 | value | F01/F06 |
| `server/src/characterProfilesPersistence.ts` | `server/src/clientMessageHandler.ts`:10 | value | F06/F09 |
| `server/src/characterRemap.ts` | `server/src/characterProfilesPersistence.ts`:15 | value | F05/F06 |
| `server/src/clientMessageHandler.ts` | `server/src/httpServer.ts`:15 | value | F09 |
| `server/src/configPersistence.ts` | `adapters/vscode/PixelAgentsViewProvider.ts`:41 | value | F01/F10 |
| `server/src/configPersistence.ts` | `adapters/vscode/uninstall.ts`:14 | value | F03/F10 |
| `server/src/conversations.ts` | `server/src/characterRemap.ts`:4 | value | F05/F06 |
| `server/src/conversations.ts` | `server/src/clientMessageHandler.ts`:23 | value | F05/F09 |
| `server/src/fileStateAdapter.ts` | `adapters/vscode/extension.ts`:3 | value | F01/F10 |
| `server/src/fileStateAdapter.ts` | `server/src/cli.ts`:36 | value | F01/F10 |
| `server/src/fileWatcher.ts` | `server/src/agentRuntime.ts`:22 | value | F02 |
| `server/src/hookEventHandler.ts` | `server/src/agentRuntime.ts`:41 | value | F02/F03 |
| `server/src/httpServer.ts` | `server/src/server.ts`:20 | value | F01/F09 |
| `server/src/layoutPersistence.ts` | `adapters/vscode/PixelAgentsViewProvider.ts`:57 | value | F01/F07/F10 |
| `server/src/layoutPersistence.ts` | `server/src/clientMessageHandler.ts`:39 | value | F07/F09/F10 |
| `server/src/providers/hook/claude/bundledScripts.ts` | `server/src/providers/hook/claude/claudeHookInstaller.ts`:7 | value | F03/F08 |
| `server/src/providers/hook/claude/bundledScripts.ts` | `server/src/providers/hook/claude/statusLineInstaller.ts`:20 | value | F03/F08 |
| `server/src/providers/hook/claude/claude.ts` | `server/src/providers/index.ts`:15 | value | F03/F08 |
| `server/src/providers/hook/claude/claudeHookInstaller.ts` | `adapters/vscode/uninstall.ts`:15 | value | F03 |
| `server/src/providers/hook/claude/claudeUsageBridge.ts` | `server/src/providers/hook/claude/claude.ts`:17 | value | F03/F08 |
| `server/src/providers/hook/claude/statusLineBridge.ts` | `server/src/providers/hook/claude/claudeSettingsFile.ts`:22 | value | F03/F08 |
| `server/src/providers/hook/claude/statusLineInstaller.ts` | `server/src/providers/hook/claude/claudeUsageBridge.ts`:34 | value | F08 |
| `server/src/providers/hook/consentExecutor.ts` | `adapters/vscode/PixelAgentsViewProvider.ts`:65 | value | F01/F03 |
| `server/src/providers/index.ts` | `adapters/vscode/uninstall.ts`:16 | value | F03/F08 |
| `server/src/server.ts` | `adapters/vscode/PixelAgentsViewProvider.ts`:74 | value | F01/F09 |
| `server/src/server.ts` | `server/src/cli.ts`:43 | value | F01/F09 |
| `server/src/sessionRouter.ts` | `server/src/agentRuntime.ts`:44 | value | F02 |
| `server/src/terminal/ptyHost.ts` | `server/src/terminal/ptyHostMain.ts`:12 | value | F04/F13 |
| `server/src/terminal/ptyHostProtocol.ts` | `server/src/terminal/remotePtySessions.ts`:27 | value | F04/F13 |
| `server/src/terminal/ptyModule.ts` | `server/src/terminal/ptySessionManager.ts`:27 | value | F04 |
| `server/src/terminal/ptySessionManager.ts` | `server/src/cli.ts`:49 | value | F01/F04 |
| `server/src/terminal/ptySessionManager.ts` | `server/src/terminal/ptyHost.ts`:28 | value | F04/F13 |
| `server/src/terminal/remotePtySessions.ts` | `server/src/cli.ts`:50 | value | F01/F04/F13 |
| `server/src/terminal/standaloneAgentLauncher.ts` | `server/src/cli.ts`:51 | value | F01/F04 |
| `server/src/terminal/standaloneAgentLauncher.ts` | `server/src/clientMessageHandler.ts`:46 | value | F04/F05/F09 |
| `server/src/terminal/terminalRoutes.ts` | `server/src/httpServer.ts`:25 | value | F04/F09 |
| `server/src/transcriptParser.ts` | `server/src/agentRuntime.ts`:47 | value | F02/F05 |
| `server/src/usageLimits.ts` | `adapters/vscode/PixelAgentsViewProvider.ts`:75 | value | F01/F08 |
| `server/src/usageLimits.ts` | `server/src/httpServer.ts`:28 | value | F08/F09 |
| `webview-ui/src/App.tsx` | `webview-ui/src/main.tsx`:9 | value | F11 |
| `webview-ui/src/browserMock.ts` | `webview-ui/src/main.tsx`:16 | DEV literal dynamic | F13 |
| `webview-ui/src/characters/castMessages.ts` | `webview-ui/src/hooks/useExtensionMessages.ts`:4 | value | F06/F09 |
| `webview-ui/src/characters/castStore.ts` | `webview-ui/src/components/CharacterPicker.tsx`:6 | value | F06/F11 |
| `webview-ui/src/characters/castStore.ts` | `webview-ui/src/components/DirectoryCharactersField.tsx`:4 | value | F05/F06 |
| `webview-ui/src/characters/castStore.ts` | `webview-ui/src/components/LoadingScene.tsx`:5 | value | F06/F07/F11 |
| `webview-ui/src/characters/loadWardrobe.ts` | `webview-ui/src/characters/castStore.ts`:13 | value | F06/F07 |
| `webview-ui/src/characters/officeSprites.ts` | `webview-ui/src/characters/castMessages.ts`:15 | value | F06/F07/F09 |
| `webview-ui/src/characters/ui/CharactersView.tsx` | `webview-ui/src/App.tsx`:4 | value | F06 |
| `webview-ui/src/components/cardBar.ts` | `webview-ui/src/hooks/useExtensionMessages.ts`:7 | value | F02/F09 |
| `webview-ui/src/components/TerminalDrawer.tsx` | `webview-ui/src/App.tsx`:16 | value | F04 |
| `webview-ui/src/components/TerminalPane.tsx` | `webview-ui/src/components/TerminalPaneStack.tsx`:6 | value | F04/F11 |
| `webview-ui/src/components/TerminalPaneStack.tsx` | `webview-ui/src/components/MobileTerminalPage.tsx`:6 | value | F04/F11 |
| `webview-ui/src/components/TerminalPaneStack.tsx` | `webview-ui/src/components/TerminalDrawer.tsx`:6 | value | F04/F11 |
| `webview-ui/src/conversations/ConversationList.tsx` | `webview-ui/src/mobile/MobileMenu.tsx`:8 | value | F05/F11 |
| `webview-ui/src/conversations/useConversations.ts` | `webview-ui/src/hooks/useLaunchActions.ts`:3 | value | F04/F05 |
| `webview-ui/src/hooks/useExtensionMessages.ts` | `webview-ui/src/App.tsx`:30 | value | F09 |
| `webview-ui/src/index.css` | `webview-ui/src/loadingPreview.tsx`:2 | value / dev root | F11/F13 |
| `webview-ui/src/mobile/MobileShell.tsx` | `webview-ui/src/App.tsx`:38 | value | F11 |
| `webview-ui/src/music/musicEngine.ts` | `webview-ui/src/components/SettingsModal.tsx`:3 | value | F11/F12 |
| `webview-ui/src/music/MusicPlayer.tsx` | `webview-ui/src/App.tsx`:41 | value | F12 |
| `webview-ui/src/music/radioLift.ts` | `webview-ui/src/components/VersionIndicator.tsx`:10 | value | F11/F12 |
| `webview-ui/src/notificationSound.ts` | `webview-ui/src/components/SettingsModal.tsx`:5 | value | F11/F12 |
| `webview-ui/src/notificationSound.ts` | `webview-ui/src/hooks/useExtensionMessages.ts`:8 | value | F09/F12 |
| `webview-ui/src/office/components/OfficeCanvas.tsx` | `webview-ui/src/App.tsx`:42 | value | F07 |
| `webview-ui/src/office/engine/renderer.ts` | `webview-ui/src/hooks/useExtensionMessages.ts`:17 | value | F07/F09 |
| `webview-ui/src/office/layout/layoutSerializer.ts` | `webview-ui/src/office/engine/officeState.ts`:19 | value | F07/F10 |
| `webview-ui/src/office/sprites/petSpriteData.ts` | `webview-ui/src/office/engine/officeState.ts`:28 | value | F07 |
| `webview-ui/src/office/sprites/petSpriteData.ts` | `webview-ui/src/office/engine/renderer.ts`:54 | value | F07 |
| `webview-ui/src/office/sprites/spriteData.ts` | `webview-ui/src/characters/officeSprites.ts`:15 | value | F06/F07 |
| `webview-ui/src/terminal/clipboard.ts` | `webview-ui/src/music/RadioSettingsPanel.tsx`:4 | value | F04/F12 |
| `webview-ui/src/terminal/terminalClient.ts` | `webview-ui/src/components/TerminalPane.tsx`:18 | value | F04/F09 |
| `webview-ui/src/testHooks.ts` | `webview-ui/src/App.tsx`:54 | runtime E2E guard at 66 | F13 |
| `webview-ui/src/transport/postMessageTransport.ts` | `webview-ui/src/transport/index.ts`:3 | value / host selection | F01/F09 |
| `webview-ui/src/transport/serverToken.ts` | `webview-ui/src/terminal/terminalClient.ts`:15 | value | F04/F09 |
| `webview-ui/src/transport/webSocketTransport.ts` | `webview-ui/src/transport/index.ts`:6 | value / host selection | F01/F09 |
| `webview-ui/src/usage/UsageBars.tsx` | `webview-ui/src/App.tsx`:56 | value | F08 |
| `webview-ui/src/usage/usageStore.ts` | `webview-ui/src/hooks/useExtensionMessages.ts`:33 | value | F08/F09 |
| `webview-ui/src/usage/useUsageBridge.ts` | `webview-ui/src/components/IntroBubble.tsx`:15 | value | F03/F08/F11 |
| `webview-ui/src/usage/useUsageBridge.ts` | `webview-ui/src/components/SettingsModal.tsx`:8 | value | F08/F11 |

## 4. Path-to-feature classification ledger

All 334 TypeScript/JavaScript code modules in the GOV-DEPMAP-003 roots (8 adapters + 27 core + 74 server + 214 webview + 11 scripts), TREE-VERIFIED against current tree. Group labels are INFERRED navigation tags, potentially non-exclusive; SHARED means protect until consumer analysis, not proven universal use. No exhaustive reverse-consumer count claimed. Tests/assets/config outside this code set remain in existing ledgers; three HTML tooling scripts are F13 and retain their prior coverage. No need to duplicate historical review statuses.

| Source path | Current blob SHA | Candidate feature ownership |
|---|---|---|
| `adapters/vscode/PixelAgentsViewProvider.ts` | `94d1ab2e1427377e67ff430a852d49863e5e4d87` | F01 |
| `adapters/vscode/agentManager.ts` | `30020b3e34d2d83fa4536e0d27f55c9e4fe3295c` | F01/F02/F04 |
| `adapters/vscode/constants.ts` | `c520cb3649fa71ff16d528e170ba6ed5ec734b68` | F01 |
| `adapters/vscode/extension.ts` | `6877b076b5a9f7117f78985a4923d19bf5f03b45` | F01 |
| `adapters/vscode/hostDirectories.ts` | `cff2e59404e9f4c42e0611c723b158058920d7ee` | F01 |
| `adapters/vscode/migrateVsCodeState.ts` | `c1c2ca1b5d1b116bcde2130c17b2ab812a635068` | F01/F10 |
| `adapters/vscode/uninstall.ts` | `14b92dd04d39a3c8c3f2968d078f17f1a0ab63b9` | F03/F08/F10/F13 |
| `adapters/vscode/vscodeTerminalAdapter.ts` | `b7f7b6019655d76a0c03ed95a24a52e1a0a18b18` | F01/F02/F04 |
| `core/src/adapter.ts` | `af34de4cd31eaa0abff4298968b36c5a97de701f` | F01/F09/F10 |
| `core/src/assets/build.ts` | `08d04b03d8937558c437dc3de7a9dab06568aad3` | F06/F07/F13 |
| `core/src/assets/characterSheet.ts` | `d8070f7231d2bc26e3d7ae4ac061c44d0be0fb92` | F06/F07/F13 |
| `core/src/assets/colorUtils.ts` | `e65673cb8041c4097a1d17d013c7a2a04556dc9c` | F06/F07/F13 |
| `core/src/assets/constants.ts` | `600dfac29faca1b0de9a81d0901806e0454cf11e` | F06/F07/F13 |
| `core/src/assets/loader.ts` | `0cbd192c01398fa1f62fcdafd67f85a0882a1266` | F06/F07/F13 |
| `core/src/assets/manifestUtils.ts` | `236256dd55286644aa27be53194f65b199ae6828` | F06/F07/F13 |
| `core/src/assets/pngDecoder.ts` | `4a912de0553b57d71476e745fb4c4d4ce3553d3d` | F06/F07/F13 |
| `core/src/assets/seatedFrame.ts` | `dc6ee02154df275d64e18cf192821b1079a116e3` | F06/F07/F13 |
| `core/src/assets/types.ts` | `ca0391111e30954ca23703a432c565a4593a0289` | F06/F07/F13 |
| `core/src/characterProfiles.ts` | `cff5dd116b691471b054b9a74eac44fe51f3c68e` | F05/F06/F07/F10 |
| `core/src/constants.ts` | `4da3ce4c4bfe12a95324fe8eb4fe468d4cf60ef7` | SHARED |
| `core/src/defaultCharacterProfiles.ts` | `fefcf91d1656e563d4a5fdf81314f002616a5d0f` | F05/F06/F07/F10 |
| `core/src/directoryCharacters.ts` | `70d6c30250a2272659d5bfb0cc28677828165379` | F05/F06/F07/F10 |
| `core/src/index.ts` | `efc8aa0a5a7cf56b6a5ef939ac651e68bf2ff84d` | SHARED |
| `core/src/isRecord.ts` | `c4cd1e8ac3180ed62b00350735efba16b693879c` | SHARED |
| `core/src/localId.ts` | `f66ecf00483702c24ed76d8239fc61e654923d1f` | SHARED |
| `core/src/messages.ts` | `2fd177f12327c03ae5bdbc4beb83360121c5f703` | F09 |
| `core/src/normalizeProjectPath.ts` | `cfb52f58238dccf21989c2dae2764ecfe30c4565` | SHARED |
| `core/src/paletteUtils.ts` | `40b5c98d3bcd818e3355b827af969d55a4110bce` | F05/F06/F07/F10 |
| `core/src/provider.ts` | `03c25878187aeeea8e710b1abde82c7efaab5ec9` | F02/F03/F08 |
| `core/src/schemas.ts` | `2a9a364da35a5f95bed8768cfb08f87a2b8e1942` | F01/F09/F10 |
| `core/src/teamProvider.ts` | `ec694d694068f47677b1052d4c1d747becbe8b2d` | F02/F03/F08 |
| `core/src/terminalAdapter.ts` | `f153ceeb6fad030d7287fc3bcaf41243e38797f9` | F04/F09 |
| `core/src/terminalFrames.ts` | `e91f11eac94dac7f1c3f27950c5006e8fee5086c` | F04/F09 |
| `core/src/transport.ts` | `1af71a0ed5bd0d4354680ea6f3fc7fa3b19ea168` | F09 |
| `core/src/wardrobeItems.ts` | `8ba819f78037b1a1b3bf0e0bce0073173e673ad4` | F05/F06/F07/F10 |
| `scripts/assemble-vercel-output.mjs` | `70391faa6cb171577bb02aff6e4a6e13963399ae` | F13 |
| `scripts/build-allure-report.mjs` | `befd1d25bdf3b5d737e8f3ef269c7438cd3dc797` | F13 |
| `scripts/generate-e2e-inventory.mjs` | `1e063c590c71b742d58b41e3bc41a92deccf6478` | F13 |
| `scripts/generate-messages.ts` | `19961b5a07cf1cd8c7d9ba1d55a0fddddbcadbec` | F13 |
| `scripts/npm-package-contract.mjs` | `329175a73e3bb2653dd7d2ada401492ecf3b5d4a` | F13 |
| `scripts/npm-package-contract.test.mjs` | `3ac82e5eabeab79799ca251f18829628198ff60f` | F13 |
| `scripts/publish-npm-package.mjs` | `7cfcf7bb2d64aa62dd5ed70f7de9a212af4bff82` | F13 |
| `scripts/run-e2e.mjs` | `2aa5b1bbafcc458dae06e4029b40153116188cac` | F13 |
| `scripts/validate-asyncapi.mjs` | `75f20b232d91fb6d8ba8063e67c2a805fcd9a778` | F13 |
| `scripts/verify-npm-package.mjs` | `599b60cff9b10a22d06404d2b08e0c723baead15` | F13 |
| `scripts/verify-vsix-package.mjs` | `ed4d2e5476cfc6c7d3a9ec5865ecc3ee1e4f4803` | F13 |
| `server/src/agentActivityResend.ts` | `f0c6fe190f9d259c6c172cfd7a4198ecc64dfb77` | F02 |
| `server/src/agentDiagnostics.ts` | `5a2ab405675085a0f9aec301452d4873798b8cf0` | F02 |
| `server/src/agentMessages.ts` | `df521f7a6d9ddbad8d7ee0c567df4054c500b9ea` | F02 |
| `server/src/agentPersistence.ts` | `0dcced81be9762d924ebed02aeea3c6c24ece0bf` | F02/F10 |
| `server/src/agentRuntime.ts` | `875efec343faada4763a2f4d75c336f9b625d54a` | F02 |
| `server/src/agentState.ts` | `d7b55b0368ed152d66aea0ca50aba493b19d022a` | F02 |
| `server/src/agentStateStore.ts` | `e73e5e47550cdfb1560ecdd0514b75be3688c5c1` | F02 |
| `server/src/assetLoader.ts` | `007702e339d613c02b6ddce12f6825637a2fe6da` | F06/F07/F10 |
| `server/src/assetReload.ts` | `c607672f7250a71816aec78016ca8446fb387b6c` | F06/F07/F10 |
| `server/src/backgroundSpawns.ts` | `2da6e770d845cc99cf471f39a6c0c7e5b34394ac` | F02 |
| `server/src/cardOrder.ts` | `3c4d7bd9397546dfe01081593045a9edaa57a0fa` | F02/F10 |
| `server/src/characterProfilesPersistence.ts` | `6444df2a8a032f0023426a226244d25cd7178a85` | F06/F10 |
| `server/src/characterProfilesStore.ts` | `ef7c22253a339414dde600e227d00157497bfde8` | F06/F10 |
| `server/src/characterRemap.ts` | `3dd022a8e735d947880f1474d1245c50c263e41f` | F06/F10 |
| `server/src/cli.ts` | `2ab60f30b17b856d17c68435337663aab000b7e7` | F01 |
| `server/src/clientMessageHandler.ts` | `d7ae8235ee75de63b1716a4b67f27d69023f5d96` | F01/F09 |
| `server/src/configPersistence.ts` | `056e71dec89dd174df80d65da349cfafff57a5b7` | F02/F10 |
| `server/src/constants.ts` | `e754918d72d2c64df3d9ae0aaa3e10dfbf013ced` | SHARED |
| `server/src/contextUsage.ts` | `b77d0515bb5b806a8c2652ef4fab744bfec37757` | F02 |
| `server/src/conversations.ts` | `bb698e3ce55862309d53320841550556d0d90b7f` | F05/F10 |
| `server/src/directories.ts` | `a27617b843733ff8eb5a6a0263324587bb57a32b` | F05/F10 |
| `server/src/directorySuggestions.ts` | `805d7773de80a2d0e04fe4e9a7c9d87cac0b0b4a` | F05/F10 |
| `server/src/dismissalTracker.ts` | `0ebe71b1027dc4fed16bef670db1d45b0d4b2021` | F02 |
| `server/src/fileStateAdapter.ts` | `62051790826ff7287d21dca93f42e5a86dc41908` | F02/F10 |
| `server/src/fileWatcher.ts` | `4f409487b7593ee8f3ec5ce29cf7627f4a39a11f` | F02 |
| `server/src/hookEventHandler.ts` | `bd430b99f4abf7afea851645fe31924bf6213f43` | F02 |
| `server/src/hostDirectory.ts` | `7bbf4dab572fdb675f79a1ce8dfb0f1dbaba377d` | F05/F10 |
| `server/src/httpServer.ts` | `ad5104a14233aa29834e008833a0f21458fc887b` | F01/F09 |
| `server/src/jsonFileWatcher.ts` | `844be6ba9ccd866ffb994cf2583a1face118d711` | F02/F10 |
| `server/src/layoutPersistence.ts` | `02a65d6237eec3ff6e867d1ab0548c88173a2e2b` | F06/F07/F10 |
| `server/src/paletteAssigner.ts` | `cbf8f150c3d3da7ee6fc82938c66fd23b870ca7c` | F06/F07/F10 |
| `server/src/pathKey.ts` | `a84cebe2097375e658b04ab016deefe00d326724` | SHARED |
| `server/src/providers/hook/claude/bundledScripts.ts` | `8a1cfbd2a22afa4af5b75dd68b7f399ebe091dcc` | F02/F03 |
| `server/src/providers/hook/claude/claude.ts` | `48dc87758c2eaaa607800fc57eb6f9b55600e7e5` | F02/F03 |
| `server/src/providers/hook/claude/claudeHookEntries.ts` | `c5a9a69011fe77b09674324354d8381a62ee03af` | F02/F03 |
| `server/src/providers/hook/claude/claudeHookInstaller.ts` | `432a388420cd24b1b95e8d1a4c43564201d7b1fa` | F02/F03 |
| `server/src/providers/hook/claude/claudeSettingsFile.ts` | `9edd9cc286f32030a1401ae8e4d6195ca15de27e` | F02/F03 |
| `server/src/providers/hook/claude/claudeTeamProvider.ts` | `0295f9b7138403e66f4920bddb72625ee0169842` | F02/F03 |
| `server/src/providers/hook/claude/claudeUsageBridge.ts` | `801ccf7af3e1e5ba80444a1d16c131c933836f1c` | F03/F08 |
| `server/src/providers/hook/claude/commandIdentity.ts` | `77543476d24dc958a272ff1ba1c366aa5502afb2` | F02/F03 |
| `server/src/providers/hook/claude/consentCopy.ts` | `d104ebab79088cd7b78c07696f76a5b4314c4bda` | F02/F03 |
| `server/src/providers/hook/claude/constants.ts` | `8234ed3d7c131a1bb66066384553102efb4928cb` | F02/F03 |
| `server/src/providers/hook/claude/conversationTitle.ts` | `848cee52003a3760558ec6d7c9b84a681828ba92` | F02/F03 |
| `server/src/providers/hook/claude/hooks/claude-hook.ts` | `3b6b9b2c11c4aed1803b0373933882786c347555` | F02/F03 |
| `server/src/providers/hook/claude/hooks/claude-statusline.ts` | `7b001a1bfbc2d6653a5980026b22c56c6fddeeac` | F03/F08 |
| `server/src/providers/hook/claude/hooks/serverRegistry.ts` | `eb960f3ea40e0646aef41b0f4bf197708e476105` | F02/F03 |
| `server/src/providers/hook/claude/sessionEnv.ts` | `28d4bbba6bb9a6e360a7b1c0dfac7819451a64ff` | F02/F03 |
| `server/src/providers/hook/claude/statusLineBridge.ts` | `bbccb731fdae222e47195215b4a7b13322193111` | F03/F08 |
| `server/src/providers/hook/claude/statusLineInstaller.ts` | `fff0d98da783de5c3507226b9a5f558fc1a11956` | F03/F08 |
| `server/src/providers/hook/consentExecutor.ts` | `523dbde800d275c8f070a7d44ac48956e4034b63` | F02/F03 |
| `server/src/providers/hook/consentGate.ts` | `858a83230bdeac95d3858a3b4c1134de96ae83e8` | F02/F03 |
| `server/src/providers/index.ts` | `005d099c09f47b19f36e41c87bc1cb1af27f8c47` | F02/F03 |
| `server/src/recentCharacters.ts` | `7a512d2ae6a6783556a7bdb025cba7d5155553ca` | F06/F10 |
| `server/src/server.ts` | `e3616e30f635ce5074a62829cd518af455b24009` | F01 |
| `server/src/serverConfig.ts` | `0398c28c7a35ee7a7231e988174c074f4e8823d9` | SHARED |
| `server/src/serverToken.ts` | `575645fa57b36969209fd22810451a7b11963e75` | F01/F09 |
| `server/src/sessionRouter.ts` | `df178d0eb518bd8dad8c57b4e987e2a5ae7cf515` | F02 |
| `server/src/subagentWatch.ts` | `27c65227239db87dcfefecc29ce2c320dd25c558` | F02 |
| `server/src/teamUtils.ts` | `34d1dc5a625e758c98eefb612e31d8d34cd6abcc` | F02 |
| `server/src/terminal/ptyHost.ts` | `007b00c81d0acaeb61cee2ae79f23103866aaa60` | F04/F13 |
| `server/src/terminal/ptyHostMain.ts` | `5be0b6debf80e2c292a25752252611d1f048b388` | F04/F13 |
| `server/src/terminal/ptyHostProtocol.ts` | `b3729d60e357a5d72bca615b2a59ebffda248839` | F04/F13 |
| `server/src/terminal/ptyModule.ts` | `958db26ea120353e8d3dea01b794fbf8a2f1c875` | F04 |
| `server/src/terminal/ptySessionManager.ts` | `f48f6de4fb552e52d21402d7bf5db5e712eba550` | F04 |
| `server/src/terminal/remotePtySessions.ts` | `022c4df100edafa7dedbf397d2b099d3d14e7dab` | F04/F13 |
| `server/src/terminal/standaloneAgentLauncher.ts` | `f17562fcf673e5b8db4a7bd94d9ff953c4edf0b4` | F04 |
| `server/src/terminal/terminalEnv.ts` | `507f5e91a45a20bfcb2bfeb025809f75412dbdd5` | F04 |
| `server/src/terminal/terminalRoutes.ts` | `434ac1db106d593577409b42e872331ac54e4323` | F04 |
| `server/src/terminal/terminalSessions.ts` | `f01b0343624eb05b2608619fedfef16c53f766f3` | F04 |
| `server/src/timerManager.ts` | `c01dcfc964830289b9ee8e2329da444c06fbf1b7` | F02 |
| `server/src/transcriptParser.ts` | `a706cb5549ae67fee2cbe3ec3420fda3bed0013a` | F02 |
| `server/src/types.ts` | `bb1d249b427af6ebfa061d5deeeb3b2efe82b2a7` | SHARED |
| `server/src/usageLimits.ts` | `b28ebe7b43d8df3179cfb44c4abcd3b980539f8a` | F08 |
| `server/src/wsAuth.ts` | `5ae4146a9e35f2476dad58d504dcec56aee56db6` | F01/F09 |
| `webview-ui/src/App.tsx` | `3eb91a2050da5f789223bc0a045a80fc841d60cb` | SHARED |
| `webview-ui/src/browserMock.ts` | `335caac9b428de7801b0c5c680eaab2dd7a1f290` | F13 |
| `webview-ui/src/changelogData.ts` | `a7a9c67afa47a0fdab0c63de91a25e9ead3389be` | F11 |
| `webview-ui/src/characters/art/artColors.ts` | `793a52107a0e9704cf5e4c657b52e56d3851bf04` | F06 |
| `webview-ui/src/characters/cast.ts` | `b923a8bd52a572f0e9de11ecd6474642a3561346` | F06 |
| `webview-ui/src/characters/castMessages.ts` | `35bdf9a46246ffa2ef60cdb2fe377b3761ff5312` | F06 |
| `webview-ui/src/characters/castStore.ts` | `5f3186567cd783f727b487543b4e9a1157e0749c` | F06 |
| `webview-ui/src/characters/color.ts` | `1746fa07996a6e75df46381f77f01f6f7c19e9a7` | F06 |
| `webview-ui/src/characters/history.ts` | `43b3e623c84517f71c70efe40775ece579be1ceb` | F06 |
| `webview-ui/src/characters/items.ts` | `61bcc273528234f93c8f3f596fa271dd3e830458` | F06 |
| `webview-ui/src/characters/loadWardrobe.ts` | `213317f090a1f02bce586e7becbd21f7fbf8a48e` | F06 |
| `webview-ui/src/characters/officeSprites.ts` | `4b175d47d4ef2393b59c89d7ad71b1ac21a81c48` | F06 |
| `webview-ui/src/characters/profiles.ts` | `f7db8a40143d302e9f6c5c7f8c828b6b89716e43` | F06 |
| `webview-ui/src/characters/recent.ts` | `5697a89ae83884bfb5796f9558a450520d8b08dd` | F06 |
| `webview-ui/src/characters/renderer.ts` | `41219fc5bad2f2bd70b7c49ead8f6f571e18c8d5` | F06 |
| `webview-ui/src/characters/repeatClothes.ts` | `c3d6825b008b1e1a4e25a1b6980be7727c4538ff` | F06 |
| `webview-ui/src/characters/sheet.ts` | `17296fd4d477ce97d5a6cbbd8445231539ab65a5` | F06 |
| `webview-ui/src/characters/slots.ts` | `51f4fb5a83f7391d5190db6c79916139221e0ecc` | F06 |
| `webview-ui/src/characters/ui/ArmedButton.tsx` | `b773162e20ae6aa3620bfb4ae0da08e8fb00981c` | F06 |
| `webview-ui/src/characters/ui/CharactersView.tsx` | `5229b74d09d3a92f33ab8da530dfc995a7c0a5a5` | F06 |
| `webview-ui/src/characters/ui/ColorPanel.tsx` | `c944c2c7aa40d00021f4689763e15472bb8fd6e6` | F06 |
| `webview-ui/src/characters/ui/ItemTools.tsx` | `68cc48ad0097c7b4ee3096fa02f7447c0d465cb8` | F06 |
| `webview-ui/src/characters/ui/PixelEditor.tsx` | `e422e2c2958d5c23c222b83c0bd5c03f53754a49` | F06 |
| `webview-ui/src/characters/ui/Roster.tsx` | `f92a91c7fce45bd5f9af08a7ddcfd040c051db76` | F06 |
| `webview-ui/src/characters/ui/SaveButton.tsx` | `d96773f83779aecc12d3ba64ea43f6fbcdf84ea8` | F06 |
| `webview-ui/src/characters/ui/SpriteCanvas.tsx` | `e4c199fa8873f867aace1ef2efd85e9e53f5c555` | F06 |
| `webview-ui/src/characters/ui/Stage.tsx` | `951954909bacc2ed6f9e722be90ba7dd45a52918` | F06 |
| `webview-ui/src/characters/ui/ViewButton.tsx` | `9c22f04ee2deb6489666128247122b5588201b7b` | F06 |
| `webview-ui/src/characters/ui/Wardrobe.tsx` | `5fb4e456225f297b23400e26363ae84fe09714a0` | F06 |
| `webview-ui/src/characters/ui/castActions.ts` | `b18caf1f4759c28a9b0be83d9584aaa3190dd839` | F06 |
| `webview-ui/src/characters/ui/files.ts` | `e9842275fee39cc3709453329b74a5f22d809281` | F06 |
| `webview-ui/src/characters/ui/pixelCanvas.ts` | `c570bffd712422fc8130c9ae0c33aeb43ea82c80` | F06 |
| `webview-ui/src/characters/ui/studio.ts` | `815583783ab3c2150230bce1c20934177832f36b` | F06 |
| `webview-ui/src/characters/wardrobe.ts` | `6d2d2bdd35888b71b515971ff93f78156f45810c` | F06 |
| `webview-ui/src/components/AgentCard.tsx` | `fe7be6e720b6cd8a7f7a3b1e75e209c651fd6723` | F11 |
| `webview-ui/src/components/AgentCardBar.tsx` | `82449d892429b10bd26f1fa7dd9485a281cb9022` | F11 |
| `webview-ui/src/components/AgentCardList.tsx` | `e55b618eb2a37382a6c6daf60bb9f67367bf31f3` | F11 |
| `webview-ui/src/components/BottomToolbar.tsx` | `95472e7199aa8236ff2603c1460df1c65b4f8307` | F11 |
| `webview-ui/src/components/ChangelogModal.tsx` | `e550bd6d1a15ab95d1777b171c18a8b0aa376a70` | F11 |
| `webview-ui/src/components/CharacterMugShot.tsx` | `ed982e8c4d46377685a5c4cdd0a2db0d6836712b` | F06/F07/F11 |
| `webview-ui/src/components/CharacterPicker.tsx` | `96d325100bb3e300829696fbefe4d97f65fd117c` | F06/F07/F11 |
| `webview-ui/src/components/ConnectionIndicator.tsx` | `805b2b1dde3c69d81f06672a5656e3d86c31307e` | F09 |
| `webview-ui/src/components/DebugView.tsx` | `ccc1f465d3777b65bfb79c870d5cb6eb3ef95c5e` | F11 |
| `webview-ui/src/components/DirectoryCharacterStrip.tsx` | `ea7b710df81527fb9ea8306e4208fded8bf0c3e7` | F05/F06 |
| `webview-ui/src/components/DirectoryCharactersField.tsx` | `8dbc69a8f3fa51090a922af32848cc9d6a65d442` | F05/F06 |
| `webview-ui/src/components/DirectoryModal.tsx` | `29318c52dd6bdc50441fb9282bf6a1f3921f9635` | F05/F06 |
| `webview-ui/src/components/EditActionBar.tsx` | `167f33ecabb947684fd37f4c083ecf75c27e701d` | F07 |
| `webview-ui/src/components/IntroBubble.tsx` | `3ecdac98e9e15be0eca5fe1f1ec848828ddee53a` | F03/F11 |
| `webview-ui/src/components/LaunchDrawer.tsx` | `a4367269738709c51c0f82bdd82ea801dcfb0091` | F04/F05/F11 |
| `webview-ui/src/components/LoadingScene.tsx` | `764d5b9eb0a3dea6c32979b7e95e6cc439f6ff9b` | F06/F07/F11 |
| `webview-ui/src/components/MigrationNotice.tsx` | `0aa1bd3190d5a50d7a20965d9b3250399a90e319` | F10/F11 |
| `webview-ui/src/components/MobileAgentBar.tsx` | `6fc6be39ffb350cfd8090e0252c89f9cb7c7a9e2` | F11 |
| `webview-ui/src/components/MobileKeyBar.tsx` | `d3a0d3f03d998577feacc056b6edf458ba456ddc` | F11 |
| `webview-ui/src/components/MobileTerminalPage.tsx` | `42f686b412cafc90b4164cf38431cc2a0f2fd26e` | F04/F05/F11 |
| `webview-ui/src/components/SettingsModal.tsx` | `ca9248f01ba8631a81b0489fcb152203f3b553d3` | F11 |
| `webview-ui/src/components/TerminalDrawer.tsx` | `a2cf945de98cf1ba9838d7fb7c7011ac5d68fd84` | F04/F05/F11 |
| `webview-ui/src/components/TerminalHideRibbon.tsx` | `54f35f46fb05adb34c75c6fddeca595f3dceffa9` | F04/F05/F11 |
| `webview-ui/src/components/TerminalPane.tsx` | `ae1cc4daca64ec437f283731e23629e6ecb66375` | F04/F05/F11 |
| `webview-ui/src/components/TerminalPaneStack.tsx` | `5862c638b345dfa430e91c084d7eb6110d543fcb` | F04/F05/F11 |
| `webview-ui/src/components/Tooltip.tsx` | `5e2305434b2eb22075dea27fccec0324a942bde6` | F11 |
| `webview-ui/src/components/VersionIndicator.tsx` | `ba5a0c3009bfb6f3028a4a5e786d5410eac5c4be` | F11 |
| `webview-ui/src/components/VisualColorPicker.tsx` | `f24cb4e20c3631ae740fa7c559d716b800213690` | F11 |
| `webview-ui/src/components/ZoomControls.tsx` | `7d3e17ed65d2e533b7e452b680c6f549eea947e5` | F11 |
| `webview-ui/src/components/cardBar.ts` | `76ac0818de593966b7c73ef60e0c11fde42470a4` | F11 |
| `webview-ui/src/components/directoryStrip.ts` | `fe4746c500da2a7ae091324e2f8232dd429655c9` | F11 |
| `webview-ui/src/components/introBubbleGeometry.ts` | `e8750b34e3459ee3d1ecc0493a473424b2898012` | F11 |
| `webview-ui/src/components/loadingSceneArt.ts` | `2d33cd9f1fad94103f20e22622c3dd58a88bba16` | F06/F07/F11 |
| `webview-ui/src/components/loadingSceneLayout.ts` | `a122bbff64ef37b31bbc3daf046a977b01ba0f9f` | F06/F07/F11 |
| `webview-ui/src/components/statusDot.ts` | `23c78e9f495dbcdfc9031f37f95776f8d337d9dc` | F11 |
| `webview-ui/src/components/ui/Button.tsx` | `0b04f4fef6ce11ef28cf18b19e05a491fe6432a1` | F11 |
| `webview-ui/src/components/ui/Checkbox.tsx` | `8688f09731c4456cd7984a29131ebe3df7639722` | F11 |
| `webview-ui/src/components/ui/ColorPicker.tsx` | `b4e28664298b0e09e1ec36e3b3292c7e6adaf6e1` | F11 |
| `webview-ui/src/components/ui/Dropdown.tsx` | `6bc0dbb17dbb81c7f390e8535a891827f4fd6d1a` | F11 |
| `webview-ui/src/components/ui/ItemSelect.tsx` | `f7fa506384023e46c99f0ae333a536c9bde1c25e` | F11 |
| `webview-ui/src/components/ui/MenuItem.tsx` | `db9a2cd11f5c48828b8cf75af1f284e70198a816` | F11 |
| `webview-ui/src/components/ui/Modal.tsx` | `527899e2657f222d4fd9c706d2414c35097ff364` | F11 |
| `webview-ui/src/components/ui/PickArea.tsx` | `6ac096760f5d741376aaa5f82e0ca7d5baa9f8d4` | F11 |
| `webview-ui/src/components/ui/PixelIcon.tsx` | `62cc03bdc5f29d020c6592b011c6353d5abe051e` | F11 |
| `webview-ui/src/components/ui/PixelInputText.tsx` | `94e7c2b2ed79e2831cdedd20ad3b835530860321` | F11 |
| `webview-ui/src/components/ui/PixelSvg.tsx` | `3eb7a942f1ea8d4a7a56d33e8629f3b0df1954a7` | F11 |
| `webview-ui/src/components/ui/PixelText.tsx` | `cd68c015f2b0711633e587a885a5a94c2613c607` | F11 |
| `webview-ui/src/components/ui/pickCanvas.ts` | `7e8bbee9c3a7d4709f6494e9c1d85ae30e60d823` | F11 |
| `webview-ui/src/components/ui/pixelFont.ts` | `61e380a9b24a55f20aa4d6676cb58e73de73223d` | F11 |
| `webview-ui/src/components/ui/pixelGrid.ts` | `503040e24020218b4bd198019fcc1101c4c5c891` | F11 |
| `webview-ui/src/components/ui/pixelIcons.ts` | `cc824e3123c1e78a4f0df461505904804a8d6c50` | F11 |
| `webview-ui/src/components/ui/pixelSnap.ts` | `93948494c9ea9f9feb519a49c89e5dfcfed007c0` | F11 |
| `webview-ui/src/components/ui/types.ts` | `f83803bc75e7e3fa75a5d32af352bf4974d4ba7d` | F11 |
| `webview-ui/src/components/useCardReorder.ts` | `42092b1e069eaa60df8e88f097ba48fa4e4cef0c` | F11 |
| `webview-ui/src/constants.ts` | `9580f95a5239485b5cb83a6ebe6c3b79010a19cc` | SHARED |
| `webview-ui/src/conversations/ConversationList.tsx` | `5f89f074a4e0bf4f60c926709b6cfd024fe7d94b` | F05 |
| `webview-ui/src/conversations/ConversationSearch.tsx` | `da5eb5efdd143572270909be52e680ae62f56b2c` | F05 |
| `webview-ui/src/conversations/ConversationSidebar.tsx` | `08cff2d2fa11c8cb452ea3cdce438ba687606065` | F05 |
| `webview-ui/src/conversations/recent.ts` | `1aa092943dbcb83621368e66f6f5ebc4c5a63e59` | F05 |
| `webview-ui/src/conversations/timeAgo.ts` | `8d02f7097b245b1e95face8d90756dee8281019a` | F05 |
| `webview-ui/src/conversations/useConversationSidebar.ts` | `1ce57afac2fb74b45f31238789c9f3313b355c6a` | F05 |
| `webview-ui/src/conversations/useConversations.ts` | `e360d9eb264502582c7a07f205fb0fc82910c8a3` | F05 |
| `webview-ui/src/hooks/drawerWidth.ts` | `4fa3b94f7e900af62e2eaafa26c4e6cb2257537f` | F11 |
| `webview-ui/src/hooks/introTourState.ts` | `f64a1f9c2c598f812360413f958783fe1d90c2c5` | F03/F11 |
| `webview-ui/src/hooks/launchLatch.ts` | `d2eb0688e7eb637bba834c4ef4c6e3e1d4148649` | F11 |
| `webview-ui/src/hooks/launchMenus.ts` | `fad1fcd3196423896663ae3d0b8f3649ae56e8ec` | F11 |
| `webview-ui/src/hooks/slideTransitions.ts` | `858df85c58b06c17d74c296ea31d9a5512e4d838` | F11 |
| `webview-ui/src/hooks/useBoxSize.ts` | `abdfb290c54dfeda4cb98c5adc332eb95c2d55c2` | F11 |
| `webview-ui/src/hooks/useDevicePixelRatio.ts` | `2aa6ee211e8f6a3082ae1d237dfd486ebc27ce04` | F11 |
| `webview-ui/src/hooks/useDirectoryEditor.ts` | `abf44c4dfc59fd57cdcc0193b31385a5e7bcebad` | F05/F06 |
| `webview-ui/src/hooks/useDismiss.ts` | `0910f0925e6afa283fed7ca25895ff19eea22e80` | F11 |
| `webview-ui/src/hooks/useEditorActions.ts` | `386b839a124ffad437c8a3cd9c3460e2826c0d00` | F07 |
| `webview-ui/src/hooks/useEditorKeyboard.ts` | `44ccc408d1a264b45e99cb2c1056650910d3c8c7` | F07 |
| `webview-ui/src/hooks/useExtensionMessages.ts` | `649025df90edef84d24c40556cee2ea007e15ccf` | F09 |
| `webview-ui/src/hooks/useFurnitureColorActions.ts` | `8fbaa9bc141aaf2daeabc809da7132e6b1e36519` | F07 |
| `webview-ui/src/hooks/useHoverPin.ts` | `ed9f946d644ba8133beaec95e307b95136127304` | F11 |
| `webview-ui/src/hooks/useIntroTour.ts` | `4fc18a2eef5bb2b73bcf6a4bf5facfc17d25a28d` | F03/F11 |
| `webview-ui/src/hooks/useIsMobile.ts` | `6325a2b4dceaba556eaf113e1121dce279b8e93e` | F11 |
| `webview-ui/src/hooks/useKeyboardViewport.ts` | `7263411c15fa91fef5f4e944ea938b214ea3293e` | F11 |
| `webview-ui/src/hooks/useLaunchActions.ts` | `88d01bb2f03bade7f4f8030e25a34e90687bfbca` | F04/F05/F11 |
| `webview-ui/src/hooks/useLongPress.ts` | `fb7c29dcdc42d2369d9237f654a2bb245aaa30d9` | F11 |
| `webview-ui/src/hooks/usePageBackground.ts` | `7bd272f4950a26b3908d4ae238ac9055459d44a6` | F11 |
| `webview-ui/src/hooks/usePresence.ts` | `141a990f9c8ac9047b621b11e86ced25af7c3dfc` | F11 |
| `webview-ui/src/hooks/useRosterLaunch.ts` | `4988aca1cecc1b3f2f94de7fb2530449af4e567a` | F04/F05/F11 |
| `webview-ui/src/hooks/useSlidePanel.ts` | `2cf4ab0013cae1d82615759e51844e9f02bb7b98` | F11 |
| `webview-ui/src/hooks/useTerminalDrawer.ts` | `2913c2331ad4bee5f127a249502a394bfb414980` | F04/F05/F11 |
| `webview-ui/src/loadingPreview.tsx` | `9cd3169706acf23a2b3ea4a7d92fdc8b41fc855b` | F13 |
| `webview-ui/src/main.tsx` | `223bbf51073edc73b9646be0e9618b11ea1ac250` | SHARED |
| `webview-ui/src/mobile/MobileMenu.tsx` | `24c49d3bebe365753451128e1c5dd35a845fe889` | F11 |
| `webview-ui/src/mobile/MobileShell.tsx` | `37b2f6d82b961a621a8a368f00a18d8446b75cd5` | F11 |
| `webview-ui/src/mobile/edgeSwipe.ts` | `37b4fbc95728f573cef28b8ae9c5792f32352652` | F11 |
| `webview-ui/src/mobile/keyboardViewport.ts` | `bd8d9e880ffefbef922d335b2b72abde520c01db` | F11 |
| `webview-ui/src/mobile/useEdgeSwipe.ts` | `3e79bdb28d92b7d4b158325f1a580cfa6a81d899` | F11 |
| `webview-ui/src/mobile/useMobileMenu.ts` | `785030b8168313d187efdebe413b8d4e9b699e6b` | F11 |
| `webview-ui/src/mobile/useMobileShell.ts` | `df344a615db0da415fade0267ed68c3b39791008` | F11 |
| `webview-ui/src/music/MusicPlayer.tsx` | `233414f5284f4f2491d545b1cda371b90a4694b7` | F12 |
| `webview-ui/src/music/RadioSettingsPanel.tsx` | `4e6855d7ae81c958b6991ff5f0948e4a66de94e7` | F12 |
| `webview-ui/src/music/VolumeControl.tsx` | `ce5ee838cb311e662cab34693cfc75821b65de05` | F12 |
| `webview-ui/src/music/composer.ts` | `4a40a45c0fa438a5afae526bb3d7128ecb705985` | F12 |
| `webview-ui/src/music/moods.ts` | `8c89b1734c0adc67194bcd090a0fa76da7aa6b04` | F12 |
| `webview-ui/src/music/musicEngine.ts` | `1017a20988fa1e92f215951e59d22d2b8cd7255f` | F12 |
| `webview-ui/src/music/playerFit.ts` | `d96d12bcbaecccdadc45125ae8876ee1f5e426d0` | F12 |
| `webview-ui/src/music/playerSheet.ts` | `2b11abaf76cdc5335da51cf5769c02b5d0c664f2` | F12 |
| `webview-ui/src/music/radioLift.ts` | `d0a4e3d5153d90f13f87a3c47e41c4d9b009d9be` | F12 |
| `webview-ui/src/music/rng.ts` | `9514237693b38badf449fd5b87500c257d19f6a2` | F12 |
| `webview-ui/src/music/songCode.ts` | `b0b42bddfbb41d89e4033d45619de7f94fda36fe` | F12 |
| `webview-ui/src/music/tuneNames.ts` | `54e382e0747a5bcf5d407db54faca2a40da0e0ee` | F12 |
| `webview-ui/src/music/useOfficeRadio.ts` | `81ce5a22c2220b0f4d429074844280628e94eb88` | F12 |
| `webview-ui/src/notificationSound.ts` | `f30c00d2463e79724e7d57ad56420d92b2625211` | F12 |
| `webview-ui/src/office/ContextBar.tsx` | `2c95d62668cd8b03206752b01f454855fbaea48f` | F07 |
| `webview-ui/src/office/colorize.ts` | `70496be0b26feb1805a140c5e3776588e810a66d` | F07 |
| `webview-ui/src/office/components/OfficeCanvas.tsx` | `108b79553473434202deb68d06979d3d632a5815` | F07 |
| `webview-ui/src/office/components/ToolOverlay.tsx` | `df2bc5c460e38597bb9f1503e1d992e0d5723091` | F07 |
| `webview-ui/src/office/components/index.ts` | `af03421b7c9d3a3f1415f0a5571629f8e802c306` | F07 |
| `webview-ui/src/office/components/officeCanvasCursor.ts` | `7192ca53bea50e4d0830da934a713986e6ae8706` | F07 |
| `webview-ui/src/office/components/useCanvasTouchGestures.ts` | `626b966e0777d6ffd4a2b162e3c485d631e4eece` | F07 |
| `webview-ui/src/office/contextGauge.ts` | `d7c029384a2ff6ce2eab002b0dad6f3d13525981` | F07 |
| `webview-ui/src/office/editor/EditorToolbar.tsx` | `a68edee76fabe00d7938f9428c4ad46e58bf9594` | F07 |
| `webview-ui/src/office/editor/editorActions.ts` | `18186c287beee8419577cbf087c164a7701c7cb5` | F07 |
| `webview-ui/src/office/editor/editorRenderState.ts` | `363b082b23b8582de6ad66ad65af01d6a0f92980` | F07 |
| `webview-ui/src/office/editor/editorState.ts` | `910d8142bf5d5d5724e9d69f17e2de5bb4f6ed4c` | F07 |
| `webview-ui/src/office/editor/index.ts` | `4494beb97b2cb1ec8a36b3eb35747b2f28293375` | F07 |
| `webview-ui/src/office/engine/blink.ts` | `01d27ae88f09d572b1944946ed43e823924ae1f6` | F07 |
| `webview-ui/src/office/engine/characters.ts` | `5704a7bd8640ac4ab80de5534135b04b5687767c` | F07 |
| `webview-ui/src/office/engine/existingAgents.ts` | `f23ff3f79f5fc6baf37f2915f8ff6abde107ce35` | F07 |
| `webview-ui/src/office/engine/gameLoop.ts` | `998ad08b7ed2ed55e8788cd52aa179333d45601c` | F07 |
| `webview-ui/src/office/engine/index.ts` | `463adee87a48dac7eaad70bc7586290113c86fbc` | F07 |
| `webview-ui/src/office/engine/matrixEffect.ts` | `5ce0add08ec716bf25f29af67c7bd2da39244dfd` | F07 |
| `webview-ui/src/office/engine/matrixEffectState.ts` | `28a94c827c73fe2554b7aa5176957d2b3cf19073` | F07 |
| `webview-ui/src/office/engine/officeState.ts` | `1afd778f4c72f1901ef91266e29a89f117e180c7` | F07 |
| `webview-ui/src/office/engine/petEntity.ts` | `7aa0e011a1f29b066ff847370344e9af18674232` | F07 |
| `webview-ui/src/office/engine/renderer.ts` | `ac7734937e5cf61cfef16b9710d4d1b0b7568bbb` | F07 |
| `webview-ui/src/office/engine/seatPlacement.ts` | `54c8752e5e19fcfa28fa0acf6c63cfe391088f15` | F07 |
| `webview-ui/src/office/engine/selectionButtons.ts` | `3544224cf54e5fb178004b13065b896aa0e07f1d` | F07 |
| `webview-ui/src/office/floorTiles.ts` | `8375997529e5bd8c7c8ef1d24f0a6e73fe8d753e` | F07 |
| `webview-ui/src/office/layout/exportLayout.ts` | `2c9ec6353e93ed8510c91cda9cfbfdf21e6a29f2` | F07 |
| `webview-ui/src/office/layout/furnitureCatalog.ts` | `727b7aa605cc201fbf562d9c985fda4186f0f2d2` | F07 |
| `webview-ui/src/office/layout/index.ts` | `f7c6ca993429c5a0f214f00bb7b5215f65796af5` | F07 |
| `webview-ui/src/office/layout/layoutSerializer.ts` | `efe078365e504dd924a43dd39d3bce60731d6ceb` | F07 |
| `webview-ui/src/office/layout/tileMap.ts` | `5b80cc0397cffc146a9f50e0a217cea403befc66` | F07 |
| `webview-ui/src/office/layout/workstations.ts` | `963de053e141e5288b381548b8164a911eaa96df` | F07 |
| `webview-ui/src/office/projection.ts` | `f900c4a07dcf4bd2b86bbc4700987eb6a1592e5c` | F07 |
| `webview-ui/src/office/sprites/carpetTiles.ts` | `cdaf0661f08e776409df866a3627d3cc7a71958e` | F07 |
| `webview-ui/src/office/sprites/index.ts` | `2d9205cced60816116a4ca534c7439c42bee8097` | F07 |
| `webview-ui/src/office/sprites/petSpriteData.ts` | `4608ecb0009397f69198bb33324dc6eb35105619` | F07 |
| `webview-ui/src/office/sprites/spriteCache.ts` | `5c320f910594b653afccf1b8b645136a6e82a731` | F07 |
| `webview-ui/src/office/sprites/spriteData.ts` | `3e5906c72510c368831b3599042ca97d234d9a93` | F07 |
| `webview-ui/src/office/toolUtils.ts` | `9ca01de477ee96577daaacfcd75a5afb1db5ac51` | F07 |
| `webview-ui/src/office/types.ts` | `00f3f3dc8735bb2ffae0b78c37b4b89aa17f4bc2` | F07 |
| `webview-ui/src/office/wallTiles.ts` | `694f2f965be03ec1623523ece2af1dda67288c5f` | F07 |
| `webview-ui/src/runtime.ts` | `39316cd1563dc344232832f90fb23c82dff4c0c4` | SHARED |
| `webview-ui/src/terminal/clipboard.ts` | `ef13774c9c7fda3d54b828df981e937f3f63ad66` | F04 |
| `webview-ui/src/terminal/clipboardInput.ts` | `edc8c394ff78d57bc12e8d62ee87f431def5ae1f` | F04 |
| `webview-ui/src/terminal/clipboardKeys.ts` | `821de1064338dce111baebeec1d9181d8aa1a47b` | F04 |
| `webview-ui/src/terminal/flowCopy.ts` | `ac2543f3fb4540c88edb0eb3b24e728be3514e86` | F04 |
| `webview-ui/src/terminal/hardWrap.ts` | `2103caa91dd81d3a9dfc7d17d958a1eaaaa2fadd` | F04 |
| `webview-ui/src/terminal/inputArea.ts` | `73bd454fc7a804e8c9dff9c6eb2f9cf852988301` | F04 |
| `webview-ui/src/terminal/linkProvider.ts` | `2c4f54e645ade5ed26ba27743806144b996480a8` | F04 |
| `webview-ui/src/terminal/selectionMath.ts` | `41afffed8a2481e631d6c968d5cd57427083b5c6` | F04 |
| `webview-ui/src/terminal/selectionOverlay.ts` | `8235a87cec24c281d6e4e7ca972dd0320033587d` | F04 |
| `webview-ui/src/terminal/terminalClient.ts` | `55336df6e5d593008c0f1c7d34c8d0d0c5ae3d10` | F04 |
| `webview-ui/src/terminal/terminalDom.ts` | `9ce6295d74eea875f74305520e617cf65cb674c4` | F04 |
| `webview-ui/src/terminal/terminalLinks.ts` | `aa5a2f0ddb166fe448d49bec5bb9be4accea0d9f` | F04 |
| `webview-ui/src/terminal/touchGesture.ts` | `245b94b166fe78d2eb8098ac58a01bd9b2a36e47` | F04 |
| `webview-ui/src/terminal/touchInput.ts` | `9d35d41762973ef5fbf369803a1d1c2df00617b4` | F04 |
| `webview-ui/src/testHooks.ts` | `e2f7fe210be54bd6448c7735b0baaf29dfe9ca32` | F13 |
| `webview-ui/src/touch/touchPrimitives.ts` | `d2d917653ed39a92d8b49e85e0e18a69c69158ae` | F11 |
| `webview-ui/src/touch/trackpad.ts` | `7098d01522eb4f56c22f3d6d80414ab824ace778` | F11 |
| `webview-ui/src/transport/index.ts` | `066cb0b06dd1c9a00c74dda27a21fe0c49e1b14a` | F09 |
| `webview-ui/src/transport/onReconnect.ts` | `030ae419587d5f3b69b78d74cf295811087e2bcd` | F09 |
| `webview-ui/src/transport/postMessageTransport.ts` | `f9b622f6bc28eb18b3bb7131e10c596ad7e68acd` | F09 |
| `webview-ui/src/transport/reconnectBackoff.ts` | `44dc5aac6b52a73f35700509036a248396e3cc20` | F09 |
| `webview-ui/src/transport/serverToken.ts` | `0ab778876c6f541005f2c38b11206d833a6468c4` | F09 |
| `webview-ui/src/transport/types.ts` | `e24da35d139a45ca7f8861b2a8e4547152f1a328` | F09 |
| `webview-ui/src/transport/webSocketTransport.ts` | `33008b95327f9e2a18e23aaf0f2060416c95aba9` | F09 |
| `webview-ui/src/usage/PixelHeart.tsx` | `218aa0fdf9083a829e467a43e6e14819e4f85acd` | F08 |
| `webview-ui/src/usage/UsageBars.tsx` | `c2d948a944f791dcb84a2f2dc2a941aa1e0e975c` | F08 |
| `webview-ui/src/usage/usageBarView.ts` | `b85fb9e51a42d4c590f18693a3bad20e1db113a0` | F08 |
| `webview-ui/src/usage/usageStore.ts` | `7330bf9bd856d32dfef20633f7dc391b4a2644e2` | F08 |
| `webview-ui/src/usage/useUsageBridge.ts` | `270909fcba42e615b95d6229b66d61b1224f9072` | F08 |

## 5. Findings and decision boundary

RCH-01 from initial evidence is now assigned BUILD-015 in the owning SCRIPTS-AUDIT.md (new package-required-artifact omission; preserve BUILD-001–014 and A-10). No actual artifact failure claimed. The ws manifest discrepancy is corrected in infrastructure/DEPENDENCIES.md; test consumers verified, exclusive usage not proven.

Next: use this matrix with the target architecture and explicit product decisions to select feature candidates. Before each actual removal, close that candidate's named reverse-consumer/symbol/host/config/test/compatibility gap; avoid a blanket repeat import review. Run controlled baseline build/metafile, package inventory, native platform, tests, SBOM/license and runtime verification only with separate authorization. Existing security PR #2 remains separate. No source modifications, tests, builds, lint, install, Knip, package or runtime operations.

## Appendix — preserved initial evidence

# Targeted Reachability & Dependency Audit — initial evidence checkpoint

**Historical draft session:** GOV-DEPMAP-005 (initial checkpoint, preserved below).
**Repository:** k41x0/k41-nexus-prototype, ID 1469538823.
**Source snapshot:** main@93975801a7792a7b3c03bef68e6c6159fa15548b; subsequent canonical main@d9f6d990956e64ddaf0d77b33abe7e0c20b8e3a0 (tree 438a5eef83718cedbc4588d7f795799b41c42ba7) differs only in EVIDENCE-LOG.md. PR #4 coverage ledger and PR #5 publication evidence merged and independently re-fetched. 805 blobs; tree complete. No non-documentation changes.

## Scope and method
Reuse GOV-DEPMAP-002/003/004, existing module ledgers, GOV-COVERAGE-001 and owning technical records. New question: which independent build, host, development and packaging entry points must be included before evaluating removal? Targeted source references only; no repository-wide import inventory repeated. A bounded lexical literal-import traversal was performed on two hook script roots (not an AST, compiler, tree-shaking or runtime reachability result). No application/test/build/lint/Knip/package execution or source modification.

## Entry point and indirect consumer matrix

| Source / config | Blob SHA | Evidence / reachability |
|---|---|---|
| esbuild.js | 450d0d3a1e2e194d47d5bb598c1669b9f3c33955 | 41–56 hook and statusline entries; 80–109 extension and non-watch build orchestration; 112–124 uninstall; 127–152 CLI external packages; 158–175 dev PTY host; 19–30 asset copy. |
| package.json | 66efe28fd2927466c5f8283c6e26fe63da427079 | 28–45 activation, extension main, CLI bin, shipping allowlist; 92–125 lifecycle/commands, including uninstall; 161–180 runtime and optional dependencies. |
| adapters/vscode/extension.ts | 6877b076b5a9f7117f78985a4923d19bf5f03b45 | 15–50 host activation, view and command registrations; independent host entry. |
| adapters/vscode/uninstall.ts | 14b92dd04d39a3c8c3f2968d078f17f1a0ab63b9 | 14–26 config, provider hook and usage bridge cleanup; external host invocation via npm manifest vscode:uninstall. |
| server/src/providers/hook/claude/bundledScripts.ts | 8a1cfbd2a22afa4af5b75dd68b7f399ebe091dcc | 14–44 copies dist/hooks/<name> into user hook directory and sets mode; no ordinary import needed from host runtime to the script entry. |
| server/src/providers/hook/claude/claudeHookInstaller.ts | 432a388420cd24b1b95e8d1a4c43564201d7b1fa | 7,14,261 copy helper and hook filename consumer. |
| server/src/providers/hook/claude/statusLineInstaller.ts | fff0d98da783de5c3507226b9a5f558fc1a11956 | 68–71,139 statusline copy path and refresh; opt-in usage feature. |
| server/src/providers/hook/claude/constants.ts | 8234ed3d7c131a1bb66066384553102efb4928cb | 9–21 filenames, legacy hook name retained for migration/removal. |
| server/src/cli.ts | 2ab60f30b17b856d17c68435337663aab000b7e7 | 126–151,232–266 optional dev PTY host dispatch; 289,382–426 shared asset cache/reload. |
| server/src/terminal/ptyHostMain.ts | 5be0b6debf80e2c292a25752252611d1f048b388 | 12–30 independent process entry; output built but not in package files. |
| server/src/terminal/ptyModule.ts | 958db26ea120353e8d3dea01b794fbf8a2f1c875 | 65–114 variable runtime module lookup, spawn availability probe (non-Windows); no native test performed. |
| server/src/constants.ts | e754918d72d2c64df3d9ae0aaa3e10dfbf013ced | 134 ordered optional PTY candidates; 177 PTY host output filename. |
| webview-ui/index.html | 723178f03fb4d89f2d75c0a0b78dd0704f2f9633 | 5,17,23,24–28,33 favicon/manifest/icons and main.tsx entry. |
| webview-ui/src/main.tsx | 223bbf51073edc73b9646be0e9618b11ea1ac250 | 1–23 CSS, App, DEV-guarded dynamic browserMock import; actual production elimination unverified. |
| webview-ui/loading.html | ba4178b911341971cb2d317bcb3ae0e93911bd46 | 6–12 dev-only preview entry. |
| webview-ui/src/loadingPreview.tsx | 9cd3169706acf23a2b3ea4a7d92fdc8b41fc855b | 2–12 shared CSS and LoadingScene consumer. |
| webview-ui/src/transport/index.ts | 066cb0b06dd1c9a00c74dda27a21fe0c49e1b14a | 8–47 selects host vs browser transport and dev vs real socket path. |
| webview-ui/vite.config.ts | b47531773bf6fea57fe6d46a6291133371aa56ea | 8–14 Node asset imports; 53–98 dev endpoints; 99–125 build metadata sidecars and output. |
| server/src/assetLoader.ts | 007702e339d613c02b6ddce12f6825637a2fe6da | 55–107 directory scan and manifest parsing, indirect assets; no asset-removal proof. |
| webview-ui/public/manifest.webmanifest | 15b9bcef86a7819667804adafae815f9c0c2dcbb | 11,16 PWA icon references; conventional browser probes also matter. |
| server/src/agentPersistence.ts | 0dcced81be9762d924ebed02aeea3c6c24ece0bf | 68,77,83 legacy directory and repeat migrations. |
| knip.json | 771ac82f19c17fc22e6879ed5bd7853925904f69 | 3–21 ignored tags, packages and files; 23–58 workspace scopes; not executed, effective plugin-derived roots unverified. |
| server/package.json | f3e7e63e1920d6804eec70c5104914c436269351 | 8–20 ws is devDependency in actual manifest; older infrastructure prose incorrectly places it in runtime dependency row. |
| server/__tests__/httpServerWs.test.ts | a442a04657a667e9e200fc711189ddb3cc32dce9 | 5 direct ws test consumer. |
| server/__tests__/terminalRoutes.test.ts | 13a15b625c3ec6adbd99fe49e3a8173e13d38696 | 17 direct ws test consumer. |

The ws declaration discrepancy is a documentation correction, not proof of exclusive test-only usage. Root Fastify dependencies are externalized by esbuild and explicitly protected in package contract comments. Do not remove. Development-only is not unused: browserMock, loading preview and detached PTY host depend on developer/product decisions. Persisted compatibility paths, host lifecycle hooks, generated contracts and assets must be evaluated independently of static import counts.

## Bounded literal reachability: Claude hook and statusline

Fetched seven unique modules at the post-publication canonical SHA, checked all blob SHAs against tree. Followed relative static value imports/exports and literal import/require calls with lexical matching; excluded type-only from traversal. No unresolved relative edge detected in the scan, no pending queue. External bare specifiers in scanned edges are Node built-ins. This is a lexical dependency approximation, not proof of complete compiler/runtime reachability or emitted bundle content.

| Module | SHA | Resolved local edges (source line) |
|---|---|---|
| server/src/providers/hook/claude/hooks/claude-hook.ts | 3b6b9b2c11c4aed1803b0373933882786c347555 | server/src/constants.ts (3), serverRegistry.ts (4) |
| server/src/providers/hook/claude/hooks/claude-statusline.ts | 7b001a1bfbc2d6653a5980026b22c56c6fddeeac | server/src/constants.ts (24), serverConfig.ts (25), claude/constants.ts (26), serverRegistry.ts (27) |
| server/src/constants.ts | e754918d72d2c64df3d9ae0aaa3e10dfbf013ced | core/src/constants.ts (79) |
| server/src/providers/hook/claude/hooks/serverRegistry.ts | eb960f3ea40e0646aef41b0f4bf197708e476105 | server/src/constants.ts (18), serverConfig.ts (19 type-only, 20 value) |
| server/src/serverConfig.ts | 0398c28c7a35ee7a7231e988174c074f4e8823d9 | server/src/constants.ts (1) |
| server/src/providers/hook/claude/constants.ts | 8234ed3d7c131a1bb66066384553102efb4928cb | none detected |
| core/src/constants.ts | 4da3ce4c4bfe12a95324fe8eb4fe468d4cf60ef7 | none detected |

Hook root reaches 5 modules including itself; statusline reaches 6 including itself; union 7. Shared four: server constants, registry, serverConfig and core constants. Deleting one feature does not authorize deleting those shared dependencies. Actual symbol-level usage, artifact reachability and dynamic behavior remain OPEN.

## New observation RCH-01 (local ID; proposed canonical BUILD finding after owner approval)

**Affected:** scripts/npm-package-contract.mjs (329175a73e3bb2653dd7d2ada401492ecf3b5d4a), lines 16–28,89–99; scripts/verify-vsix-package.mjs (ed4d2e5476cfc6c7d3a9ec5865ecc3ee1e4f4803), 11–17,39–48,53–77; scripts/verify-npm-package.mjs (599b60cff9b10a22d06404d2b08e0c723baead15),128–146,170–219; scripts/npm-package-contract.test.mjs (3ac82e5eabeab79799ca251f18829628198ff60f),18–42; manifest/build/consumer evidence above.

**Finding:** neither archive required-file list explicitly requires dist/hooks/claude-statusline.js or dist/uninstall.js (extension/ prefix for VSIX). Both are in package.json:41–42 and built from real entries; statusline installer copies the former and manifest vscode:uninstall invokes the latter. The inspected npm smoke asserts CLI/health/SPA/assets/default hook installation, not statusline/uninstall. VSIX smoke activates the extension, opens panel, and checks registry startup, not uninstall or usage bridge. Test fixture derives its valid files from the same list, and missing-hook test targets claude-hook.js. Missing statusline/uninstall artifacts can escape these specific checks. Actual artifact absence, build failure, and effect of any other verification are not established.

**Impact:** a packaging regression may disable optional usage bridge or uninstall cleanup without these inventory/smoke checks detecting it. Medium suggested severity; high confidence in specific omission, OPEN / SOURCE-VERIFIED / STATIC-FINDING; not runtime reproduced. Existing SCRIPTS-AUDIT, GHCI DEEP-AUDIT, BUILD-SYSTEM and related module records checked for overlap; no equivalent package-contract finding identified. Adapter uninstall runtime finding remains separate. Proposed closure: assert both required artifacts where supported, exercise missing-file negative fixtures, inspect actual npm/VSIX artifacts, validate install/uninstall in isolated authorized smoke. Do not change code during this audit.

## Historical remaining continuation (superseded by current section 5)

1. Complete entry-point-specific static reachability for VS Code extension, CLI, production UI, uninstall and detached PTY host. Reuse existing import inventory and reopen unchanged source only for this distinct closure question. Distinguish file vs symbol, value vs type, dev vs production, dynamic/host vs static and known versus uncertain resolution.
2. Group feature consumers (provider hooks, usage, terminal, conversations, office/editor, characters/assets, transport, persistence/migrations), then assess shared dependencies and removal impact. No deletion approved.
3. Cross-check build outputs, metafiles, tarballs, VSIX, native platform dependencies, SBOM/license, tests and runtime only on separate execution authorization. Preserve PR #2 and all open findings.

**Publication boundary:** initial reachability audit evidence is a draft checkpoint; PR #4 and #5 publish only coverage and publication verification. No new finding reserved in canonical records. Full reachability audit remains IN PROGRESS.

The initial appendix retains its historical wording, status and verification boundary. Current status and BUILD-015 ownership are defined above.
