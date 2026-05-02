# DFW Innovator Matchmaker — Requirements

## One-line summary
A web app where Dallas tech-event attendees sign in, see the 3 people in the room they should meet, and get a Claude-generated icebreaker for each.

## Hard constraints
- **Time budget:** 1-hour hackathon build window
- **Platform:** Replit (browser IDE, browser-deployed)
- **Visibility:** Replit project must be **Public** at demo time
- **Mobile-responsive:** attendees use phones in the room
- **No demo without:** working auth, ≥2 seeded profiles so first user sees matches, working Claude-generated icebreaker

## Users
- **Primary:** an attendee at a Dallas tech / startup event who wants to meet the right people fast
- **Secondary (monetization story):** event organizers who'd pay to offer this to their attendees

## Core flow (MVP — must ship)
1. **Sign in** with Google or Replit OAuth
2. **Profile setup** — first time only:
   - Name, role, company
   - Skills (multi-select / tag input)
   - Industry (single select)
   - What you're looking for: pick from {job opportunities, mentors, investors, co-founders, customers, peers}
3. **Match screen** — Claude returns top 3 other signed-in attendees with:
   - Match-score visualization (0–100, animated meter)
   - Why they're a match (1 short sentence)
   - One-click "Generate icebreaker" button → Claude writes a personalized intro shown in a chat-bubble UI
4. **Sign out / refresh matches** as more people join

## Data model (minimum)
- `users` — id, oauth_id, name, role, company, industry, skills (array/tags), looking_for (array)
- `events` — id, name, date *(MVP: hardcode one current event)*
- `matches` *(optional cache)* — user_id, matched_user_id, score, rationale, icebreaker_text, generated_at

## AI behavior
- **Matching:** send the active user + all other signed-in users (small N for hackathon) to Claude. Ask Claude to rank top 3 matches by complementary value (e.g. someone seeking a co-founder paired with someone offering technical co-founder skills) and return JSON: `[{user_id, score, rationale}]`.
- **Icebreaker:** on click, send {self profile, match profile, match rationale} to Claude. Ask for a 1–2 sentence opener that's specific, warm, not generic, and references both profiles concretely.

## UI / look and feel
- LinkedIn-style profile cards (avatar, name, role, skill tags, industry badge)
- Animated match-score meter per card
- Icebreaker rendered in a chat-bubble next to the match's avatar
- Clean, modern, judge-friendly — Replit Design Mode is fine
- Single-page feel: sign in → match screen, minimal navigation

## Stretch (only if time allows)
- Live feed: new sign-ins appearing in real time (judges seeing it fill up during demo is gold)
- Map view of matches across DFW innovation hubs
- pgvector-based skill similarity instead of sending full lists to Claude every time
- Re-roll matches button

## Non-goals (explicit cuts for the 1-hour scope)
- Multi-event support (one hardcoded event is fine)
- Direct messaging between matches (judges don't need this — the icebreaker IS the demo)
- Profile photo upload (use OAuth avatar or initials)
- Admin / organizer dashboard

## Judge-criteria mapping
| Criterion | How this app hits it |
|---|---|
| Novel (Kerry) | Live in-room matchmaking, not another chatbot wrapper |
| Market validation (Kerry) | Every person in the demo room is the target user — visible proof |
| Trust/security (Kerry) | Mention OAuth-only sign-in, no password storage, profiles only visible within event |
| Pain point (Tori) | "I'm at an event and don't know who to talk to" — universal |
| Adoption (Tori) | Sign-in to first match in <30 seconds — frictionless |
| Business value (Sanjay) | Event organizers pay per event for branded matchmaking |
| Story (Sanjay) | The opening narrative — "you walk in, you know nobody, 30 seconds later…" |
| Demo clarity | Judge signs in live → sees themselves matched with others in the room |

## External references noted from the conversation
- **Replit Agent** — Claude-backed scaffolding, used to seed the project
- **Replit PostgreSQL** — built-in DB, supports pgvector for RAG-ish skill similarity
- **Replit Design Mode** — visual UI editing, faster than hand-rolling CSS in 1 hour
- **Replit slide builder** — can generate the pitch deck alongside the app
