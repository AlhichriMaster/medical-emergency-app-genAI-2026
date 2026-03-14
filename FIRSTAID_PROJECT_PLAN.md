# FirstAid Bridge App — Hackathon Project Plan (Backboard + Gradium Edition)
> GenAI Genesis 2026 · Team of 4 · Target Tracks: **Sun Life Health Hack** + **Best GenAI Hardware Hack**

---

## What Changed: Why Backboard

In the original plan, Dev B was responsible for manually wiring together:
- ChromaDB (vector database)
- sentence-transformers (embedding generation)
- A custom RAG retrieval pipeline
- Manual agent-to-agent memory passing via shared SQLite state

**All of that is now replaced by a single Backboard API.**

Backboard is a unified AI infrastructure service that provides persistent memory, embeddings, RAG, stateful thread management, and LLM routing in one API. This frees Dev B from infrastructure work and lets them focus entirely on prompt engineering and agent logic — the parts that actually win hackathons.

### What Backboard replaces

| Old component | Replaced by |
|---|---|
| ChromaDB | Backboard's built-in vector storage |
| sentence-transformers | Backboard's automatic embedding pipeline |
| Custom RAG retrieval logic | Backboard's hybrid BM25 + vector RAG layer |
| Manual memory passing between agents | Backboard's native shared memory across agents |
| OpenAI SDK (direct calls) | Backboard's unified LLM API (GPT-4o-mini via BYOK) |
| APScheduler memory state reconstruction | Backboard's stateful threads — persist across restarts automatically |

### What stays

| Component | Reason |
|---|---|
| SQLite (one small table) | Storing structured non-AI data: emergency contacts list, phone numbers, GPS coordinates, app preferences. Backboard handles AI memory; SQLite handles the phone book. |
| FastAPI backend | SMS via Twilio, email via SendGrid, FCM push notifications — none of these are AI tasks |
| Arduino + ESP32 BLE | Hardware layer — unchanged |
| Android gyroscope + Kivy | Sensor layer — unchanged |
| Gradium (STT + TTS) | Real-time streaming speech-to-text for audio journaling AND text-to-speech for Emergency Agent voice guidance. Replaces both Whisper (ASR) and pyttsx3 (TTS) in one API. |

### Pricing for the hackathon

Sign up for the **Education plan at $5/month**. For a 24-hour hackathon with low request volume, this covers everything. RAG reads cost $0.0038 each and Memory operations $0.0038–$0.01 each — at hackathon scale this will cost less than $1 total in usage on top of the plan minimum. LLM tokens are billed as passthrough at whatever the underlying model charges.

**Gradium pricing:** Sign up at gradium.ai and use their developer/free tier. Audio STT costs 3 credits per second of audio. At hackathon volumes (a few minutes of journaling total) this is negligible. You also get TTS included — no separate TTS service needed.

---

## Revised Tech Stack

### App (Python-based Android via Buildozer + Kivy)

| Component | Tool |
|---|---|
| App framework | **Kivy** + **Buildozer** (Python → Android APK) |
| AI memory + RAG + LLM routing | **Backboard.io API** (single unified service) |
| LLM model | **GPT-4o-mini** via Backboard BYOK (bring your own OpenAI key) |
| Speech-to-text (STT) | **Gradium API** — real-time streaming WebSocket, words appear as user speaks |
| Text-to-speech (TTS) | **Gradium API** — same service, expressive low-latency voice for Emergency Agent |
| Structured local storage | **SQLite** (emergency contacts, GPS prefs, app config only) |
| Push notifications | **Firebase Cloud Messaging (FCM)** via FastAPI backend |
| Background scheduler | **APScheduler** (triggers agents on schedule — Backboard maintains the memory state) |
| Wearable data | **Android Health Connect API** via Kivy Android bridge |

### Hardware

| Component | Tool |
|---|---|
| Physical button | Pressure sensor / tactile switch |
| Microcontroller | **ESP32** (preferred — native BLE) |
| Communication | **Bluetooth LE** |
| Android BLE bridge | Kivy BLE plugin |

### Backend (lightweight)

| Component | Tool |
|---|---|
| Server | **FastAPI** (Python) |
| Hosting | **Railway** or **Render** (free tier) |
| Email | **SendGrid** (free tier) |
| SMS | **Twilio** (free trial) |
| STT + TTS | **Gradium API** (cloud WebSocket — no server-side offload needed) |

---

## How Backboard Works in Your App (Conceptually)

Backboard uses the concept of **threads** — a thread is a persistent, stateful conversation between your app and an LLM. Every message you add to a thread is automatically embedded and stored. Every LLM call against a thread automatically retrieves the most relevant memory from that thread's history before generating a response.

