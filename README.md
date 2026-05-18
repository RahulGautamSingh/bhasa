# Bhasa

> Learn any Indian language — over Telegram. No app. No login. Just your phone.

**Status:** Planning → Implementation  
**Stack:** Python · pyTelegramBotAPI · Gemini · Sarvam AI  
**MVP target:** Working Telegram bot that teaches one full Hindi lesson, evaluates a response, and ends gracefully.

---

## What is Bhasa?

Bhasa is a conversational language learning bot for Indian languages, delivered via Telegram (with WhatsApp as a future channel). The conversation is the product — no app download, no UI, no flashcards. Just a friend who texts you in the language you're learning, corrects you gently, and keeps showing up.

Most ed-tech assumes Hindi = India. Bhasa supports all 22 officially recognized Indian languages + English, including underserved regional-to-regional pairs (Kannada ↔ Telugu, Hindi ↔ Odia). All lessons use **Romanized script** — the way Indians actually text — not Devanagari by default.

## Why this exists

- 500M+ Indians will never download a language learning app
- People moving across states (for work, college, marriage) need the local language but have no low-friction way to learn it
- Existing tools (Duolingo etc.) don't serve regional Indian languages seriously, and their app-first UX doesn't match how India uses phones
- The real way humans learn language is by talking to someone — not memorizing vocabulary lists

## Target users

| Segment | Description |
|---------|-------------|
| **Migrants & relocators** | Anyone not in their home state who needs/wants the local language |
| **Indian diaspora** | Abroad, reconnecting with a language nostalgically |
| **Students** | School/college students learning a second regional language |
| **B2B customers** | Schools, colleges, Bangalore/Chennai businesses hiring cross-regionally |

## Core UX loop

```
1. User starts bot → picks language, level, preferred timing slots
2. Bhasa texts a short lesson at their chosen time (morning chai, lunch, before bed)
3. User replies — broken attempts, questions, or just "more"
4. Agent evaluates, gently corrects, continues naturally
5. Spaced repetition resurfaces words at intervals
6. Agent wraps up the conversation naturally when the moment is right
```

### Lesson format

```
Word → Meaning → Example sentence → Usage note → Follow-up question
```

All Romanized by default. Native script introduced lightly and optionally as the learner progresses.

### Agent personality

- Casual, warm, human — never sounds like a tutor or bot
- Short texts (1–3 lines max)
- Uses Romanized target language naturally, not forcefully
- Context-aware: morning texts are different from dinner texts
- Detects goodbye moments and closes conversations gracefully

### User commands

| Command | Action |
|---------|--------|
| `pause` | Pause lessons temporarily |
| `stop` | Unsubscribe |
| `less` | Reduce frequency |
| `more` | Increase frequency |

### Timing slots

Each slot has a built-in conversation seed topic:

`morning` · `breakfast` · `noon` · `lunch` · `tea` · `snack` · `grocery` · `evening` · `dinner` · `night`

---

## Tech stack

| Layer | Choice | Notes |
|-------|--------|-------|
| **Bot framework** | `pyTelegramBotAPI` | Python, fast to ship |
| **AI brain** | Gemini (`google-generativeai`) | Conversation, reasoning, lesson generation |
| **Language layer** | Sarvam AI | Indic language accuracy, Romanization quality (optional for MVP) |
| **State** | JSON file → Supabase | JSON for solo dev, Supabase when multi-user |
| **Hosting** | Railway / Render | Free tier to start |
| **Scheduler** | Cron / APScheduler | For timed lesson delivery |

### Platform history

The original plan (March 2025) was WhatsApp via Twilio + Next.js + Supabase + Claude API. Pivoted to Telegram in April 2025 because WhatsApp Business API has too many validation hoops for a solo dev MVP. Telegram bot setup takes 2 minutes via BotFather, identical UX for demos.

WhatsApp remains the long-term delivery channel for India scale.

---

## Database schema

```
users
  id
  name
  telegram_id (unique)
  source_lang
  target_lang
  level
  frequency (msgs/day)
  status (active | paused | stopped)
  timezone
  created_at

sessions
  id
  user_id → users
  status (active | paused | ended)
  started_at

messages
  id
  session_id → sessions
  role (agent | user)
  content
  sent_at

timing_slots
  id
  user_id → users
  slots[] (e.g. ["morning", "lunch", "night"])
  configured_at

vocabulary
  id
  user_id → users
  word
  meaning
  last_seen
  next_review
  ease_factor
  repetitions
```

---

## Implementation roadmap

### Phase 0 — Setup (30 min)

- [ ] Create Telegram bot via BotFather, get token
- [ ] Get Gemini API key
- [ ] Init Python project with `pyTelegramBotAPI` + `google-generativeai`
- [ ] Basic bot that echoes messages back (sanity check)

### Phase 1 — Core loop (P0)

