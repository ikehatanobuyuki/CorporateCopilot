# Application Design

## System Overview

BusyGPT has three layers: a Next.js frontend, a FastAPI backend with a WebSocket gateway, and an agent runtime that runs Claude-powered agents on a tick loop. Agents communicate via a Redis pub/sub event bus. The frontend receives all events over a single WebSocket connection and updates state in real time.

```
Browser (Next.js)
      │
      │  WebSocket
      ▼
FastAPI  ─────────────────  Redis pub/sub
  │  WebSocket gateway           │
  │                              │
  │                    ┌─────────┴──────────┐
  │                    │                    │
  │             Agent Runtime         Agent Runtime
  │             MeetingAgent          GitHubAgent
  │             SlackAgent            KPIAgent
  │             ProductivityAgent
  │
  └── REST API (reset, speed control, config)
```

---

## Frontend Architecture

**Stack:** Next.js 14 (App Router) · Tailwind CSS · React Flow · Recharts · Zustand

### Key Pages

| Route | Purpose |
|---|---|
| `/` | Main dashboard — the primary demo screen |
| `/graph` | Full-screen meeting graph (also embedded in dashboard) |
| `/operator` | Demo operator controls (speed, reset, integration toggles) |

### Component Hierarchy

```
DashboardPage
  ├── AgentFeed          — live scrolling event log
  ├── MeetingGraph       — React Flow graph of meetings
  ├── KPIDashboard
  │     ├── MetricCard × 6    — upward sparklines
  │     ├── BurnoutGauge       — red rising indicator
  │     └── ActualOutputCard   — flatline at zero
  ├── SlackPanel         — notification counter + feed
  ├── GitHubPanel        — PR and issue feed
  └── DegradationOverlay — applied progressively via CSS class progression
```

### Degradation State Machine

The UI degradation is driven by a `degradationLevel` value (0–5) stored in Zustand, incremented by the WebSocket event stream.

| Level | Trigger | Visual effect |
|---|---|---|
| 0 | Initial | Clean, all whites and greys |
| 1 | 10 agent events | Notification badge appears, minor flicker |
| 2 | 50 events | TODO counter animation speed increases |
| 3 | 100 events | Warning banners, red accents spread |
| 4 | 200 events | Layout elements begin overlapping, font-weight creep |
| 5 | 300 events | Full-screen "Human involvement no longer required." overlay |

---

## Backend Architecture

**Stack:** Python 3.11 · FastAPI · WebSocket · Redis (pub/sub + state) · asyncio

### Entry Points

| Path | Description |
|---|---|
| `GET /ws` | WebSocket connection — streams all agent events to the browser |
| `POST /reset` | Clears all Redis state and restarts agent loop from zero |
| `POST /speed` | Sets the agent tick interval multiplier |
| `GET /state` | Returns current full state snapshot for reconnecting clients |

### Agent Runtime

The agent runtime is an `asyncio` loop. Every tick, each registered agent is called with the current event bus snapshot. Agents return zero or more new events, which are published to Redis and forwarded to all WebSocket clients.

```python
# Simplified agent tick loop
async def run_agents():
    while True:
        for agent in REGISTERED_AGENTS:
            recent_events = await bus.get_recent(agent.subscribes_to)
            new_events = await agent.tick(recent_events)
            for event in new_events:
                await bus.publish(event)
                await ws_manager.broadcast(event)
        await asyncio.sleep(TICK_INTERVAL)
```

### Event Schema

All bus messages share a common envelope:

```json
{
  "id": "uuid",
  "timestamp": "ISO-8601",
  "agent": "MeetingAgent",
  "type": "meeting.created",
  "payload": { ... }
}
```

Event types:

| Type | Producer | Consumers |
|---|---|---|
| `meeting.created` | MeetingAgent | SlackAgent, KPIAgent |
| `meeting.minutes_ready` | MeetingAgent | MeetingAgent (next iteration) |
| `github.issue_created` | GitHubAgent | SlackAgent, MeetingAgent |
| `github.pr_opened` | GitHubAgent | SlackAgent, MeetingAgent |
| `slack.notification_sent` | SlackAgent | KPIAgent |
| `kpi.updated` | KPIAgent | ProductivityAgent |
| `productivity.task_created` | ProductivityAgent | GitHubAgent, MeetingAgent |