You create **one thread per user**. That thread lives forever across app restarts, model changes, and agent calls. All four agents read from and write to the same thread — which means they automatically share context without any plumbing code from you.

```
ONE BACKBOARD THREAD (per user)
  ├── Contains: all journal entries (auto-embedded by Backboard)
  ├── Contains: medical profile facts (written as messages)
  ├── Contains: agent findings ("pattern: recurring chest tightness")
  ├── Contains: timestamps, session metadata
  └── Shared across: Profile Agent, Journal Agent, Emergency Agent, EMS Agent
```

When the Journal Agent runs, it calls the thread's RAG endpoint and asks "what health patterns have emerged in the last 7 days?" Backboard retrieves the semantically relevant entries, injects them into the LLM context, and returns the answer. The Journal Agent never touches a vector database directly — Backboard handles all of that invisibly.

When the Emergency Agent fires, it queries the same thread and instantly has access to everything the Journal Agent already found, because it's all in shared memory. This is the key upgrade over the original plan.

---

## Architecture Overview (Backboard Edition)

```
INPUT LAYER
  ├── Medical profile (text → Backboard thread message)
  ├── Text journal (text → Backboard thread message, auto-embedded)
  ├── Audio journal (Gradium STT stream → live transcript → Backboard thread message)
  ├── Gyroscope (Android sensor → fall detection → trigger_emergency())
  └── Hardware button (ESP32 BLE → Android → trigger_emergency())
         ↓
BACKBOARD LAYER  [replaces ChromaDB + sentence-transformers + RAG pipeline]
  ├── Persistent thread (one per user, survives app restarts)
  ├── Automatic embedding of all messages
  ├── Hybrid RAG (BM25 + vector) on every LLM call
  ├── Shared memory across all agents
  └── GPT-4o-mini routing via BYOK
         ↓
AGENT LAYER  [pure prompt logic — no infrastructure wiring needed]
  ├── Profile Agent      → scheduled, queries thread for profile updates
  ├── Journal Agent      → scheduled, queries thread for health patterns
  ├── Emergency Agent    → event-triggered, real-time first-aid guidance
  └── EMS Summary Agent  → event-triggered, structured medical brief from thread
         ↓
OUTPUT LAYER
  ├── Profile auto-update (written back to Backboard thread)
  ├── Push notification (FCM via FastAPI)
  ├── Text + Gradium TTS audio guidance (on Emergency screen — expressive real voice)
  └── EMS brief delivery (SendGrid email + Twilio SMS via FastAPI)

SQLITE (thin, non-AI layer)
  └── emergency_contacts (name, phone, email)
  └── app_config (FCM token, GPS preference, notification settings)
```

---

## Team Structure & Parallel Workstreams

| Member | Role | Primary Responsibilities |
|---|---|---|
| **Dev A** | App Core + UI | Kivy app shell, all screens, Backboard thread creation on first launch, journal entry submission to Backboard, Gradium audio recording UI, lock screen bypass, navigation |
| **Dev B** | Agent Logic | All four agent prompts, Backboard API integration, Gradium STT/TTS integration, APScheduler jobs, agent response parsing |
| **Dev C** | Hardware + Sensors | ESP32 BLE firmware, Android BLE bridge in Kivy, gyroscope anomaly detector, `trigger_emergency()` function |
| **Dev D** | Backend + Comms | FastAPI server, FCM push notifications, SendGrid email, Twilio SMS, EMS brief formatting, GPS location |

**Critical note for Dev B:** In the original plan, Dev B spent significant time setting up ChromaDB, writing embedding functions, and building RAG retrieval logic. That entire workstream is gone. Backboard handles it. Dev B's job is now almost entirely **prompt engineering** — writing good system prompts for each agent and parsing the responses cleanly. Use the saved time to make the EMS brief output exceptional.

---

## Timeline

The hackathon is approximately **24 hours**. Check-ins at hours 6, 12, 18, and 22.

---

### Phase 0 — Setup (Hours 0–1) · ALL MEMBERS

**Objective:** Shared foundation so all four workstreams can start immediately in parallel.

**Tasks:**
- [ ] Create shared GitHub repo, agree on branch strategy (`main` + per-member feature branches)
- [ ] **Dev B: Sign up for Backboard Education plan ($5/month) — do this first, before anything else**
- [ ] Get Backboard API key from dashboard. Add to shared `.env` as `BACKBOARD_API_KEY`
- [ ] **Get Gradium API key from gradium.ai dashboard. Add to shared `.env` as `GRADIUM_API_KEY`**
- [ ] Get OpenAI API key (for GPT-4o-mini BYOK through Backboard). Add to `.env` as `OPENAI_API_KEY`
- [ ] Add remaining credentials to `.env` template: `TWILIO_SID`, `TWILIO_AUTH`, `SENDGRAM_KEY`, `FCM_SERVER_KEY`
- [ ] All members: `pip install kivy buildozer apscheduler fastapi requests websockets`
- [ ] **Note: No `pip install chromadb`, `pip install sentence-transformers`, or `pip install openai-whisper` — Backboard replaces the first two, Gradium replaces Whisper via WebSocket API**
- [ ] Dev B: Create the user's Backboard thread via API. Save `thread_id` to SQLite `app_config` table on first launch. This thread is the user's permanent memory store.
- [ ] Dev A: Push skeleton Kivy app (3 screens: Profile, Journal, Emergency) by end of hour 1
- [ ] Agree on shared data schema: what profile fields exist, what a journal entry message looks like when written to Backboard

