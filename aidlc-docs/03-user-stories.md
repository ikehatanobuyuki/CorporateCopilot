# User Stories

## Personas

**Demo Viewer** — a developer, PM, or engineering manager watching the live demo, possibly at a hackathon or conference.

**Demo Operator** — the person running the demo. Needs control over pacing, reset, and integration toggles.

**Developer** — building or extending BusyGPT. Needs a clean agent interface to add new behaviours.

---

## Stories

### Core Demo Experience

**US-01**
> As a demo viewer, I want to see a professional-looking productivity dashboard when BusyGPT first loads so that the satire lands as a parody of real enterprise software.

Acceptance criteria:
- Initial state shows a clean dark-mode dashboard with all metrics at plausible starting values
- No degradation is visible until agents start running
- The design is indistinguishable from real SaaS at a glance

---

**US-02**
> As a demo viewer, I want to watch AI agents generate meetings, commits, and Slack notifications in real time so that I can see the self-reinforcing loop in action.

Acceptance criteria:
- Agent events appear as a live feed with timestamps and agent name
- The meeting graph grows a new node within seconds of starting
- Slack notifications increment visibly
- GitHub activity appears in a sidebar feed

---

**US-03**
> As a demo viewer, I want the UI to gradually become more chaotic as the demo progresses so that the horror arc is felt, not just told.

Acceptance criteria:
- Notification badge climbs from 0 toward 999+
- TODO counter accelerates past 1,000, 5,000, 10,000
- Meeting graph becomes visually congested
- Warning banners and red indicators appear mid-demo
- Screen elements begin to overlap or flicker in the late stage

---

**US-04**
> As a demo viewer, I want the final reveal to be "Human involvement no longer required." so that the satirical payoff is clear and memorable.

Acceptance criteria:
- The message appears as a full-screen overlay at the climax
- It is delivered in the same clean, professional font as the rest of the UI
- The contrast between the polished presentation and the message content is the joke

---

### KPI Dashboard

**US-05**
> As a demo viewer, I want to see KPI metrics trending upward while "Actual Output Delivered" stays at zero so that the vanity-metric critique is made visually explicit.

Acceptance criteria:
- At least six named metrics display on the dashboard with upward sparklines
- "Actual Output Delivered" shows a flat line at zero
- "Burnout Risk" trends upward in red alongside the positive metrics

---

**US-06**
> As a demo viewer, I want the KPI names to be realistic enough to recognise but absurd enough to laugh at so that the joke lands for someone who has worked in a metrics-heavy organisation.

Acceptance criteria:
- Metric names include terms like Synergy Score, Alignment Rate, Operational Momentum
- Names are plausible enough that they could appear in a real Q3 review deck

---

### Meeting Loop

**US-07**
> As a demo viewer, I want to see a growing graph of meetings, each spawned by the minutes of the previous one, so that the infinite meeting loop is visually obvious.

Acceptance criteria:
- Meetings appear as nodes; "spawned from" relationships appear as edges
- The graph is navigable (pan and zoom)
- Meeting titles appear on hover (e.g. "Alignment Sync re: previous Alignment Sync")

---

**US-08**
> As a demo viewer, I want to see a "meeting to schedule the next meeting" appear at a certain depth so that the self-referential absurdity is made explicit.

Acceptance criteria:
- After a configurable number of meeting generations, a node with this title appears
- It is visually distinct (different colour or icon)

---

### Agent Interaction

**US-09**
> As a demo viewer, I want to see agents reference each other's outputs in their generated content so that the cross-agent compounding feels real and connected.

Acceptance criteria:
- A Slack notification references a PR created by the GitHub Agent
- A meeting agenda includes a KPI metric from the KPI Agent
- A GitHub issue title references a decision from a meeting summary

---

### Demo Operator Controls

**US-10**
> As a demo operator, I want a reset button that returns everything to the initial state so that I can run the demo multiple times without restarting the server.

Acceptance criteria:
- One click clears all agent history, metrics, graph nodes, and notification counts
- The reset completes in under 2 seconds
- Agents resume from a clean state after reset

---

**US-11**
> As a demo operator, I want to control demo speed (1×, 3×, 10×) so that I can pace the arc to fit a 2-minute lightning talk or a 10-minute deep demo.

Acceptance criteria:
- A speed selector is visible in an operator panel
- Changing speed takes effect on the next agent tick
- 10× speed reaches the final "no longer required" state in under 90 seconds

---

**US-12**
> As a demo operator, I want to run the app without real GitHub or Slack credentials so that I can demo it anywhere without needing live API access.

Acceptance criteria:
- Setting `SIMULATION_MODE=true` replaces all real API calls with plausible fake data
- The UI is identical in simulation and live modes
- No error or placeholder text appears in simulation mode

---

### Developer Experience

**US-13**
> As a developer, I want to add a new agent type by creating a single class so that the agent roster can be extended without touching the orchestration layer.

Acceptance criteria:
- A base `Agent` class defines the interface (`name`, `tick()`, `on_event()`)
- Registering a new agent requires only adding it to an agents list in config
- The new agent's events appear automatically in the live feed and state

---

**US-14**
> As a developer, I want each agent to receive only the event bus messages it subscribes to so that agents remain decoupled and testable in isolation.

Acceptance criteria:
- Agents declare a list of event types they consume
- The event bus delivers only subscribed events to each agent
- An agent can be unit-tested by publishing mock events to it directly
