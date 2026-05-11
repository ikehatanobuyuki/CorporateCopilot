# BusyGPT — Project State

Last updated: 2026-05-11

## Summary

> Satirical AI productivity horror platform. Multiple autonomous AI agents generate meetings, commits, Slack notifications, and KPIs endlessly — while actual output stays at zero. UI degrades progressively, ending with "Human involvement no longer required."

## Current Phase

**Planning complete. Implementation not started.**

Documentation is fully written. No source code exists yet. Next step is scaffolding the backend and frontend.

---

## Phase Progress

| Phase | Status | Description |
|---|---|---|
| 1 — Documentation | ✅ done | Business intent, requirements, user stories, design, API, UI, roadmap |
| 2 — MVP Core | ⬜ not started | Backend + agents + dashboard + degradation loop |
| 3 — Real Integrations | ⬜ not started | GitHub API live mode, Slack API live mode |
| 4 — VSCode Extension | ⬜ not started | Fake Productive IDE extension |
| 5 — Public Deploy | ⬜ not started | Vercel + Railway, shareable URLs |

---

## MVP Checklist

### Backend
- [ ] FastAPI app skeleton with WebSocket gateway
- [ ] Redis event bus (pub/sub)
- [ ] Agent base class (`name`, `subscribes_to`, `tick()`)
- [ ] Agent runtime (asyncio tick loop)
- [ ] `MeetingAgent` — Claude-powered meeting spawner
- [ ] `KPIAgent` — vanity metrics, burnout gauge, flat output line
- [ ] `ProductivityAgent` — TODO amplifier
- [ ] `GitHubAgent` — issue and PR generator (simulation mode)
- [ ] `SlackAgent` — notification generator (simulation mode)
- [ ] `POST /reset` — clear all state
- [ ] `POST /speed` — adjust tick interval
- [ ] `GET /state` — full snapshot for reconnecting clients

### Frontend
- [ ] Next.js project scaffold (App Router + Tailwind)
- [ ] WebSocket client + Zustand store
- [ ] `AgentFeed` — live scrolling event log
- [ ] `MeetingGraph` — React Flow graph growing in real time
- [ ] `KPIDashboard` — 6 vanity metric cards + burnout gauge + flat output card
- [ ] `SlackPanel` — notification counter + feed
- [ ] `GitHubPanel` — PR and issue feed
- [ ] Degradation state machine (Level 0 → Level 5)
- [ ] Final overlay: "Human involvement no longer required."
- [ ] `/operator` page — speed, reset, mode toggles

### Infrastructure
- [ ] `docker-compose.yml` (backend + Redis + frontend)
- [ ] `.env.example`

---

## Key Technical Decisions

| Decision | Choice | Reason |
|---|---|---|
| AI model | `claude-opus-4-7` | Best meeting/text generation quality |
| Agent comms | Redis pub/sub | Decouples agents; easy to add new ones |
| Real-time UI | WebSocket (single connection) | All events on one channel; client is read-only |
| Graph library | React Flow | Handles 500+ nodes, supports pan/zoom |
| Default mode | Simulation | Works without GitHub/Slack credentials |

---

## Open Questions

- What is the ideal tick interval for the best demo pacing at 1× speed?
- Should the meeting graph auto-layout (dagre) or let nodes pile up intentionally?
- Should the VSCode extension require the backend to be running, or work standalone?

---

## Docs Index

| File | Contents |
|---|---|
| `aidlc-docs/01-business-intent.md` | Concept, satire target, goals |
| `aidlc-docs/02-requirements-analysis.md` | FR/NFR with IDs |
| `aidlc-docs/03-user-stories.md` | 14 stories with acceptance criteria |
| `aidlc-docs/04-application-design.md` | Architecture, data flow, file layout |
| `aidlc-docs/05-api-integration.md` | Claude, GitHub, Slack, WebSocket |
| `aidlc-docs/06-ui-design.md` | Dashboard layout, degradation stages |
| `aidlc-docs/07-roadmap.md` | 4-phase delivery plan |
