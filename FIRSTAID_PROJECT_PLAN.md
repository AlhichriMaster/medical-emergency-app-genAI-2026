# FirstAid Bridge App — Hackathon Project Plan
> GenAI Genesis 2026 · Team of 4 · Target Tracks: **Sun Life Health Hack** + **Best GenAI Hardware Hack**

---

## Project Summary

An Android-based first-aid companion that acts as a bridge between a user and emergency medical services. It journals health data daily, monitors for concerning patterns using agentic AI, and in an emergency: detects the event (via hardware button or fall detection), guides the user through first-aid steps, and delivers a structured AI-generated medical brief to EMS upon arrival.

---

## Tech Stack

### App (Python-based Android via Buildozer + Kivy)
| Component | Tool |
|---|---|
| App framework | **Kivy** + **Buildozer** (Python → Android APK) |
| LLM inference | **OpenAI GPT-4o-mini** or **Gemma 3** (local via llama.cpp) |
| Speech-to-text | **Whisper** (openai-whisper, runs locally on device or server) |
| Vector DB | **ChromaDB** (lightweight, embeds in app) |
| Embeddings | **sentence-transformers** (`all-MiniLM-L6-v2`) |
| Local DB | **SQLite** (via Python `sqlite3`) |
| Wearable data | **Android Health Connect API** (via Kivy Android bridge) |
| Push notifications | **Firebase Cloud Messaging (FCM)** via Python backend |
| Background tasks | **APScheduler** (nightly agent scheduler) |

### Hardware
| Component | Tool |
|---|---|
| Physical button | Pressure sensor / tactile switch |
| Microcontroller | **Arduino Nano** or **ESP32** |
| Communication | **Bluetooth LE** (ESP32 preferred for native BLE) |
| Android BT bridge | **Kivy BLE plugin** or `bleak` over ADB bridge |

### Backend (lightweight, optional for demo)
| Component | Tool |
|---|---|
| Server | **FastAPI** (Python) |
| Hosting | **Railway** or **Render** (free tier, fast deploy) |
| Email delivery | **SendGrid** (free tier) |
| SMS delivery | **Twilio** (free trial) |

---

## Architecture Overview

```
INPUT LAYER
  ├── Medical profile (text)
  ├── Text journal (daily notes)
  ├── Audio journal (Whisper → transcript → embed)
  ├── Gyroscope (Android sensor API → fall detection)
  └── Hardware button (Arduino ESP32 → BLE → app)
         ↓
PROCESSING LAYER
  ├── Embedding pipeline (text/audio → ChromaDB vectors)
  ├── Android Health Connect API (wearable data ingestion)
  └── Anomaly detector (gyroscope outlier classifier)
         ↓
STORAGE LAYER
  ├── ChromaDB (vector store: journal embeddings)
  └── SQLite (structured: profile, metadata, timestamps)
         ↓
AGENT LAYER  [LLM — GPT-4o-mini / Gemma 3]
  ├── Profile Agent      → nightly, updates medical history from journals
  ├── Journal Agent      → RAG scan, surfaces patterns → push notification
  ├── Emergency Agent    → real-time first-aid guidance (text + TTS audio)
  └── EMS Summary Agent  → RAG retrieval → structured medical brief
         ↓
OUTPUT LAYER
  ├── Nightly profile update (auto-written to SQLite)
  ├── Push notification (pattern alerts to user)
  ├── Text + audio guidance (on-screen + TTS during emergency)
  └── EMS brief delivery (email + SMS on occurrence trigger)
```

---

## Team Structure & Parallel Workstreams

The team is split into four parallel workstreams that can operate independently from the start and integrate at defined checkpoints.

| Member | Role | Primary Responsibilities |
|---|---|---|
| **Dev A** | App Core + UI | Kivy app shell, profile screen, journal screen, screen bypass on lock, app navigation |
| **Dev B** | AI / Agent Pipeline | Embedding pipeline, ChromaDB setup, LLM integration, all 4 agents, RAG query logic |
| **Dev C** | Hardware + Sensors | Arduino/ESP32 BLE setup, Android BLE bridge, gyroscope anomaly detector |
| **Dev D** | Backend + Comms | FastAPI server, FCM notifications, SendGrid email, Twilio SMS, EMS brief delivery |

Each workstream exposes a simple interface for integration. Devs should not block on each other — mock interfaces where needed.

---

## Timeline

The hackathon is approximately **24 hours**. This plan assumes a rolling start with check-ins at hours 6, 12, 18, and 22.

---

### Phase 0 — Setup (Hours 0–1) · ALL MEMBERS

**Objective:** Shared foundation so all four workstreams can start in parallel.

