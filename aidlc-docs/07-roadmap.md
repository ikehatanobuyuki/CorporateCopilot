# Roadmap

## MVP — Core Demo (Priority 1)

The minimum version that delivers the full satirical arc in a demo setting.

- [ ] FastAPI backend with WebSocket gateway
- [ ] Redis event bus with pub/sub
- [ ] MeetingAgent — meeting loop with Claude
- [ ] KPIAgent — vanity metrics, burnout gauge, flat output line
- [ ] ProductivityAgent — TODO amplifier feeding back into the loop
- [ ] Next.js dashboard — agent feed, meeting graph, KPI cards, Slack/GitHub panels
- [ ] Degradation state machine (Level 0 → Level 5)
- [ ] Final "Human involvement no longer required." overlay
- [ ] Demo operator panel (speed, reset)
- [ ] Simulation mode for all external integrations
- [ ] `docker compose up` single-command start

---

## Phase 2 — Real Integrations (Priority 2)

Makes the demo more visceral by connecting to real tools.

- [ ] GitHubAgent live mode — creates real issues and PRs in a demo repository
- [ ] SlackAgent live mode — posts real notifications to a demo channel
- [ ] Meeting graph export — shareable screenshot of the tangle
- [ ] Commit message generator callable via REST (standalone feature)

---

## Phase 3 — VSCode Extension (Priority 3)

The "Fake Productive IDE" layer from the original concept.

- [ ] VSCode extension: fake typing animation in active editor
- [ ] Fake terminal output scrolling
- [ ] One-command meaningless commit message generation
- [ ] CPU/memory activity overlay in the status bar
- [ ] Extension connects to BusyGPT backend and reflects live agent activity

---

## Phase 4 — Polish & Distribution

- [ ] Public demo deployment (Vercel + Railway or Fly.io)
- [ ] Shareable session URLs (each demo gets a unique URL)
- [ ] Configurable company name ("Acme Corp is now AI-autonomous")
- [ ] Leaderboard: "Most meetings generated", "Highest Synergy Score"
- [ ] VSCode Extension published to Marketplace
