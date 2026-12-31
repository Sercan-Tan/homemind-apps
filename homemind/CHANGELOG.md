# Changelog

## 1.2.0

### Highlights
- **Home topology & entity resolution:** Expanded `HomeTopologyGraph` and `EntityReferenceResolver` for more accurate area/device/entity matching across natural-language references and follow-up turns, alongside stronger `HomeProfileQueryService` and `TextNormalizer` handling.
- **Epistemic verification & evidence freshness:** Strengthened `EpistemicVerificationGate`, `EvidenceEnvelope`, and `StaleSensorDetector` to better verify tool-backed claims, detect stale sensor readings, and guard control actions against unverified state.
- **Safe multi-step planning & orchestration:** Enhanced `MultiIntentPlanOrchestrator`, `PlanStepExecutor`, `PlanStep`, and `UnifiedConversationOrchestrator` with safer multi-step execution, improved failover handling in `AiFailoverManager` / `SemanticLlmClient`, and stricter idempotency/action logging in `HaActionLog`.
- **Context & durable memory continuity:** Added `ExtractDurablePreferenceJob` and refined `ConversationStateFrameBuilder`, `FourLayerContextAssembler`, `WorkingSetAssembler`, `CompactConversationSummaryJob`, `MemoryLifecycleService`, and `MemoryRetrievalService` for cleaner cross-turn context and preference retention.
- **Analytics & capability tool improvements:** Updated `CohortAnalyticsService`, `CompareAndRankMetricsTool`, `AnalyzeEntityHistoryTool`, `DiscoverHomeCapabilitiesTool`, `QueryHomeEventsTool`, and `CompositeConditionEvaluator` for more reliable comparisons, discovery, event querying, and composite condition evaluation.

## 1.1.0

### Highlights
- **Safe incremental AI streaming (Web SSE):** Routed eligible general conversation and verified read-only synthesis responses through `AiChatGateway::streamChat()` with real-time SSE emission, proper output-buffer flushing, Apache/FastCGI chunk padding, provider failover, cancellation, and single-write final persistence while keeping mutations, refusals, unverified responses, and Telegram buffered.
- **Smart-home analytics & energy accuracy:** Fixed multi-area temperature comparisons so every explicitly requested area is preserved without substituting unrelated rooms; distinguished daily consumption meters, lifetime cumulative counters, and subordinate devices to prevent overcounting and undercounting; separated live household power (`W`) from subordinate readings and historical stats; excluded monthly/yearly counters from daily comparisons; added historical lighting on-duration with group deduplication; and fixed December 31 / month-boundary budget calculations.
- **Device discovery, availability & camera classification:** Distinguished physical device availability from optional/diagnostic/config entities using authoritative metadata; separated camera availability from stream activity and excluded non-camera navigation maps (e.g., robot floor maps); excluded personal mobile/tablet devices and software integrations from ordinary unavailable-device summaries while keeping unassigned physical devices grouped cleanly; and unified global and area-scoped discovery filtering.
- **Authoritative control, boiler status & idempotency:** Added state pre-checks so already-in-target-state commands (e.g., closing already-closed curtains) skip unnecessary service calls while supporting mixed-state partial control and post-command verification; resolved boiler operation status from its authoritative `switch` actuator rather than thermostat HVAC mode; localized Home Assistant service names (`turn_on`, `turn_off`, `open_cover`, etc.) into natural Turkish/English action descriptions; and fixed standalone state filters (`on`/`off`/`unavailable`/`unknown`) and broad home-overview routing.
- **Analytical follow-up context & entity naming:** Preserved ranked items, remaining items, unique excluded entities, and exclusion reasons across follow-up turns in `ConversationStateFrame` for both Web and Telegram; deduplicated excluded entities consistently with `excluded_count`; and ensured ordinary Turkish/English responses use canonical device/area display names instead of raw `entity_id` values.
- **Home overview evidence integrity:** Clearly separated entity availability counts from physical device availability, distinguished household power from subordinate readings, and only reported anomaly analysis when actually executed with evidence.
- **UI & UX improvements:** Replaced manual Edit Model inputs with the searchable model selector (and fixed its viewport/modal dropdown positioning); introduced a compact, icon-backed, keyboard-accessible `ModelCapabilitySelector` component in both Add Model and Edit Model modals; localized timestamps in Integration Usage & Health failover history and Device History using configured timezone/date/time settings; and fixed sidebar active-state matching between Devices & Areas and Device History.

## 1.0.2

