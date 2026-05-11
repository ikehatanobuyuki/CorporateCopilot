# Requirements Analysis

## Functional Requirements

### Multi-Agent Loop

| ID | Requirement |
|---|---|
| FR-01 | The system shall run at least five autonomous AI agents concurrently: Meeting, GitHub, Slack, KPI, and Productivity |
| FR-02 | Each agent shall read the outputs of other agents and generate new work items in response |
| FR-03 | The agent loop shall be self-sustaining — once started, it shall continue without human input |
| FR-04 | Each agent action shall be logged as a timestamped event visible in the UI |
| FR-05 | Agents shall communicate via a shared event bus; no agent shall call another directly |

### AI Meeting Infinite Loop

| ID | Requirement |
|---|---|
| FR-06 | The Meeting Agent shall generate meeting invites (title, attendees, agenda) from prior meeting minutes |
| FR-07 | Each generated meeting shall produce minutes, which feed the next iteration |
| FR-08 | Meeting types shall include: alignment MTG, retrospective, KPI review, stakeholder sync, task confirmation, "meeting about the meetings" |
| FR-09 | The meeting graph shall grow visually in real time on the dashboard |
| FR-10 | When meeting depth exceeds a threshold, a "meeting to schedule the next meeting" node shall appear |

### GitHub Agent

| ID | Requirement |
|---|---|
| FR-11 | The GitHub Agent shall create issues with realistic but meaningless titles (e.g. "Refactor authentication pipeline") |
| FR-12 | The GitHub Agent shall open pull requests referencing those issues |
| FR-13 | PR descriptions shall contain plausible-sounding but content-free technical language |
| FR-14 | Commits shall follow conventional commit format with impressive-sounding but hollow messages |
| FR-15 | GitHub activity shall be optionally real (GitHub API) or simulated (fake activity feed) |

### Slack Agent

| ID | Requirement |
|---|---|
| FR-16 | The Slack Agent shall post notifications into a simulated or real Slack workspace |
| FR-17 | Notification types shall include: meeting reminders, PR reviews, KPI alerts, alignment requests |
| FR-18 | The unread notification counter shall increment visibly in real time |
| FR-19 | Notifications shall reference other agents' outputs (e.g. "PR #42 needs your review before the 3pm sync") |

### KPI Dashboard

| ID | Requirement |
|---|---|
| FR-20 | The dashboard shall display at least six vanity metrics: Synergy Score, Alignment Rate, Stakeholder Engagement, AI Collaboration Index, Operational Momentum, Meeting Efficiency |
| FR-21 | All KPI metrics shall trend upward over time regardless of actual output |
| FR-22 | A "Burnout Risk" indicator shall also trend upward, shown in red |
| FR-23 | "Actual Output Delivered" shall remain at zero or display a flat line |
| FR-24 | KPI sparklines shall update in real time via WebSocket |

### UI Degradation

| ID | Requirement |
|---|---|
| FR-25 | The initial UI state shall be clean, modern, and professional |
| FR-26 | As agent activity accumulates, visual degradation shall occur progressively |
| FR-27 | Degradation stages shall include: notification overflow, TODO counter explosion, meeting graph congestion, screen flicker, warning banners |
| FR-28 | The final state shall display a full-screen message: "Human involvement no longer required." |
| FR-29 | The time to reach the final state shall be configurable for demo purposes |

### Fake Productive IDE Mode (VSCode Extension — optional)

| ID | Requirement |
|---|---|
| FR-30 | A VSCode extension shall simulate intense coding activity in the active editor |
| FR-31 | Simulated activity shall include: fake typing, fake terminal output, fake CPU graphs |
| FR-32 | The extension shall auto-generate and display meaningless commit messages on demand |

---

## Non-Functional Requirements

### Real-time Performance

| ID | Requirement |
|---|---|
| NFR-01 | Agent events shall be pushed to the UI within 500ms of generation via WebSocket |
| NFR-02 | The meeting graph shall render up to 500 nodes without visible lag |
| NFR-03 | The system shall support at least one simultaneous demo session |

### Demo Experience

| ID | Requirement |
|---|---|
| NFR-04 | The full horror arc (clean UI → chaos → "no longer required") shall be completable in under 5 minutes |
| NFR-05 | A "Reset" button shall return the system to the initial clean state instantly |
| NFR-06 | Demo speed shall be adjustable (1×, 3×, 10× acceleration) |

### Architecture

| ID | Requirement |
|---|---|
| NFR-07 | Agents shall be independently deployable and restartable |
| NFR-08 | Adding a new agent type shall require changes to one file only |
| NFR-09 | GitHub and Slack integrations shall be toggleable — the app shall work in fully simulated mode without real API credentials |

### AI Cost

| ID | Requirement |
|---|---|
| NFR-10 | Agent prompts shall use prompt caching where the system context is stable |
| NFR-11 | Agent outputs shall be short (≤300 tokens) to minimise per-event cost |
| NFR-12 | A token budget cap per demo session shall be configurable |

---

## Constraints

- Python 3.11+ for the backend (match type hints and async patterns used)
- Node.js 20+ for the frontend
- Redis is required for the agent event bus
- GitHub and Slack integrations are optional; the app must work without them in simulation mode
