# Replit Agent — Build Prompt

> Paste the block below into Replit Agent to scaffold the app. Tweak only if Replit
> rejects something specific; otherwise keep the constraints intact — they're tuned
> for the 1-hour hackathon scope and judge criteria.

---

## Prompt to paste into Replit Agent

Build a mobile-responsive web app called **DFW Innovator Matchmaker**. One-line pitch: *"You walk into a Dallas tech event, sign in, and within 30 seconds Claude shows you the 3 people in the room you most need to meet — and writes a personalized icebreaker for each."*

### Stack
- Replit-hosted web app (browser-deployed, public visibility)
- PostgreSQL (built-in Replit DB) for users + matches
- Google or Replit OAuth for sign-in (whichever is faster to wire)
- **Claude API** (Anthropic) for two AI calls — matching and icebreaker generation. Use the latest Claude Sonnet model. Read the API key from Replit secrets as `ANTHROPIC_API_KEY`.

### Schema (minimum)
- `users`: id, oauth_id, name, role, company, industry, skills (text[]), looking_for (text[]), avatar_url, created_at
- *(optional)* `matches`: user_id, matched_user_id, score, rationale, icebreaker_text, generated_at

### Flows
1. **Landing page** — one big "Sign in with Google" button and the one-line pitch above.
2. **First-time profile setup** — short form: name (prefill from OAuth), role, company, industry (dropdown), skills (tag input — at least 5 suggested chips: AI, product, sales, design, GTM, engineering, marketing, finance, ops, founder), looking_for (multi-select: job opportunities, mentors, investors, co-founders, customers, peers).
3. **Match screen** — show the user's top 3 matches as **profile cards**:
   - Avatar + name + role + company
   - Skill tags + industry badge
   - **Animated match-score meter** (0–100, fills on render)
   - One-sentence "Why this match" rationale
   - **"Generate icebreaker"** button → on click, call Claude and render the response in a chat-bubble next to the match's avatar
   - "Refresh matches" button at top of screen

### Claude calls (server-side only — never expose the key client-side)

**Call 1 — Matching.** Trigger: user lands on match screen. Inputs: the active user's profile + all other signed-in users' profiles. Ask Claude to return strict JSON:

```
[
  {"user_id": "...", "score": 0-100, "rationale": "one short sentence"},
  {"user_id": "...", "score": 0-100, "rationale": "one short sentence"},
  {"user_id": "...", "score": 0-100, "rationale": "one short sentence"}
]
```

System prompt for matching: *"You're an event matchmaker. Pick the 3 best matches for the active user from the candidate list, optimizing for COMPLEMENTARY value — e.g. someone seeking a co-founder paired with someone offering co-founder skills. Score reflects mutual benefit. Return only JSON, no prose."*

**Call 2 — Icebreaker.** Trigger: "Generate icebreaker" button click. Inputs: active user profile, matched user profile, match rationale. Return: 1–2 sentence opener.

System prompt for icebreaker: *"Write a 1–2 sentence icebreaker the active user can say to the match. Specific, warm, references both profiles concretely. No 'Hi I'm X' — assume names are already exchanged. No clichés like 'great minds think alike.'"*

### UI guidelines
- Clean modern look — large rounded cards, generous whitespace, system font stack
- Mobile-first: cards stack vertically on phones
- Color: one accent color (suggest a Dallas-themed deep blue or red); neutral background; avatars circular
- Use Replit Design Mode where it speeds things up

### Seed data
On startup, seed **3 sample attendee profiles** (different roles: a founder, a developer, a sales lead) so the very first signed-in user immediately sees real matches. This is critical for the live demo — judges sign in and see results instantly.

### Out of scope (do NOT build these)
- Direct messaging between matches
- Multi-event support — one hardcoded event ("Dallas Replit Hackathon — May 2026") is fine
- Photo upload — use OAuth avatar or initials
- Admin dashboard

### Final checks before "done"
- [ ] Project visibility is **Public**
- [ ] Sign-in works end-to-end on a phone browser
- [ ] First user with no other real users still sees 3 matches (from seeded profiles)
- [ ] Icebreaker is generated in <5 seconds and reads naturally

---

## After Replit Agent finishes

1. Set Replit project visibility to **Public** (Settings → Privacy)
2. Add `ANTHROPIC_API_KEY` to Replit secrets if Replit didn't prompt
3. Sign in once yourself, then ask one teammate to sign in — verify you appear in each other's match list
4. Rehearse the 30-second demo using `docs/pitch.md`