### Hotfix
- **Missing Laravel language dictionaries in Docker image:** Added `COPY lang ./lang` and a build-time dictionary verification check (`ui.php`, `homemind.php`, `flash.php` for both `tr` and `en`) to the Home Assistant app `Dockerfile`, resolving raw translation keys displayed in the UI (`settings.title`, `nav.group_assistant`, etc.) and restoring backend flash/validation/console translations in `v1.0.1` production images.
- **Defensive Inertia translation sharing:** Updated `HandleInertiaRequests` to guarantee `uiTranslations` always resolves to a nested array (with `app.fallback_locale` fallback) and never sends a raw `'ui'` string to the frontend.

## 1.0.1

### Fixes and Improvements
- **Multilingual localization (Turkish & English):** Added comprehensive UI, flash, validation, and console localization with `preferred_locale` support across application settings, components, controllers, services, and commands, including English weather follow-up detection (`WeatherQueryService`).
- **SD-card durability & database write-load optimizations:** Throttled `home_assistant_connections.last_event_at` updates (default 45s), omitted unchanged `attributes` JSON rewrites and pure timestamp-only updates on `ha_entities`, coalesced diagnostic/config attribute jitter (default 60s), eliminated duplicate `managed_services` watchdog polling, and bounded steady-state service status refreshes (default 300s).
- **Log rotation & tmpfs heartbeats:** Switched default Home Assistant app logging to `daily` (14-day retention), capped Supervisor log backups (`backups=2`), and moved scheduler/watchdog heartbeat files to `/run/homemind` (tmpfs).
- **Bounded operational data retention:** Added daily chunked `homemind:data-prune` cleanup (`ha_action_logs` 180d; `task_executions`, `task_notifications`, `service_events`, `channel_deliveries` 90d) that preserves pending, active, unresolved, and unread records while leaving `messages`/`conversations` untouched by default.
- **Backup & recovery hardening:** Made first-install `.env` creation atomic, added non-destructive `APP_KEY` validation (fail-fast without auto-regeneration on existing installations), added read-only `redis-check-aof` preflight on startup, and excluded regenerable `storage/app/pids/**` and `storage/app/locks/**` from cold backups.
- **Reliability fixes:** Fixed missing `HomeAssistantControlService` import in `ManageScheduledTasksTool` affecting conditional temperature alerts and multi-intent plans, and added `docs/STORAGE_DURABILITY.md` backup/restore documentation.

## 1.0.0

### Highlights
- **Cognitive pipeline & unified capability architecture:** Promoted the cognitive pipeline (`HOMEMIND_COGNITIVE_PIPELINE_PRIMARY=true`) to the primary production execution path with unified Web/Telegram pre-AI handling (`ConversationTurnEngine`), multi-intent planning (`MultiIntentPlanOrchestrator`), and 10 standardized capability tools covering device control, discovery, history, cohort comparisons, events, anomalies/correlations, scheduled tasks, memory, external knowledge, and grounded web search.
- **Temporal analytics, baselines & anomaly detection:** Added `HaStateEvent` state-transition archiving with scheduled pruning, 15-minute `BaselineComputationJob` baseline updates, `CrossEntityCorrelationService`, time-bucket aggregation, energy (`kWh`) vs. power (`W`) metric separation, and `StaleSensorDetector` end-to-end freshness awareness.
- **Topology-aware resolution & performance:** Introduced `HomeTopologyGraph` with inverted token indexing, `EntityReferenceResolver`, and live state hydration in `FourLayerContextAssembler`, reducing Tier-0 query latency and SQL overhead while keeping device mutations strictly gated by `ServiceSecurityPolicy` and `EpistemicVerificationGate`.
- **Reliability, memory & task hardening:** Improved multi-provider planner compatibility and `invalid_schema` failover, Gemini dynamic argument handling, conditional task normalization (`CompositeConditionEvaluator` with `AND`/`OR` and `for_minutes`), safe memory preference/deletion flows, multi-device clarification context preservation, and `binary_sensor` trigger counting.
- **Home Assistant first-run documentation:** Added a structured English `DOCS.md` information page covering capabilities, example commands, setup options, Home Assistant and AI provider configuration, privacy/data processing, and a getting-started guide.
- **General availability (`stage: stable`):** Marked the Home Assistant App as `stable` for `aarch64` and `amd64`.

## 0.1.7

