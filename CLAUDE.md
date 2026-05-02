# DFW Innovator Matchmaker — Project Context for Claude Code

## User
Vince Button — building this at a Dallas Replit hackathon (1-hour build window) as a personal learning entry. Comfortable with Claude API, web stacks, and AI tooling. Joining a team for a separate entry; this repo is his own.

## This Project
A web app for attendees at Dallas tech events. You walk into the room, sign in, and within 30 seconds Claude shows you the 3 people in the room you most need to meet — plus a personalized icebreaker for each. Pitch line: *every DFW event organizer will pay to offer this to their attendees.*

- **Full requirements:** [docs/requirements.md](docs/requirements.md)
- **Replit Agent prompt:** [docs/replit-agent-prompt.md](docs/replit-agent-prompt.md)
- **Pitch / judge framing:** [docs/pitch.md](docs/pitch.md)

## Input / Output
- **Input:** Authenticated user profile — name, role, company, skills, industry, what they're looking for (jobs, mentors, investors, co-founders, customers).
- **Output:** Top-3 match cards from other signed-in attendees, each with a match-score visualization and a Claude-generated icebreaker.

## Interface
Browser web app, mobile-responsive (people will be on phones in the room). Hosted publicly on Replit.

## Key Integrations
- Claude API — matching reasoning + icebreaker generation
- Replit PostgreSQL — user profiles, event session, matches
- Google / Replit OAuth — auth
- *(Stretch)* pgvector for skill-vector similarity, live attendee feed, DFW map view

## Tech / Tooling
Built and hosted in Replit (browser IDE + deploy). The actual codebase lives in Replit. This local repo is the **design pad**: requirements spec, the Replit Agent prompt that scaffolds the app, and pitch material.

- Replit Agent (Claude-backed) does the initial scaffolding from the prompt
- No local Python/Node tooling needed in this repo — all build happens in Replit

## How to Work With This User
- 1-hour hackathon scope — ruthlessly MVP, no scope creep
- Judge lens always on: novel (Kerry), pain-point + adoption (Tori), business value + story (Sanjay)
- Public Replit visibility is non-negotiable — judges can't access a private project
- Be direct and concise; flag ambiguity instead of guessing

---

## Project Status — COMPLETE
- [x] Bootstrap: spec, Replit Agent prompt, pitch drafted
- [x] Replit Agent run → working scaffold in Replit (one build error, resolved)
- [x] Auth flow + seeded profiles working end-to-end
- [x] Match + icebreaker generation working
- [x] Public publish + slide deck + elevator pitch (all built in Replit)
- [x] Demoed live — also leveraged inside a separate "pick the best AI agent for my app" demo
- [x] Built well under the 1-hour hackathon time limit

## Session State
**Hackathon session (2026-05-02 — closed):** Bootstrapped repo from collateral conversation; pasted `docs/replit-agent-prompt.md` into Replit Agent; app scaffolded with one build error that was resolved in-IDE. Slide deck and elevator pitch added inside Replit. App was demoed live and reused as a prop in a second demo (selecting the best AI agent for another app). Project shipped successfully and is **complete**.

**Optional next steps if you come back to this:**
1. Ship this design-pad repo to GitHub via bootstrap step 13 (reset git, first commit, `gh repo create`) — *not auto-run; needs your explicit go-ahead.*
2. Capture template-improvement feedback while context is fresh: did anything in the bootstrap template friction this run? (Step 13 prompts for this too.)
3. If you want to evolve this beyond the hackathon (real organizer pilot, etc.), that's a fresh session — start with a new conversation in this directory; this CLAUDE.md is now the source of truth.