**Tasks:**
- [ ] Create shared GitHub repo, agree on branch strategy (`main` + per-member feature branches)
- [ ] Decide: GPT-4o-mini (API key needed) vs Gemma 3 local (no key, heavier setup). **Recommend GPT-4o-mini for speed.**
- [ ] Set up shared `.env` file template (API keys, Twilio/SendGrid credentials)
- [ ] All members: `pip install kivy buildozer openai chromadb sentence-transformers openai-whisper apscheduler fastapi` in shared virtualenv
- [ ] Dev A builds skeleton Kivy app (3 screens: Profile, Journal, Emergency) — pushes by end of hour 1
- [ ] Agree on data schemas: profile JSON format, journal entry format, ChromaDB collection names

**Done when:** All 4 members can run the skeleton app and import shared modules without errors.

---

### Phase 1 — Core Pipelines (Hours 1–6) · PARALLEL

Each dev works independently on their workstream.

#### Dev A — App Core + UI
**Objective:** Working app screens with data input and local persistence.

**Tasks:**
- [ ] Profile screen: form with fields (name, blood type, allergies, medications, conditions, emergency contacts). Saves to SQLite on submit.
- [ ] Text journal screen: text input + timestamp + save button. Entries saved to SQLite with entry ID.
- [ ] Audio journal screen: record button → saves audio file locally. (Transcription handled by Dev B's pipeline — just save the file path for now.)
- [ ] Emergency screen: large "EMERGENCY" button (software fallback for hardware), shows first-aid guidance text. Lock screen bypass using `WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON` via Android Kivy bridge.
- [ ] Navigation between screens.

**Done when:** User can fill profile, write a journal entry, record audio, and reach the emergency screen.

#### Dev B — AI / Agent Pipeline
**Objective:** Embedding pipeline + at least 2 agents working end-to-end.

**Tasks:**
- [ ] Set up ChromaDB with two collections: `journal_embeddings`, `profile_embeddings`
- [ ] Text embedding function: `embed_text(text: str) -> vector` using sentence-transformers
- [ ] Audio transcription function: `transcribe_audio(filepath: str) -> str` using Whisper
- [ ] `ingest_journal_entry(text: str)` — embeds and stores in ChromaDB, updates SQLite
- [ ] **Journal Agent**: APScheduler job (every 6 hours in demo, nightly in prod). Retrieves last 7 days of embeddings, queries LLM: *"Identify any health patterns worth flagging."* Output: notification text or None.
- [ ] **Profile Agent**: Scheduled job. Queries journals for anything profile-worthy. Appends to profile summary in SQLite.
- [ ] LLM wrapper: `query_llm(system_prompt, user_prompt) -> str` using OpenAI SDK.

**Done when:** Can ingest a text entry, embed it, and have the Journal Agent return a pattern string.

#### Dev C — Hardware + Sensors
**Objective:** Button press and fall detection both registering in the app.

**Tasks:**
- [ ] Flash ESP32 with BLE peripheral sketch. Button press sends BLE notification with characteristic UUID.
- [ ] Android BLE bridge in Kivy: scan for ESP32, connect, subscribe to characteristic. On notification → call `trigger_emergency()` in app.
- [ ] Gyroscope reader: use Android SensorManager via Kivy android bridge. Poll accelerometer + gyroscope at 50Hz.
- [ ] Anomaly detector: simple threshold classifier. If magnitude of acceleration vector > X and rate of change > Y for Z milliseconds → `trigger_emergency()`. (Start with hardcoded thresholds; tune with real drops.)
- [ ] `trigger_emergency()` stub: prints "EMERGENCY TRIGGERED" for now. Integration with Dev D in Phase 2.

**Done when:** Pressing the physical button and simulating a drop both print "EMERGENCY TRIGGERED" to console.

#### Dev D — Backend + Comms
**Objective:** FastAPI backend live, SMS and email sending verified.

**Tasks:**
- [ ] FastAPI app with endpoints:
  - `POST /notify` — sends push notification via FCM
  - `POST /ems-brief` — sends email + SMS with brief payload
  - `POST /emergency-contact` — SMS to emergency contacts list
- [ ] SendGrid integration: `send_email(to, subject, body)` 
- [ ] Twilio integration: `send_sms(to, body)`
- [ ] FCM integration: `send_push(device_token, title, body)`
- [ ] Test all three with hardcoded payloads. Confirm delivery.
- [ ] Host on Railway or Render (free tier). Get public URL.

**Done when:** Can hit `/ems-brief` from Postman and receive a test email + SMS.

---

### Phase 2 — Integration Checkpoint (Hour 6) · ALL MEMBERS

**Objective:** Connect all four workstreams. First full flow from input to output.

**Tasks (together, ~45 min):**
- [ ] Dev A integrates Dev B's `ingest_journal_entry()` — journal save now also embeds
- [ ] Dev A integrates Dev C's `trigger_emergency()` — button/fall now shows Emergency screen
- [ ] Dev A calls Dev D's `/notify` endpoint when Journal Agent fires a pattern alert
- [ ] Dev B's Emergency Agent is wired to Emergency screen: on trigger, LLM generates first-aid steps, app displays them as text + plays TTS audio (use `pyttsx3` or Android TTS)
- [ ] Dev D's `/ems-brief` is called when emergency is triggered: profile + journal summary sent to preset email

**Integration test:** Enter fake profile → write 3 journal entries → press hardware button → verify: Emergency screen appears, TTS guidance plays, email received with medical brief.

**If hardware button not working yet:** use on-screen software button as fallback. Do NOT lose time here — move on.

---

### Phase 3 — Core Feature Polish (Hours 7–16) · PARALLEL

All devs return to their workstreams to harden and polish features.

#### Dev A — UI Polish
- [ ] Emergency screen: countdown timer ("EMS called — estimated wait: stay calm"), animated pulsing alert indicator
- [ ] Lock screen bypass: ensure Emergency screen appears even when phone is locked
- [ ] Journal screen: show last 5 entries as a feed below input
- [ ] Profile screen: show AI-generated profile summary (from Dev B's Profile Agent) as a card
- [ ] "Was this helpful?" feedback button on notification (stores boolean in SQLite for Dev B)

#### Dev B — EMS Summary Agent + RAG Hardening
- [ ] **EMS Summary Agent**: most important feature. Given a trigger event, retrieves top-K most relevant journal entries via cosine similarity, formats them into a structured brief:
  ```
  PATIENT BRIEF — [timestamp]
  Name: X | Blood type: Y | Allergies: Z
  Medications: ...
  Relevant recent entries:
  - [date]: "chest tightness after climbing stairs"
  - [date]: "shortness of breath, felt dizzy"
  Pattern flag: Recurring cardiorespiratory symptoms over 14 days.
  ```
- [ ] Tune Journal Agent prompts — reduce false positives, sharpen pattern language
- [ ] Add feedback loop: if user marked notification "not helpful", adjust retrieval window

#### Dev C — Gyroscope Tuning + Reliability
- [ ] Test and tune fall detection thresholds with real device drops (use a cushion)
- [ ] Add a 3-second confirmation window after fall detection before triggering (prevents false positives from setting phone down hard)
- [ ] BLE reconnect logic: if ESP32 disconnects, auto-reconnect on resume
- [ ] Stretch: add a haptic feedback pulse on button press confirmation

#### Dev D — EMS Brief Formatting + Contact Logic
- [ ] SMS to emergency contacts: on trigger, send `"[Name] has triggered an emergency at [location] at [time]. EMS has been contacted."`
- [ ] Email brief: HTML formatted, clean, readable by paramedics in 10 seconds
- [ ] Location: use Android GPS via Kivy to include coordinates in SMS/email
- [ ] Stretch: AI voice call to emergency contact using Twilio Programmable Voice

---

### Phase 4 — Demo Prep + Buffer (Hours 17–21) · ALL MEMBERS

**Objective:** Rock-solid demo flow. No new features. Fix bugs only.

**Tasks:**
- [ ] Pre-populate app with 2 weeks of realistic fake journal entries (write 10–15 entries covering chest tightness, shortness of breath, dizziness) — makes the EMS summary demo compelling
- [ ] Pre-fill a complete medical profile (fictional patient: Sarah, 54, hypertension, metformin)
- [ ] Full demo run-through: all 4 members watch, time it (target: under 3 minutes)
- [ ] Identify top 3 likely judge questions and prepare answers:
  - *"How does this differ from Apple Watch fall detection?"* → Answer: EMS brief with personalized journal history. No wearable required. Open-source, Android-native.
  - *"Can you actually call 911 from an app?"* → Answer: We trigger a pre-filled 911 dialer with one tap. We also SMS emergency contacts and email the medical brief automatically.
  - *"What makes this agentic?"* → Answer: Three autonomous agents run on schedules and act without user input — Profile Agent, Journal Agent, Emergency Agent.
- [ ] Write Devpost submission description (Dev D drafts, all review)
- [ ] Record 60-second demo video as backup in case live demo fails

---

### Phase 5 — Final Submission (Hours 22–24)

- [ ] Final APK build via Buildozer — test on real device
- [ ] Push all code to GitHub, clean README with setup instructions
- [ ] Submit on Devpost: description, GitHub link, demo video, team members
- [ ] Prepare 3-minute live pitch:
  - 30s: problem ("Every second matters in an emergency. Your phone knows nothing about you.")
  - 60s: live demo (journal entry → pattern alert → button press → EMS brief email)
  - 30s: technical architecture (show diagram)
  - 30s: prize track alignment (Sun Life + Hardware Hack)
  - 30s: what's next (real 911 API partnership, dentist integration for Sun Life)

---

## Feature Priority Matrix

| Feature | Priority | Owner | Status |
|---|---|---|---|
| Medical profile (text, SQLite) | P0 — must ship | Dev A | — |
| Text journaling + embedding | P0 — must ship | Dev A + B | — |
| Journal Agent (pattern alerts) | P0 — must ship | Dev B | — |
| EMS Summary Agent | P0 — must ship | Dev B | — |
| Emergency screen + TTS guidance | P0 — must ship | Dev A + B | — |
| Hardware button (ESP32 BLE) | P1 — high value | Dev C | — |
| Fall detection (gyroscope) | P1 — high value | Dev C | — |
| SMS to emergency contacts | P1 — high value | Dev D | — |
| Email EMS brief | P1 — high value | Dev D | — |
| Audio journaling (Whisper) | P2 — nice to have | Dev A + B | — |
| Android Health Connect | P2 — nice to have | Dev C | — |
| AI voice call (Twilio Voice) | P3 — stretch | Dev D | — |
| Feedback loop on notifications | P3 — stretch | Dev A + B | — |
| Profile Agent (nightly update) | P2 — nice to have | Dev B | — |

---

## Risk Register

| Risk | Likelihood | Mitigation |
|---|---|---|
| Buildozer / Kivy Android build fails | Medium | Test APK build at Hour 6, not Hour 22. Have a Kivy desktop demo as backup. |
| ESP32 BLE won't pair with Android | Medium | Use on-screen software button as fallback from the start. Hardware is bonus, not core. |
| GPT-4o-mini rate limits hit during demo | Low | Cache the EMS brief generation result after first run. Pre-generate for demo profile. |
| Whisper too slow on device | Medium | Run Whisper on FastAPI backend instead of on-device. |
| Twilio/SendGrid free tier limits | Low | Test all sending early (hour 2). Use real credentials, not test mode. |
| Fall detection false positives | Medium | Add 3-second confirmation window. Tune thresholds with real tests in hour 8–10. |

---

## Integration Contract (Shared Interfaces)

All members agree to these function signatures by Hour 1 so workstreams don't block each other.

```python
# Dev B exposes to Dev A:
def ingest_journal_entry(text: str, timestamp: str) -> None: ...
def transcribe_audio(filepath: str) -> str: ...  # returns transcript
def get_profile_summary() -> str: ...  # returns AI-written profile narrative
def run_journal_agent() -> str | None: ...  # returns alert text or None

# Dev B exposes to Dev D:
def generate_ems_brief(trigger_timestamp: str) -> dict: ...
# returns: {"patient_name": ..., "profile": ..., "relevant_entries": [...], "pattern_flag": ...}

# Dev C exposes to Dev A:
def trigger_emergency() -> None: ...  # called by button press OR fall detection

# Dev D exposes to Dev A:
def send_pattern_alert(message: str) -> None: ...  # FCM push notification
def send_ems_brief(brief: dict, location: str) -> None: ...  # email + SMS
def notify_emergency_contacts(name: str, location: str, time: str) -> None: ...
```

---

## Demo Script (3 minutes)

**Setup:** Phone on table with fake profile loaded. ESP32 button visible. Presenter narrates.

1. **(0:00–0:20)** Open app. Show profile screen: "Meet Sarah, 54, hypertension, takes metformin." Scroll through 2 weeks of journal entries. "Sarah journals how she feels every day."

2. **(0:20–0:50)** Show a push notification: *"You've mentioned shortness of breath 3 times this week — consider discussing with your doctor."* "Our Journal Agent monitors her entries and flags patterns. No human reviewed this. An AI agent did, overnight."

3. **(0:50–1:30)** Press the hardware button. Emergency screen appears instantly. TTS plays: *"Help is on the way. You are not alone. Sit down, stay calm. If you have chest pain, do not eat or drink anything."* "The physical button works even if Sarah can't look at her phone."

4. **(1:30–2:10)** Show the email arriving in real time: structured EMS brief. Read one line: *"Patient has documented history of shortness of breath post-exertion over 14 days. Possible cardiorespiratory concern."* "Paramedics see this the moment they arrive. No family member needs to remember Sarah's medications under pressure."

5. **(2:10–2:40)** Show architecture diagram briefly. "Three autonomous agents. Vector database. Local-first. No cloud dependency required for the core app."

6. **(2:40–3:00)** "We're targeting Sun Life's agentic health track and the Hardware Hack. This isn't a prototype — this is a deployable tool."

---

*Last updated: GenAI Genesis 2026 hackathon prep*
