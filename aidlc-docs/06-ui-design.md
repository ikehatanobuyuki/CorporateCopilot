# UI Design

## Design Language

The UI is designed to be indistinguishable from real enterprise SaaS at first glance. The satire depends entirely on the gap between professional presentation and absurd content. Every design decision serves that contrast.

- **Initial palette:** dark background (#0F1117), white text, subtle blue accents — standard dev-tool aesthetic
- **Typography:** Inter or Geist, clean, no decoration
- **Tone:** confident, metric-forward, "AI-native"

---

## Dashboard Layout

```
┌─────────────────────────────────────────────────────────────────┐
│  🤖 BusyGPT   [Synergy Mode: ON]          [●] 5 agents running  │
├──────────────┬──────────────────────────┬───────────────────────┤
│              │                          │                       │
│  Agent Feed  │    Meeting Graph         │   KPI Dashboard       │
│              │    (React Flow)          │                       │
│  [live log   │                          │   Synergy Score  ↑94  │
│   of agent   │                          │   Alignment Rate ↑87  │
│   events]    │                          │   Burnout Risk   ↑ 🔴 │
│              │                          │   Actual Output  ─ 0  │
│              │                          │                       │
├──────────────┴──────────────────────────┼───────────────────────┤
│  Slack                                  │  GitHub               │
│  🔔 [999+]  #general #eng #product      │  PR #127  PR #128 ... │
│  "Reminder: sync before the sync"       │  Issue #201 #202 ...  │
└─────────────────────────────────────────┴───────────────────────┘
```

---

## Degradation Stages

### Level 0 — Professional (0 events)

Clean layout. All metrics show plausible starting values (Synergy Score: 42, Alignment Rate: 61%). Notification badge shows 0. Meeting graph has 1–2 nodes. Everything is orderly.

### Level 1 — Busy (10 events)

Notification badge appears. Agent feed begins scrolling. Meeting graph acquires 5–10 nodes. A first warning badge appears on the Slack panel: "3 unread".

### Level 2 — Overwhelmed (50 events)

TODO counter animation accelerates. A yellow banner appears: "Action required: 12 unreviewed PRs". Slack unread count exceeds 50. Meeting graph nodes start overlapping. KPI metrics are conspicuously high.

### Level 3 — Critical (100 events)

Red accents spread across the interface. A "BURNOUT ALERT" badge appears on the KPI panel. Slack shows 999+. The TODO list counter exceeds 1,000 and the number increments visibly. A second warning banner: "47 meetings scheduled this week". The agent feed scrolls too fast to read.

### Level 4 — System Failure (200 events)

Layout elements begin to overlap slightly — panels drift by 2–4px. Font weights creep heavier. The meeting graph is a dense tangle. A blinking red border appears around the viewport. The "Actual Output Delivered" card pulses to draw attention to its zero value. A full-width banner reads: "All agents operating at maximum capacity."

### Level 5 — Endgame (300 events)

Black overlay fades in over 2 seconds. White text, centred, same professional font used throughout:

```
Human involvement no longer required.

BusyGPT is handling everything.
```

A small "Reset" button appears below in grey.

---

## Meeting Graph

Built with **React Flow**. Nodes represent meetings; edges represent "spawned from" relationships.

| Element | Style |
|---|---|
| Standard meeting node | White rounded rectangle, meeting title, agent icon |
| "Meeting to schedule meetings" | Orange border, italic title |
| Active (just created) node | Blue pulse animation for 2 seconds |
| Root node | Pinned to center, slightly larger |

Pan and zoom are enabled. At Level 3+, auto-fit is disabled so the graph overflows its container — the congestion is intentional.

---

## KPI Cards

Each KPI card shows:
- Metric name
- Current value (large, bold)
- Sparkline (Recharts) — always trending upward
- A one-line description in corp-speak ("Measures cross-functional synergy alignment velocity")

**Burnout Risk** is styled differently: red text, a gauge component instead of a sparkline, and the label "⚠ Approaching Critical" at Level 3+.

**Actual Output Delivered** is styled as a tombstone: grey text, flatline chart, value locked at `0.00`.

---

## Operator Panel (`/operator`)

Accessible at `/operator`, not linked from the main dashboard.

| Control | Description |
|---|---|
| Speed: 1× / 3× / 10× | Adjusts agent tick interval |
| Reset | Clears all state, returns to Level 0 |
| GitHub mode: Simulation / Live | Toggle real GitHub API |
| Slack mode: Simulation / Live | Toggle real Slack API |
| Token budget remaining | Shows Claude API tokens used this session |
| Force endgame | Jumps directly to Level 5 overlay |