### Fixes and Improvements
- **Home Assistant `hidden_by` visibility sync & human-friendly state labels**: Automatically hide entities in HomeMind when marked `hidden_by` in Home Assistant and auto-restore them when unhidden unless a manual HomeMind visibility preference (`entity_visibility`) exists; consistently format raw HA states (`on`, `off`, `unavailable`, `unknown`) into localized human-readable labels across smart home queries, device summaries, and task responses.
- **Word-boundary area deduplication in entity display names**: Updated `EntityDisplayNameResolver` to match area names at word boundaries anywhere within the entity name (e.g. `Akıllı Perde - Çocuk Odası`, `Clean Oturma Odası`) instead of only at the start, eliminating embedded area name duplication across all 730 live entities.

## 0.1.6

### Fixes and Improvements
- **Entity visibility management & grouped lighting source-of-truth**: Added HomeMind-level entity hiding (`PATCH /home-profile/entities/visibility`) with sync-persistent `entity_visibility` records, a `Hidden` tab for one-click restoration, exclusion from smart home queries/summaries/aggregations without disabling entities in Home Assistant, and verified grouped/template light handling when child switches are hidden.
- **Standardized entity display naming & independent entity aliases**: Added `EntityDisplayNameResolver` to consistently format user-facing entity names as `Area + Friendly Name` with boundary overlap and consecutive duplicate cleanup across chat, tasks, events, and devices; introduced entity-level aliases (`POST/DELETE /home-profile/entities/aliases`) isolated from physical device aliases with conflict detection and instant UI updates.
- **Persistent revocable sessions & Home Assistant Ingress fixes**: Increased default session lifetime to 30 days (`43200` minutes), added encrypted rotating `homemind_persistent` cookies with server-side revocation on logout/password reset/deactivation, and fixed `TrustProxies` and `ResolveIngressPath` post-login/Inertia redirects under cached config and Ingress proxies.
- **Contextual task editing, personal day boundary & smart home query fixes**: Added configurable `day_boundary` (default `04:00`) for midnight-spanning relative dates (`bugün`/`yarın`/`öbür gün`), improved contextual task device/schedule corrections with human-friendly task action controls, and fixed Turkish possessive area temperature queries, contextual follow-ups, and home average temperature matching.

## 0.1.5

### Features and Improvements
- **External Knowledge Engine (Weather, Currency, Recipes, Web Search)**: Added provider-independent `ExternalKnowledgeOrchestrator` with Open-Meteo current/forecast/historical weather, Frankfurter deterministic currency conversion & historical rates, AI-first & TheMealDB recipe generation, and SearXNG / native AI web search (`Auto`, `HomeMind Search`, `AI Provider Search`) with SSRF & prompt-injection protections.
- **Unified Web Search Strategy & Presentation**: Added dedicated Web Search settings tab with drag-and-drop provider/model prioritization, optional AI evaluation with separate evaluation model selection, zero-AI deterministic source cards when evaluation is disabled, single coherent AI-evaluated answers with hostname-only source badges across Web & Telegram, and context-aware freshness labels (`Güncel Bilgi`, `En Güncel Sürüm Doğrulandı`, `Güncellik Sınırlı`, `Tarih Doğrulanamadı`).
- **Centralized Monthly AI Spending Limits & Accounting**: Audited and hardened all AI execution paths (`ChatController`, `UnifiedMessagePipeline`, `SemanticLlmClient`, `NativeAiWebSearchService`) with `Cache::lock` concurrent budget reservations, fail-closed limit enforcement, and unified telemetry cost tracking.
- **External Services Health & UI Refinements**: Added dynamic External Services Health monitoring under System & Services, separated integration credentials into Integrations, and refined Devices & Areas (`Unavailable` tab, multi-entity display, `Alarm` role) and Tasks/Events tab navigation.

## 0.1.4

### Fixes and Improvements
- **NVIDIA NIM & AI provider reliability**: Updated the default NVIDIA NIM model to `nvidia/nemotron-3.5-lightning-30b-a3b`, improved HTTP `504`/`503` timeout and connection error classification, propagated per-model streaming timeouts, separated API connectivity from model inference health, and cleared stale model errors on successful inference tests.
- **Unified capability-aware reasoning policy**: Added `AiReasoningPolicy` (`auto`, `off`, `low`, `medium`, `high`) across Gemini, NVIDIA Nemotron, Groq, OpenRouter, OpenAI, xAI, Anthropic, and Ollama; disabled reasoning for internal intent/memory/task extraction calls, applied a 12s classification timeout, eliminated redundant `semantic_intent` calls, and reduced disconnected Home Assistant query latency.
- **Redesigned AI Providers UI & official model naming**: Switched to full-width vertical provider sections with hairline model rows, centered connection/model detail/edit dialogs, contextual action menus, clickable provider/model areas, and official API/catalog model display names without synthetic formatting.
- **Conversation stability, memory & UI polish**: Fixed contextual area-switching smart home queries, normative preference recall, canonical memory normalization/repair migrations, scheduled task capability checks, standardized `KpiStrip`/`KpiCard` stats, and chat offline status badges.