---

## Agent Design

Each agent extends a base class:

```python
class Agent:
    name: str
    subscribes_to: list[str]          # event types this agent reacts to

    async def tick(self, events: list[Event]) -> list[Event]:
        ...                            # called every loop iteration
```

### MeetingAgent

Reads `meeting.minutes_ready` events. Calls Claude to generate a new meeting (title, attendees, agenda) that responds to the previous minutes. Emits `meeting.created`. After N iterations, generates a "meeting to schedule the next meeting."

**Claude prompt pattern:**
- System: meeting facilitator persona (cached)
- User: previous meeting minutes → generate next meeting invite

### GitHubAgent

Reads `productivity.task_created` events. Calls Claude to generate a GitHub issue title and body, plus a PR title and description. Emits `github.issue_created` and `github.pr_opened`. In live mode, makes real GitHub API calls. In simulation mode, generates fake data only.

**Commit message generation:**
- Template: `{verb} {impressive_noun} {architecture_buzzword}`
- Examples: "Refactor authentication pipeline", "Optimize scalability layer", "Improve architecture alignment"

### SlackAgent

Reads all event types. Calls Claude (or uses templates) to generate a Slack notification referencing the triggering event. Emits `slack.notification_sent`. In live mode, posts to a real Slack channel via Bot Token. Notification counter in the UI increments on every emission.

### KPIAgent

Reads `meeting.created`, `slack.notification_sent`, `github.pr_opened`. Increments metric values by small random amounts. Emits `kpi.updated` with the new metric snapshot. Never decrements any metric except Burnout Risk (which always increases) and Actual Output (which never moves).

### ProductivityAgent

Reads `kpi.updated` and `meeting.minutes_ready`. Generates new TODO items and task decompositions. Emits `productivity.task_created`, which feeds back into GitHubAgent and MeetingAgent. This is the primary amplifier of the loop.

---

## Data Flow: Full Loop

```
[Human clicks Start]
        │
        ▼
ProductivityAgent  ──→  task_created
        │
        ├──→  GitHubAgent  ──→  issue_created ──→  SlackAgent ──→  notification_sent
        │           │                                    │
        │           └──→  pr_opened ──────────────────→ │
        │                                               ▼
        │                                          KPIAgent ──→ kpi_updated
        │                                               │
        └──→  MeetingAgent ◄──────────────────────────┘
                   │
                   ├──→  meeting_created ──→  SlackAgent
                   │
                   └──→  minutes_ready  ──→  MeetingAgent (next iteration)
                                                     │
                                               [loop continues]
```

---

## File Layout

```
busygpt/
├── frontend/                  Next.js application
│   ├── app/
│   │   ├── page.tsx           Main dashboard
│   │   ├── graph/page.tsx     Full-screen meeting graph
│   │   └── operator/page.tsx  Demo controls
│   ├── components/
│   │   ├── AgentFeed.tsx
│   │   ├── MeetingGraph.tsx
│   │   ├── KPIDashboard.tsx
│   │   ├── SlackPanel.tsx
│   │   ├── GitHubPanel.tsx
│   │   └── DegradationOverlay.tsx
│   └── store/                 Zustand state
│
├── backend/                   FastAPI application
│   ├── main.py                FastAPI app + WebSocket gateway
│   ├── agents/
│   │   ├── base.py            Agent base class
│   │   ├── meeting.py         MeetingAgent
│   │   ├── github.py          GitHubAgent
│   │   ├── slack.py           SlackAgent
│   │   ├── kpi.py             KPIAgent
│   │   └── productivity.py    ProductivityAgent
│   ├── bus.py                 Redis event bus
│   ├── runtime.py             Agent tick loop
│   └── config.py              Env-var config
│
└── aidlc-docs/                This documentation
```