- [ ] `/start` onboarding flow: pick language → pick level → save user state
- [ ] Lesson engine: Gemini prompt that generates word → meaning → example → question
- [ ] Conversational eval: user replies → Gemini evaluates → gentle correction → continue
- [ ] Goodbye detection: agent recognizes when to wrap up naturally
- [ ] State persistence: save user profile + conversation history (JSON initially)

### Phase 2 — Scheduling & retention (P1)

- [ ] Timing slot configuration: user picks when they want lessons
- [ ] Scheduled message delivery (APScheduler or cron)
- [ ] Spaced repetition: track vocabulary, resurface at intervals
- [ ] Control commands: pause, stop, less, more

### Phase 3 — Polish (P2)

- [ ] Sarvam AI integration for Indic language accuracy
- [ ] Multiple concurrent users with isolated state
- [ ] Migrate state from JSON to Supabase
- [ ] Basic admin/logging: who's active, message counts, drop-off tracking

### Phase 4 — Scale prep (future)

- [ ] WhatsApp Business API integration (Meta Cloud API)
- [ ] Landing page with waitlist (already built — bhasa-landing.html)
- [ ] B2B onboarding flow for schools/corporates
- [ ] Analytics dashboard

---

## Monetization

### B2C — Freemium

- **Free:** 1 language, limited slots, 2–3 texts/day
- **Paid (₹99–199/month):** unlimited slots, multiple languages, priority response

### B2B — the real revenue path

| Customer | Model |
|----------|-------|
| Corporates (BPOs, retail, logistics) | ₹50/user/month for employee language onboarding |
| Coaching institutes | Supplement classes with conversational practice |
| NGOs / CSR programs | Funded rural language upskilling |
| Govt contracts (NSDC, state skill missions) | Per enrolled learner |

**Example:** ₹50/user/month × 500 employees = ₹25,000/month from one client.

### Funding angles

- **Sarvam narrative:** "Built on Indian AI stack, serving underserved linguistic communities" — grant + impact investor story
- **Relevant schemes:** MeitY Startup Hub, TIDE 2.0, Atal Innovation Mission, iStart, T-Hub
- **Key requirement:** A small pilot (50–100 users) with retention data strengthens any application

### Investor one-liner

> "Conversational language learning for 500M Indians who'll never download an app — monetized through B2B enterprise and govt skilling contracts."

---

## Positioning

The sharpest pitch framing is **outcome-based, not vocabulary-based:**

> ❌ "You'll know 300 words"  
> ✅ "You can flirt at a Bangalore bar after 30 days"

Showcase social situations: complimenting, asking for help, greeting, ordering food, small talk with colleagues — 100 real scenarios from your first local interaction.

**Cohort success metric (TBD):** "By day 30, our user can ___________." This needs to be defined before launch. It's the fail-condition for whether Bhasa actually works.

---

## Mascot

Not finalized. Three directions explored:

1. **Anime-adjacent:** Original mythic creature in a warm, slightly domestic style — a wolf-like being curled around a glowing script character
2. **Script-native:** Creature whose body markings are Devanagari letters, tail curling into an Akshar
3. **Folklore-native:** Indian mythological creatures (Makara, Garuda, Yali) for genuine cultural resonance

> Note: Using existing anime characters (e.g. Dungeon Meshi) is blocked by copyright/IP.

---

## Key decisions still open

- [ ] **Cohort metric:** What can a user do after 30 days? (This shapes everything)
- [ ] **Sarvam vs Gemini-only:** Is Gemini good enough for Indic Romanization or does Sarvam add meaningful accuracy?
- [ ] **State management:** JSON files vs Supabase from day 1?
- [ ] **First language pair:** English → Hindi is the obvious test, but the value prop is strongest for regional pairs
- [ ] **Mascot:** Commission design once product is validated

---

## Project history

| Date | Milestone |
|------|-----------|
| March 2025 | Idea conceived, full tech spec written, chose Bhasa over Chess app |
| Late March 2025 | Landing page built (Sarvam + Gemini branding, Tally waitlist, 23 langs) |
| Late March 2025 | Mascot exploration |
| April 24, 2025 | Platform pivot: WhatsApp/Twilio → Telegram + Gemini + Python |
| May 10, 2025 | Simulated startup critique panel — sharpened positioning |
| May 13, 2025 | Formal project plan diagrams drawn |
| May 18, 2025 | This README created, repo initialized for tracking |

---

## Running locally

```bash
# Clone
git clone https://github.com/YOUR_USERNAME/bhasa.git
cd bhasa

# Install deps
pip install pyTelegramBotAPI google-generativeai

# Set env vars
export TELEGRAM_BOT_TOKEN="your_token_from_botfather"
export GEMINI_API_KEY="your_gemini_key"

# Run
python bot.py
```

---

## License

TBD