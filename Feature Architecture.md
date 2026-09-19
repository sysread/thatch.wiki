# Feature Architecture

Per-feature architecture docs for thatch. Each doc covers what the feature
does, how it works, how it interacts with other features, and the source
files that implement it.

For the monolithic architecture overview, see
[[Developer Guide|../README.md]]. For hook configuration and concrete artifact
paths, see [[Dev Setup And Hooks|../setup-and-hooks.md]]. For feature
parity across hosts, see [[Dev Mcp Parity|../mcp-parity.md]]. For the skill
system, see [[Dev Skills|../skills.md]]. For non-obvious invariants, see
[[Dev Gotchas|../gotchas.md]].

## Docs

| Doc | Feature |
|-----|---------|
| [[Dev Features Memory Store|memory-store.md]] | Persistent memory store (CRUD, search, embeddings, stores, branches) |
| [[Dev Features Multi Host|multi-host.md]] | Three-host architecture (opencode, Claude Code, Cursor) |
| [[Dev Features Extraction|extraction.md]] | Extraction pipeline (buffering, child sessions, nudge escalation, file-backed queue) |
| [[Dev Features Nudge Pipeline|nudge-pipeline.md]] | Per-message nudge pipeline (extraction, recall, prediction, behavior tiers) |
| [[Dev Features Prediction Engine|prediction-engine.md]] | Prediction engine (user decision model, Bayesian confidence, auto-fire) |
| [[Dev Features Behavior Engine|behavior-engine.md]] | Behavior engine (LLM self-discipline rules, ham/spam, auto-fire) |
| [[Dev Features Hygiene|hygiene.md]] | Hygiene system (duplicate, stale, orphaned branch signals) |
| [[Dev Features Deduplication|deduplication.md]] | Deduplication system (find pairs, verdict lifecycle) |
| [[Dev Features Commands|commands.md]] | Slash commands (on-demand actions from shared prompt cores, wrap-ups, host sync) |
| [[Dev Features Sideband|sideband.md]] | Sideband IPC (Unix socket for MCP host hook processes) |
| [[Dev Features Compaction Recovery|compaction-recovery.md]] | Compaction recovery (opencode compaction hooks) |
| [[Dev Features Session Lifecycle|session-lifecycle.md]] | Session lifecycle management (opencode events, child tracking, wrap-up commands) |
| [[Dev Features Watchers|watchers.md]] | Event-driven notifications (in-memory registry, background poller, PR watching) |
| [[Dev Features Cross Session Chat|cross-session-chat.md]] | Cross-session chat (shared SQLite directory and inbox, per-process wake-up delivery) |
| [[Dev Features Notifications|notifications.md]] | Out-of-band notification (banner + voice) and the user config file |
| [[Dev Features Setup|setup.md]] | Setup system (markers, checkSetup, auto-refresh, binary resolution) |
| [[Dev Features Cli|cli.md]] | CLI (subcommands, environment variables) |
| [[Dev Features Database|database.md]] | Database (schema, migrations, WAL) |
| [[Dev Features Qa System|qa-system.md]] | QA system (automatable vs live, mise tasks) |
| [[Dev Features Cicd|cicd.md]] | CI/CD (CI pipeline, OIDC publishing, release helper) |
