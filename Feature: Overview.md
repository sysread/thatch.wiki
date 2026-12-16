# Feature Architecture

Per-feature architecture docs for thatch. Each doc covers what the feature
does, how it works, how it interacts with other features, and the source
files that implement it.

For the monolithic architecture overview, see
[../README.md](Developer-Guide). For hook configuration and concrete artifact
paths, see [../setup-and-hooks.md](Setup-And-Hooks). For feature
parity across hosts, see [../mcp-parity.md](Mcp-Parity). For the skill
system, see [../skills.md](Skills). For non-obvious invariants, see
[../gotchas.md](Gotchas).

## Docs

| Doc | Feature |
|-----|---------|
| [memory-store.md](Feature%3A-Memory-Store) | Persistent memory store (CRUD, search, embeddings, stores, branches) |
| [multi-host.md](Feature%3A-Multi-Host) | Three-host architecture (opencode, Claude Code, Cursor) |
| [extraction.md](Feature%3A-Extraction) | Extraction pipeline (buffering, child sessions, nudge escalation, file-backed queue) |
| [nudge-pipeline.md](Feature%3A-Nudge-Pipeline) | Per-message nudge pipeline (extraction, recall, prediction, behavior tiers) |
| [prediction-engine.md](Feature%3A-Prediction-Engine) | Prediction engine (user decision model, Bayesian confidence, auto-fire) |
| [behavior-engine.md](Feature%3A-Behavior-Engine) | Behavior engine (LLM self-discipline rules, ham/spam, auto-fire) |
| [hygiene.md](Feature%3A-Hygiene) | Hygiene system (duplicate, stale, orphaned branch signals) |
| [user-model-bundle.md](Feature%3A-User-Model-Bundle) | User-model bundle (portable export/import of the global-store user model: builder, tombstone-guarded merge, re-embed on model mismatch) |
| [deduplication.md](Feature%3A-Deduplication) | Deduplication system (find pairs, verdict lifecycle) |
| [commands.md](Feature%3A-Commands) | Slash commands (on-demand actions: prompt cores and skill couchings, wrap-ups, host sync) |
| [sideband.md](Feature%3A-Sideband) | Sideband IPC (Unix socket for MCP host hook processes) |
| [compaction-recovery.md](Feature%3A-Compaction-Recovery) | Compaction recovery (opencode compaction hooks) |
| [session-lifecycle.md](Feature%3A-Session-Lifecycle) | Session lifecycle management (opencode events, child tracking, wrap-up commands) |
| [watchers.md](Feature%3A-Watchers) | Event-driven notifications (in-memory registry, background poller, PR watching) |
| [cross-session-chat.md](Feature%3A-Cross-Session-Chat) | Cross-session chat (shared SQLite directory and inbox, per-process wake-up delivery) |
| [notifications.md](Feature%3A-Notifications) | Out-of-band notification (banner + voice) and the user config file |
| [setup.md](Feature%3A-Setup) | Setup system (markers, checkSetup, auto-refresh, binary resolution) |
| [doctor.md](Feature%3A-Doctor) | Environment diagnostics (the read-only doctor command and its check engine) |
| [cli.md](Feature%3A-Cli) | CLI (subcommands, environment variables) |
| [database.md](Feature%3A-Database) | Database (schema, migrations, WAL) |
| [qa-system.md](Feature%3A-Qa-System) | QA system (automatable vs live, mise tasks) |
| [cicd.md](Feature%3A-Cicd) | CI/CD (CI pipeline, OIDC publishing, release helper) |