**Done when:** Dev B can create a Backboard thread, write a test message to it, and query it back successfully. All members can run the skeleton app.

---

### Phase 1 — Core Pipelines (Hours 1–6) · PARALLEL

#### Dev A — App Core + UI

**Objective:** Working app screens with data entry that writes to Backboard.

**Tasks:**
- [ ] **Profile screen:** Form with fields (name, DOB, blood type, allergies, medications, conditions, emergency contacts). On submit, each field is written to the Backboard thread as a structured message: `"[PROFILE] Blood type: O+. Allergies: penicillin, shellfish. Medications: metformin 500mg."` Emergency contacts go to SQLite (not Backboard — they're phone numbers, not health memory).
- [ ] **Text journal screen:** Text input + timestamp + save button. On save, calls `backboard.write_journal(text, timestamp)` from Dev B's module. Shows last 5 entries as a simple feed (query Backboard for recent messages).
- [ ] **Audio journal screen:** Record button → opens Gradium STT WebSocket stream. As Gradium returns partial transcripts, display them live on screen as captions (user sees words appearing as they speak — far more impressive than Whisper's batch approach). When VAD detects end of speech, transcript is complete and auto-submitted to Backboard. No "stop" button needed — Gradium's semantic VAD handles turn detection automatically.
- [ ] **Emergency screen:** Large software "EMERGENCY" button as fallback for hardware. Calls `trigger_emergency()`. Shows first-aid guidance text streamed from Backboard. Lock screen bypass using `WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON` via Kivy Android bridge.
- [ ] Navigation between all screens.

**Done when:** User can fill profile (written to Backboard thread), write a journal entry (written to Backboard thread), and reach the emergency screen.

#### Dev B — Backboard Integration + Agent Logic

**Objective:** Backboard fully wired, at least 2 agents returning real output.

**Core Backboard API patterns (Python `requests`):**

```python
import requests, os

BACKBOARD_BASE = "https://api.backboard.io"  # confirm exact base URL from docs
HEADERS = {
    "Authorization": f"Bearer {os.getenv('BACKBOARD_API_KEY')}",
    "Content-Type": "application/json"
}

def write_to_thread(thread_id: str, content: str, role: str = "user") -> dict:
    """Write a message (journal entry, profile fact, agent finding) to the thread."""
    return requests.post(
        f"{BACKBOARD_BASE}/threads/{thread_id}/messages",
        headers=HEADERS,
        json={"role": role, "content": content}
    ).json()

def query_thread(thread_id: str, prompt: str, system_prompt: str = "") -> str:
    """Ask the LLM a question against the thread's full memory. Backboard handles RAG."""
    response = requests.post(
        f"{BACKBOARD_BASE}/threads/{thread_id}/run",
        headers=HEADERS,
        json={
            "model": "openai/gpt-4o-mini",  # BYOK routing via Backboard
            "system": system_prompt,
            "message": prompt
        }
    ).json()
    return response["content"]  # adjust key per actual Backboard response schema
```

**Note:** Confirm exact endpoint paths and response schema from the Backboard quickstart docs at app.backboard.io/quickstart before the hackathon starts. The pattern above reflects the documented behavior but field names may differ slightly.

**Tasks:**
- [ ] `create_user_thread() -> str` — creates a Backboard thread on first app launch, saves `thread_id` to SQLite `app_config`. This is called once, ever.
- [ ] `write_journal_entry(thread_id, text, timestamp)` — writes `f"[JOURNAL {timestamp}] {text}"` to thread. Backboard auto-embeds it.
- [ ] `stream_audio_journal(thread_id, audio_stream)` — opens a Gradium STT WebSocket, streams live PCM audio chunks, accumulates transcript as words arrive in real time, detects end-of-turn via Gradium's semantic VAD, then calls `write_journal_entry()` with the completed transcript. The key difference from Whisper: the user sees words appearing on screen *while they speak*, not after they stop.

```python
import asyncio, websockets, json, os

GRADIUM_STT_WS = "wss://us.api.gradium.ai/api/speech/asr"
GRADIUM_TTS_WS = "wss://us.api.gradium.ai/api/speech/tts"

async def stream_audio_journal(thread_id: str, audio_stream, on_partial=None) -> str:
    """
    Streams live PCM audio to Gradium STT via WebSocket.
    Calls on_partial(text) with interim results so UI can show live captions.
    On VAD end-of-turn signal, writes completed transcript to Backboard.
    Returns the final full transcript string.
    """
    transcript = ""
    async with websockets.connect(
        GRADIUM_STT_WS,
        extra_headers={"Authorization": f"Bearer {os.getenv('GRADIUM_API_KEY')}"}
    ) as ws:
        await ws.send(json.dumps({
            "json_config": {"language": "en", "delay_in_frames": 10}
        }))
        async for chunk in audio_stream:           # raw 24kHz mono PCM bytes
            await ws.send(chunk)
            try:
                msg = json.loads(await asyncio.wait_for(ws.recv(), timeout=0.01))
                if "text" in msg and on_partial:
                    on_partial(msg["text"])         # update live caption on screen
                    transcript += msg["text"]
                # VAD: end-of-turn when inactivity probability > 0.5 at 2s horizon
                if msg.get("vad", {}).get(2, {}).get("inactivity_prob", 0) > 0.5:
                    break
            except asyncio.TimeoutError:
                continue
    if transcript.strip():
        write_journal_entry(thread_id, transcript.strip(), timestamp=now())
    return transcript.strip()

async def speak_emergency_guidance(text: str) -> None:
    """
    Streams text to Gradium TTS WebSocket, plays back expressive PCM audio.
    Used by the Emergency Agent to speak first-aid instructions aloud.
    Replaces pyttsx3 — Gradium voice sounds human, not robotic.
    """
    async with websockets.connect(
        GRADIUM_TTS_WS,
        extra_headers={"Authorization": f"Bearer {os.getenv('GRADIUM_API_KEY')}"}
    ) as ws:
        await ws.send(json.dumps({
            "json_config": {"voice_id": "YOUR_GRADIUM_VOICE_ID", "model_name": "default"}
        }))
        await ws.send(json.dumps({"text": text}))
        async for message in ws:
            audio_chunk = json.loads(message).get("audio")
            if audio_chunk:
                play_pcm_chunk(audio_chunk)         # pipe to Android audio output
```

**Note:** Replace `"YOUR_GRADIUM_VOICE_ID"` with a voice ID from the Gradium dashboard. Pick a calm, clear voice — not energetic. The Emergency Agent needs to sound reassuring, not excited.
- [ ] `write_profile(thread_id, profile_dict)` — formats profile fields into a single `[PROFILE]` message and writes to thread.
- [ ] **Journal Agent** (APScheduler, every 6 hours):
  ```python
  def run_journal_agent(thread_id):
      result = query_thread(
          thread_id,
          prompt="Review the last 7 days of journal entries. Identify any health patterns worth flagging to the user. If you find something significant, respond with a single clear sentence starting with 'ALERT:'. If nothing significant, respond with 'CLEAR'.",
          system_prompt="You are a health pattern monitor. Be conservative — only flag genuine recurring symptoms or concerning patterns, not one-off events."
      )
      if result.startswith("ALERT:"):
          return result.replace("ALERT:", "").strip()
      return None
  ```
- [ ] **Profile Agent** (APScheduler, nightly):
  ```python
  def run_profile_agent(thread_id):
      result = query_thread(
          thread_id,
          prompt="Based on all journal entries so far, identify any facts that should be added to this patient's medical profile — recurring conditions, observed patterns, or relevant history not already in the profile. Respond in the format: '[PROFILE UPDATE] <finding>'. If nothing new, respond 'NO UPDATE'.",
          system_prompt="You are a medical profile curator. Only add facts that are medically significant and clearly evidenced by the journal entries."
      )
      if "PROFILE UPDATE" in result:
          write_to_thread(thread_id, result, role="assistant")  # writes finding back to shared memory
      return result
  ```

**Done when:** Can write a journal entry to Backboard, run Journal Agent, and get a meaningful pattern string back.

#### Dev C — Hardware + Sensors

**Objective:** Button press and fall detection both calling `trigger_emergency()`.

**Tasks:**
- [ ] Flash ESP32 with BLE peripheral sketch. Button press sends BLE notification with a fixed characteristic UUID.
- [ ] Android BLE bridge in Kivy: scan for ESP32, connect, subscribe to characteristic. On notification → call `trigger_emergency()`.
- [ ] Gyroscope reader: use Android SensorManager via Kivy android bridge. Poll accelerometer at 50Hz.
- [ ] Fall detection classifier: if magnitude of acceleration vector exceeds threshold for N consecutive samples → start 3-second confirmation window → if not cancelled → call `trigger_emergency()`.
- [ ] `trigger_emergency()` stub: prints "EMERGENCY TRIGGERED" + timestamp for now. Full wiring in Phase 2.
- [ ] GPS location fetch: use Android LocationManager via Kivy bridge. `get_current_location() -> (lat, lng)` used in Phase 2 for SMS.

**Done when:** Physical button press and simulated drop both print "EMERGENCY TRIGGERED" to console.

#### Dev D — Backend + Comms

**Objective:** FastAPI live, all three delivery methods (FCM, email, SMS) verified working.

**Tasks:**
- [ ] FastAPI app with endpoints:
  - `POST /notify` — body: `{device_token, title, message}` → FCM push notification
  - `POST /ems-brief` — body: `{to_email, to_phone, brief_text, patient_name, location}` → SendGrid email + Twilio SMS
  - `POST /alert-contacts` — body: `{contacts: [{name, phone}], patient_name, location, timestamp}` → Twilio SMS to each contact
- [ ] SendGrid: `send_email(to, subject, html_body)`
- [ ] Twilio: `send_sms(to, body)`
- [ ] FCM: `send_push(device_token, title, body)`
- [ ] EMS brief HTML email template: clean, readable in 10 seconds, structured sections (Patient Info, Medications, Allergies, Relevant History, Pattern Flags)
- [ ] Deploy to Railway or Render. Get public URL. Add to shared `.env` as `BACKEND_URL`.
- [ ] Test all three delivery methods with hardcoded payloads. Confirm delivery to real phone/inbox.

**Done when:** Can hit `/ems-brief` from Postman and receive a formatted email + SMS on a real device.

---

### Phase 2 — Integration Checkpoint (Hour 6) · ALL MEMBERS

**Objective:** Full end-to-end flow working. Input → Backboard → Agent → Output.

**Tasks (together, ~45 minutes):**
- [ ] Dev A wires `write_journal_entry()` into journal save button — entries now flow to Backboard
- [ ] Dev A wires `write_profile()` into profile form submit
- [ ] Dev A wires Dev C's `trigger_emergency()` to Emergency screen — hardware button now shows Emergency screen
- [ ] Dev B's Emergency Agent is wired to Emergency screen: on trigger, query Backboard for first-aid guidance, stream response text to screen AND pipe simultaneously to `speak_emergency_guidance()` — Gradium TTS speaks the instructions aloud with a real expressive voice
- [ ] Dev B's EMS Summary Agent is wired to trigger: queries Backboard thread for relevant history, formats brief dict, passes to Dev D's `/ems-brief` endpoint
- [ ] Dev D's `/notify` is called when Journal Agent returns an ALERT — push notification lands on phone
- [ ] Dev D's `/alert-contacts` is called on emergency trigger — contacts from SQLite get SMS with location from Dev C's GPS function

**Integration test:** Fill fake profile → write 3 journal entries via app → press hardware button → verify: Emergency screen appears, TTS guidance plays, EMS brief email arrives, SMS lands on test phone.

**If hardware not working:** Use on-screen software button. Do NOT spend more than 10 minutes debugging BLE at this stage. Move on.

---

### Phase 3 — Core Feature Polish (Hours 7–16) · PARALLEL

#### Dev A — UI Polish
- [ ] Emergency screen: pulsing alert indicator, "Help is on the way" header, countdown timer display
- [ ] Lock screen bypass: verify Emergency screen appears even when phone is locked and screen is off
- [ ] Journal feed: query Backboard for last 5 messages tagged `[JOURNAL]`, display as timestamped cards
- [ ] Profile screen: show the latest `[PROFILE UPDATE]` from Backboard as an "AI Summary" card beneath the form
- [ ] "Was this helpful?" button on push notification response screen — stores boolean in SQLite for Dev B's feedback loop

#### Dev B — EMS Summary Agent (most important feature — own this)
- [ ] **EMS Summary Agent** — this is the centrepiece of your demo. Make it exceptional.
  ```python
  def run_ems_summary_agent(thread_id: str, trigger_context: str) -> dict:
      result = query_thread(
          thread_id,
          prompt=f"""
  An emergency has been triggered. Context: {trigger_context}.

  Using all available patient memory, generate a structured EMS medical brief in exactly this format:

  PATIENT BRIEF
  Name: <name>
  DOB: <dob>
  Blood Type: <blood_type>
  Allergies: <allergies or 'None documented'>
  Current Medications: <medications or 'None documented'>
  Known Conditions: <conditions or 'None documented'>

  RELEVANT RECENT HISTORY
  <bullet list of the 3-5 most medically relevant journal entries, with dates>

  PATTERN FLAGS
  <any recurring patterns the journal monitoring agent has flagged>

  ATTENDING NOTES
  <1-2 sentence clinical summary of what EMS should be aware of upon arrival>
  """,
          system_prompt="You are generating a medical brief for emergency responders. Be precise, factual, and clinical. Only include information that is documented in the patient's memory. Do not speculate."
      )
      return {"brief_text": result}
  ```
- [ ] Tune Journal Agent: run it against 2 weeks of fake data, adjust prompt until false positives are rare and true patterns surface reliably
- [ ] Add `[AGENT FINDING]` tag to any result written back to thread by Profile or Journal agents — makes it easy to distinguish agent output from user input in future queries
- [ ] Test EMS brief with pre-populated 2-week fake journal history (chest tightness, shortness of breath, dizziness entries). Output should be a clean, clinical document.
- [ ] **Gradium TTS voice selection:** test `speak_emergency_guidance()` with 2–3 different Gradium voice IDs from the dashboard. Pick the calmest, clearest one on the demo device's speaker. Lock in the voice ID in `.env` as `GRADIUM_VOICE_ID` before demo prep — do not leave this to the last hour.

#### Dev C — Hardware Hardening + Reliability
- [ ] Test fall detection with real device drops (use a cushion). Tune thresholds until reliable.
- [ ] 3-second confirmation window: after fall detected, show on-screen countdown "Fall detected — cancel?" before triggering emergency. Reduces false positives.
- [ ] BLE auto-reconnect: if ESP32 disconnects, auto-reconnect on app resume
- [ ] Stretch: haptic feedback pulse on successful button press confirmation

#### Dev D — EMS Brief Formatting + Contact Logic
- [ ] HTML email template: professional formatting, easy to scan in 10 seconds. Sections with colored headers: PATIENT INFO (blue), MEDICATIONS (orange), ALLERGIES (red), RELEVANT HISTORY (gray), PATTERN FLAGS (yellow), ATTENDING NOTES (green).
- [ ] SMS to emergency contacts: `"EMERGENCY: [Name] triggered an emergency alert at [location] at [time]. EMS has been contacted. This is an automated message from FirstAid Bridge."`
- [ ] Include Google Maps link in SMS using GPS coordinates from Dev C
- [ ] Stretch: Twilio Programmable Voice — AI voice call to primary emergency contact

---

### Phase 4 — Demo Prep + Buffer (Hours 17–21) · ALL MEMBERS

**Objective:** Flawless demo. No new features. Bugs only.

**Pre-populate for demo (do this together):**
- [ ] Create a complete fake patient profile: **Sarah Chen, 54, blood type A+, hypertension, Type 2 diabetes, takes metformin 500mg and lisinopril 10mg, allergic to penicillin**
- [ ] Write 14 fake journal entries over "2 weeks" directly to the Backboard thread via the app or a seeding script. Include:
  - 4 entries mentioning chest tightness or pressure (varying language: "weird feeling in chest", "pressure after stairs", "tight feeling", "chest discomfort")
  - 3 entries mentioning shortness of breath
  - 2 entries mentioning dizziness
  - 5 normal/neutral entries (headache, felt tired, good day, etc.)
- [ ] Run Journal Agent against seeded data — verify it flags a pattern
- [ ] Run EMS Summary Agent — verify output is clean, clinically credible, and demo-ready
- [ ] Full demo run-through: all 4 members watch, time it (target: under 3 minutes)

**Prepare answers to likely judge questions:**
- *"How does this differ from Apple Watch fall detection?"*
  Answer: Apple Watch detects the fall and calls 911. We do that too — but we also send paramedics a structured AI-generated medical brief built from weeks of health journaling. The paramedic knows about Sarah's chest tightness pattern before they walk through the door. Apple Watch doesn't do that.
- *"Can you actually call 911 from an app?"*
  Answer: Android does not allow automated 911 dialing via API. We trigger a pre-filled dialer with one tap, and simultaneously send the medical brief by email and SMS to emergency contacts automatically. In production, we'd partner with an emergency dispatch service for direct API integration.
- *"What makes this agentic?"*
  Answer: Three agents run autonomously without user prompting — the Profile Agent updates the medical record nightly, the Journal Agent scans for health patterns every 6 hours, and the Emergency Agent fires on detection. They all share memory through Backboard, so the Emergency Agent already knows what the Journal Agent found last week.
- *"Why Backboard over building your own vector database?"*
  Answer: Backboard leads both major AI memory benchmarks — 90.1% on LoCoMo and 93.4% on LongMemEval. For a medical application where missing a relevant journal entry could mean a paramedic is unprepared, memory accuracy isn't optional. We chose the best-in-class tool.
- *"Why Gradium over a simpler TTS like pyttsx3 or Android's built-in TTS?"*
  Answer: In an emergency, the voice someone hears needs to be calm, clear, and human-sounding — not robotic. Gradium was built by the team behind Moshi and Hibiki at Kyutai, former DeepMind and Meta researchers. It also handles both speech-to-text and text-to-speech in one API, which simplifies our stack. When Sarah is panicking, the quality of that voice matters.

**Devpost submission (Dev D drafts, all review):**
- [ ] Write project description
- [ ] Record 60-second backup demo video in case live demo fails
- [ ] Push clean README with setup instructions and architecture diagram to GitHub

---

### Phase 5 — Final Submission (Hours 22–24)

- [ ] Final APK build via Buildozer — test on real Android device
- [ ] Verify Backboard thread is populated and agents return correct output on real device
- [ ] Push all code to GitHub, tag release `v1.0-hackathon`
- [ ] Submit on Devpost: description, GitHub link, demo video, team members, track selections
- [ ] Prepare 3-minute live pitch:
  - **0:00–0:30** — Problem: *"Every second matters in an emergency. Your phone knows nothing about you. The paramedics who show up know nothing about your medical history. FirstAid Bridge fixes both."*
  - **0:30–1:30** — Live demo: journal entry → Journal Agent pattern alert notification → button press → Emergency screen + TTS → EMS brief email arrives in real time
  - **1:30–2:00** — Architecture: *"Powered by two best-in-class services: Backboard for AI memory — leading both industry memory benchmarks — and Gradium for voice, built by former DeepMind and Meta researchers. Our four agents share memory natively. The emergency voice guidance sounds human because it is human-grade audio AI."*
  - **2:00–2:30** — Prize alignment: *"We're targeting Sun Life's agentic health track — three autonomous agents, zero human prompting. And the hardware track — a physical ESP32 button that works even if Sarah can't see her screen."*
  - **2:30–3:00** — What's next: *"Real 911 dispatch API integration. Dental history support for the Sun Life dental coverage angle. A wearable integration that feeds continuous heart rate data into the same Backboard thread."*

---

## Feature Priority Matrix

| Feature | Priority | Owner | Status |
|---|---|---|---|
| Backboard thread creation on first launch | P0 — must ship | Dev B | — |
| Medical profile → Backboard thread | P0 — must ship | Dev A + B | — |
| Text journaling → Backboard thread | P0 — must ship | Dev A + B | — |
| Journal Agent (pattern alerts) | P0 — must ship | Dev B | — |
| EMS Summary Agent | P0 — must ship | Dev B | — |
| Emergency screen + TTS guidance | P0 — must ship | Dev A + B | — |
| FCM push notification (pattern alert) | P0 — must ship | Dev D | — |
| Email + SMS EMS brief delivery | P0 — must ship | Dev D | — |
| Hardware button (ESP32 BLE) | P1 — high value | Dev C | — |
| Fall detection (gyroscope) | P1 — high value | Dev C | — |
| SMS to emergency contacts | P1 — high value | Dev D | — |
| Audio journaling (Gradium STT → live captions → Backboard) | P2 — nice to have | Dev A + B | — |
| Profile Agent (nightly update) | P2 — nice to have | Dev B | — |
| Android Health Connect wearable data | P2 — nice to have | Dev C | — |
| Feedback loop on notifications | P3 — stretch | Dev A + B | — |
| AI voice call to contacts (Twilio Voice) | P3 — stretch | Dev D | — |

---

## Risk Register

| Risk | Likelihood | Mitigation |
|---|---|---|
| Backboard API endpoints differ from expected | Medium | Read the quickstart docs at app.backboard.io/quickstart in hour 0. Don't assume field names — verify with a live test call before writing any agent code. |
| Buildozer / Kivy Android build fails | Medium | Test APK build at Hour 6, not Hour 22. Keep a Kivy desktop build as demo fallback. |
| ESP32 BLE won't pair with Android | Medium | Software button fallback from hour 1. Hardware is a bonus prize, not the core demo. |
| Backboard rate limits hit during demo | Low | Pre-generate and cache the EMS brief for the demo patient after seeding. Demo runs from cache, not live generation. |
| Gradium WebSocket drops during demo | Low | Test the STT and TTS connections on the venue WiFi during setup. Pre-record a 30-second audio clip of the emergency guidance as a fallback — if Gradium TTS fails live, play the pre-recorded clip instead. |
| Gradium VAD cuts off mid-sentence | Low | Tune `delay_in_frames` upward (try 16 or 20 instead of 10) if speech is getting truncated early. Test with realistic journaling speech patterns, not just single words. |
| Twilio/SendGrid delivery delay during demo | Low | Pre-send a test brief during setup so the email is already in inbox. During live demo, the "arriving email" moment can be staged from a pre-sent draft. |
| Fall detection false positives | Medium | 3-second cancellation window. Tune thresholds by actually dropping the phone onto a surface during hour 8–10. |
| Backboard thread_id lost if SQLite corrupted | Low | Write thread_id to both SQLite and a local flat file as backup. |

---

## Integration Contract (Shared Interfaces)

Agreed by all members at Hour 0. These function signatures do not change.

```python
# Dev B exposes to Dev A:
def write_journal_entry(thread_id: str, text: str, timestamp: str) -> None:
    """Write a journal entry to the Backboard thread. Backboard auto-embeds it."""
    ...

async def stream_audio_journal(thread_id: str, audio_stream, on_partial=None) -> str:
    """
    Streams live PCM audio to Gradium STT WebSocket.
    Calls on_partial(text) with interim results for live on-screen captions.
    On VAD end-of-turn, writes completed transcript to Backboard thread.
    Returns the final transcript string.
    """
    ...

async def speak_emergency_guidance(text: str) -> None:
    """
    Streams text to Gradium TTS WebSocket, plays back expressive PCM audio.
    Called by Emergency Agent to speak first-aid instructions aloud.
    Voice ID read from env: GRADIUM_VOICE_ID.
    """
    ...

def write_profile(thread_id: str, profile_dict: dict) -> None:
    """Formats profile fields into a [PROFILE] message and writes to thread."""
    ...

def get_profile_summary(thread_id: str) -> str:
    """Queries Backboard for the latest [PROFILE UPDATE] finding. Returns string."""
    ...

def get_recent_journal_entries(thread_id: str, n: int = 5) -> list[str]:
    """Returns the N most recent [JOURNAL] messages from the thread for display."""
    ...

# Dev B exposes to Dev D:
def run_ems_summary_agent(thread_id: str, trigger_context: str) -> dict:
    """Queries Backboard for full patient history, returns structured brief dict."""
    # Returns: {"brief_text": str, "patient_name": str, "alert_level": str}
    ...

# Dev C exposes to Dev A + Dev D:
def trigger_emergency() -> None:
    """Called by button press OR fall detection. Wired to Emergency screen + comms."""
    ...

def get_current_location() -> tuple[float, float]:
    """Returns (latitude, longitude) from Android GPS."""
    ...

# Dev D exposes to Dev B + Dev A:
def send_pattern_alert(device_token: str, message: str) -> None:
    """Sends FCM push notification for a Journal Agent pattern alert."""
    ...

def send_ems_brief(brief: dict, location: tuple, contacts: list) -> None:
    """Sends formatted EMS brief via SendGrid email + Twilio SMS."""
    ...

def notify_emergency_contacts(contacts: list, patient_name: str,
                               location: tuple, timestamp: str) -> None:
    """Sends SMS to each emergency contact with location + Google Maps link."""
    ...
```

---

## Demo Script (3 minutes)

**Setup:** Phone on table, ESP32 button visible, fake Sarah Chen profile loaded with 2-week journal history already seeded into Backboard. Presenter narrates.

1. **(0:00–0:20)** Open app. Show profile screen. *"This is Sarah — 54, hypertension, diabetes, takes metformin. She's been journaling how she feels every day."* Scroll through journal feed showing 2 weeks of entries.

2. **(0:20–0:50)** Show a push notification landing: *"You've mentioned chest tightness 4 times this week — consider discussing with your doctor."* *"Our Journal Agent scans her Backboard memory every 6 hours. No human reviewed this. An AI did, overnight, by reading two weeks of her own words."*

3. **(0:50–1:30)** Press the hardware button. Emergency screen appears instantly. A calm, human-sounding voice plays through the speaker: *"Help is on the way. Sit down, stay calm. If you have chest pain, do not eat or drink anything."* *"That's not a robotic text-to-speech voice — that's Gradium, a real-time voice AI built by former DeepMind and Meta researchers. The physical button works even if Sarah can't look at her phone."*

4. **(1:30–2:10)** Show the email arriving: structured EMS brief with Sarah's medications, allergies, and the AI-written attending note: *"Patient has documented recurring chest tightness and shortness of breath post-exertion over 14 days. Possible cardiorespiratory concern — assess cardiac function on arrival."* *"Paramedics see this the moment they walk through the door. No family member needs to remember her medications under pressure."*

5. **(2:10–2:40)** *"This is powered by Backboard — the only AI memory platform leading both industry memory benchmarks. Our four agents share memory natively through Backboard. The Emergency Agent already knows what the Journal Agent found last week. That's not a prototype behaviour — that's production-grade AI memory."*

6. **(2:40–3:00)** *"We're targeting Sun Life's agentic health track and the Hardware Hack. This is a deployable tool — and this is just the beginning."*

---

*Last updated: GenAI Genesis 2026 hackathon prep · Backboard + Gradium Edition*