## 0.1.3

### Fixes and Improvements
- **Centralized maintenance & startup lifecycle**: Added `MaintenanceLifecycleService` to suppress misleading outage notifications and false failures during planned restarts, upgrades, and bounded startup grace periods while preserving genuine failure reporting and historical diagnostic logs.
- **Queue worker `[BOOT]` log & startup Telegram polling reconciliation**: Fixed `QueueWorkerHealthChecker` to evaluate runtime errors only after the latest `[BOOT]` marker, and added `ServiceManager::reconcileConfiguredServices()` so enabled Telegram bots automatically start `telegram-poller` after container restarts or upgrades.
- **Planned restart & health descriptions**: Prevented `SIGTERM`/`SIGINT` planned stops from recording Home Assistant connection error events and aligned service health descriptions with actual runtime behavior.
- **Microphone availability & secure context dialog**: Added secure-context (`HTTPS` / `localhost` / Ingress), permission, and audio hardware detection when clicking the chat microphone button, presenting a localized guidance dialog with Telegram voice messaging as an alternative on insecure HTTP connections.
- **Contextual memory deletion**: Added `memory_delete` intent routing (`MemoryIntentRouter::handleMemoryDeletion()`) to resolve recently saved or discussed memories, request clarification when ambiguous, enforce user isolation, invalidate caches, and confirm only after verified deletion.
- **Redesigned Devices & Areas hierarchy & localized domains**: Separated **Areas**, **Devices**, **Entities**, and **Roles & Aliases** tabs, grouped entities under their parent Home Assistant devices while preserving standalone and logical devices, added inline role/alias/notes editing in device details, and replaced raw domain keys with localized labels while keeping technical keys as secondary muted text.

## 0.1.2

### Fixes and Improvements
- **Automatic Telegram polling lifecycle**: Saving, enabling, disabling, or updating Telegram webhook settings now automatically starts or stops the `telegram-poller` background service without manual intervention.
- **Punctuation-invariant smart home queries**: Trailing punctuation (`.`, `?`, `!`, etc.) is stripped before query routing and execution so identical smart home queries produce consistent results.
- **Strict unverified control claim prevention**: Both streamed and non-streamed responses buffer unverified output whenever device control tools are active, completely blocking false success claims when control fails, partially fails, or no control tool was invoked.
- **Real-time Telegram inbound message sync**: Inbound Telegram text and voice user messages now broadcast via `ChatMessageCreated` with channel and attachment metadata so they appear in the web conversation without refreshing.
- **Language-agnostic STT preference handling**: Speech settings now default `auto_detect_language` to `false` so the user's configured preferred language is passed directly to the STT provider without restricting other languages or non-Latin scripts when auto-detection is enabled.
- **Timezone-aware service logs and boot markers**: Background service commands and container boot scripts emit ISO-8601 timezone-aware timestamps and `[BOOT]` separators across restarts and version upgrades.

## 0.1.1

### Fixes and Improvements
- **Home Assistant WebSocket stability**: Fixed `ping`/`pong` response correlation and added a 5-minute full-discovery cooldown on rapid reconnects to avoid unnecessary full inventory refreshes.
- **Home Assistant OS Ingress compatibility**: Fixed the post-login `404: Not Found` redirect, fixed the model selector dropdown closing prematurely inside dialogs, and centralized clipboard copy handling with an Ingress/iframe-compatible fallback.
- **Fresh installation behavior**: Stopped automatically creating default AI providers or Ollama configurations on fresh installs while keeping local smart home control and scheduled tasks fully functional without an AI provider.
- **Intent resolution and control verification**: Routed personal temperature preferences to memory, added typo normalization for contextual follow-up commands, and enforced actual device state verification before reporting control success.
- **Queue metrics and local query speed**: Separated Redis `ready`, `delayed`, and `reserved` queue counts and reduced unnecessary database queries and Eloquent hydrations during local smart home queries.
- **Telegram and container startup**: Enabled automatic channel activation when saving a new bot token, prevented `telegram-poller` `spawn error` and transient API crashes, waited for MariaDB readiness before starting `ha-listener`, fixed the `s6-overlay` `user2` warning, and secured the `supervisord` Unix socket with a per-boot password.

## 0.1.0

- Initial Home Assistant App (`aarch64` and `amd64`) release.
- Added Ingress, MariaDB, Redis, Laravel Reverb, SSE chat streaming, and persistent `/data` storage support.
