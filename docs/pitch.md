# Pitch — DFW Innovator Matchmaker

## The 30-second story (Sanjay's lens)

> *"You just walked into a Dallas tech event. You know nobody. You open the app, sign in, and in 30 seconds Claude shows you the 3 people in this room you most need to meet — and writes you the perfect icebreaker for each one. That's the app. And every event organizer in DFW will pay to offer it to their attendees."*

Lead with this verbatim. Then do the live demo: sign in on stage, show the match cards filling in, click "Generate icebreaker" on one match.

## Judge talking points

### Kerry — novel + market validation + trust/security
- "Novel: this isn't a chatbot wrapper — it's live, in-room matchmaking happening right now in this audience."
- "Market validated: every person in this room is the target user. You can see the value before I finish this sentence."
- "Trust: OAuth-only sign-in, no passwords stored, profiles only visible inside the event scope."

### Tori — pain point + adoption
- "The pain point is universal: I'm at an event, time is short, I don't know who to talk to."
- "Adoption is frictionless: sign in to first match in under 30 seconds. No tutorial, no profile-completion gauntlet — OAuth pulls what we need and we ask 4 questions."
- "It feels safe and empowering — Claude is doing the social heavy-lift so a shy attendee or a teen new to the industry can walk into a room with confidence."

### Sanjay — business value + GTM
- "Revenue model: event organizers pay per event for branded matchmaking — Dallas Chamber, Capital Factory, Dallas Startup Week, every meetup."
- "GTM: start with one organizer, prove ROI (connections per attendee), expand to the DFW circuit, then the next metro."
- "Why now: AI just got good enough to write a believable, specific icebreaker. That capability didn't exist 18 months ago."

## Demo flow (target: under 60 seconds)
1. **Open app on phone** — show landing page with the one-liner
2. **Click "Sign in with Google"** — auth completes
3. *(Skip profile setup if you've pre-seeded yourself — otherwise speed-fill 4 fields)*
4. **Match screen renders** — 3 cards animate in with score meters
5. **Click "Generate icebreaker"** on one card — Claude writes the opener, chat-bubble appears
6. **Close with the pitch line** — "Every organizer in DFW will pay for this."

## What to have queued before demo
- Phone in airplane-mode-off, browser to the Replit URL
- 2–3 teammates already signed in so the room has real matches
- Backup screenshot in case live Wi-Fi flakes

## Anticipated questions + short answers
- *"How do you prevent gaming or fake profiles?"* → OAuth ties to a real Google identity; organizers can require event-code entry.
- *"What's the data moat?"* → Match outcome data (did the connection actually happen, did it convert) compounds across events.
- *"Why not LinkedIn?"* → LinkedIn is global and async; this is hyper-local, real-time, and event-scoped — different surface entirely.
