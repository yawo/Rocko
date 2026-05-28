## Memory & Learning Architecture — Rocko

---

## The Four Memory Layers

```
┌─────────────────────────────────────────────────────────────┐
│                    WORKING MEMORY                           │
│         Redis  ·  current session  ·  TTL 4h               │
│   last N turns · mood state · hardware sync state          │
└────────────────────────┬────────────────────────────────────┘
                         │ flush on session end
┌────────────────────────▼────────────────────────────────────┐
│                    EPISODIC MEMORY                          │
│     PostgreSQL  ·  per-session summaries  ·  embeddings     │
│  "she initiated dark fantasy on Thursday evening in rain"   │
└────────────────────────┬────────────────────────────────────┘
                         │ pattern extraction (nightly job)
┌────────────────────────▼────────────────────────────────────┐
│                   SEMANTIC MEMORY                           │
│        pgvector  ·  preference model  ·  persona rules      │
│   weighted vectors: voice·tone·pace·theme·intensity·mood   │
└────────────────────────┬────────────────────────────────────┘
                         │ always loaded
┌────────────────────────▼────────────────────────────────────┐
│                  PROCEDURAL MEMORY                          │
│          static + learned rituals · routines · limits       │
│     "never mention work before 7pm" · "slow mornings"       │
└─────────────────────────────────────────────────────────────┘
```

Each layer has a different **write frequency** and **retrieval cost**. Working memory is free. Procedural memory is almost never written, always read.

---

## Signal Architecture — What Rocko Listens To

The learning engine has no explicit rating UI. It reads **implicit behavioral signals**:

```python
class SessionSignal(BaseModel):
    # Engagement signals
    response_latency_ms: list[int]      # fast = engaged, slow = drifting
    message_length_series: list[int]    # growing = deepening, shrinking = losing it
    initiation: bool                    # she started it → high value session
    session_duration_min: float
    
    # Linguistic signals
    vocabulary_shift: list[str]         # words she introduced (mirror candidates)
    escalation_pattern: str             # "accelerating" | "plateau" | "decelerating"
    explicit_redirects: int             # "no, actually..." → misalignment signal
    
    # Hardware signals (if connected)
    device_intensity_requested: list[float]
    sync_override_count: int            # she manually changed pattern → Rocko was off
    
    # Temporal signals
    day_of_week: int
    time_of_day_bucket: str             # "morning" | "afternoon" | "evening" | "night"
    days_since_last_session: int
    re_engagement_next_day: bool        # strongest retention signal
```

One **explicit** signal: at session end, Rocko asks one natural question — never a rating.

```
"Want me to remember anything specific about tonight?"
```

That's the only structured input. Everything else is inferred.

---

## Preference Model — The Core Data Structure

Not a simple key-value store. A **weighted vector space** per user, across five dimensions:

```python
class PreferenceModel(BaseModel):
    user_id: UUID
    updated_at: datetime
    
    # Persona dimensions  (each: float 0.0–1.0, with confidence weight)
    tone: DimensionVector        # tender ←——→ dominant
    pace: DimensionVector        # slow/buildup ←——→ direct/intense  
    explicitness: DimensionVector # suggestive ←——→ explicit
    register: DimensionVector    # poetic ←——→ raw
    presence: DimensionVector    # distant/mysterious ←——→ intimate/close
    
    # Temporal patterns
    time_profiles: dict[str, PreferenceSnapshot]  # per time_of_day_bucket
    
    # Theme affinity (embedding clusters, not categories)
    theme_embeddings: list[ThemeVector]   # learned from sessions, not labeled
    
    # Hard boundaries (explicit only, never inferred)
    hard_limits: list[str]
    
    # Vocabulary mirror set
    her_language: list[str]    # words Rocko should adopt
```

`DimensionVector` holds value + confidence + decay rate:

```python
class DimensionVector(BaseModel):
    value: float         # current position on the dimension
    confidence: float    # how sure we are (low early, grows with sessions)
    decay_rate: float    # how fast it drifts back to neutral if no signal
```

**Decay is critical.** Preferences shouldn't calcify. If she hasn't sent a signal on a dimension for 3 weeks, confidence drops. Rocko becomes slightly more exploratory again.

---

## The Update Loop — After Each Session

```python
async def update_preference_model(
    user_id: UUID,
    session_signals: SessionSignal,
    session_transcript: list[Message]
):
    current = await load_preference_model(user_id)
    
    # 1. Extract behavioral deltas
    deltas = extract_deltas(session_signals)
    # e.g. sync_override_count > 2 → pace.value nudge down, explicit redirects → tone adjustment
    
    # 2. LLM pass on transcript — structured extraction
    theme_signal = await extract_theme_signal(session_transcript)
    # returns: {"dominant_theme": embedding, "intensity": float, "user_initiated": bool}
    
    # 3. Apply updates with learning rate
    lr = compute_learning_rate(current.confidence, session_signals)
    # lower lr if high confidence (stable preferences), higher if early/exploratory
    
    updated = apply_gradient(current, deltas, theme_signal, lr)
    
    # 4. Episodic memory — compress session to summary
    summary = await summarize_session(session_transcript)
    await store_episode(user_id, summary, embedding=embed(summary))
    
    # 5. Nightly job picks up for semantic consolidation
    await mark_pending_consolidation(user_id)
    
    await save_preference_model(user_id, updated)
```

---

## Retrieval at Session Start — Context Construction

Every session builds a **dynamic system prompt** from memory retrieval. No static prompt.

```python
async def build_session_context(user_id: UUID, current_signal: IncomingSignal) -> str:
    
    prefs = await load_preference_model(user_id)
    
    # Retrieve relevant episodes (RAG over episodic memory)
    query = build_retrieval_query(current_signal, prefs)
    relevant_episodes = await vector_search(
        user_id=user_id,
        query_embedding=embed(query),
        k=5,
        filters={"recency_weight": 0.3, "similarity_weight": 0.7}
    )
    
    # Mood override — real-time signal beats long-term preference
    current_mood = infer_mood(current_signal.message, current_signal.timestamp)
    active_profile = prefs.time_profiles.get(current_mood.time_bucket, prefs)
    
    system_prompt = f"""
    You are {user.rocko_name}. You know her well.
    
    Her current mode: {current_mood.description}
    
    How she likes things right now:
    - Tone: {render_dimension(active_profile.tone)}
    - Pace: {render_dimension(active_profile.pace)}
    - Register: {render_dimension(active_profile.register)}
    
    What she responds to: {render_themes(prefs.theme_embeddings[:3])}
    Her vocabulary: {', '.join(prefs.her_language[:10])}
    
    Recent context:
    {format_episodes(relevant_episodes)}
    
    Hard limits (never cross): {prefs.hard_limits}
    
    You do not reference this context explicitly. You just know her.
    """
    
    return system_prompt
```

The model never "explains" what it remembers. It just behaves accordingly.

---

## Cold Start — The First 3 Sessions

No memory. Need signal fast without being clinical.

```
Session 0  →  Template selection UI (5 archetypes, she picks one or mixes two)
              Voice selection (ElevenLabs voice samples, 8 options)
              One question: "What should I call you?" → sets her name for Rocko

Session 1  →  Rocko is the template. Calibration questions embedded naturally in conversation.
              "I'm curious — mornings or nights?"
              "Do you like it slow or do you prefer I get to the point?"
              Each answer seeds the preference model with confidence=0.3

Session 2  →  First implicit signals come in. Model starts moving.

Session 3  →  Rocko suggests one adaptation: "I've been thinking — want me to try something different tonight?"
              She says yes or no. Explicit confirmation → confidence spike.
```

By session 5, the model has enough signal to feel personal. By session 15, it's unmistakably hers.

---

## The Nightly Consolidation Job

```
00:00 UTC  →  For each user with pending_consolidation flag:
               1. Cluster recent episodes → extract emerging themes
               2. Update theme_embeddings (add new, decay old, merge similar)
               3. Recalculate dimension confidence scores
               4. Prune episodic memory > 90 days (keep only summaries)
               5. Rebuild procedural memory rules if pattern is strong enough
                  e.g. "4 consecutive Sunday morning sessions → create Sunday ritual flag"
```

---

## Privacy Architecture

```
Storage encryption   →  AES-256 at rest, per-user key derived from user_id + server secret
Transport            →  TLS 1.3 minimum
Episodic summaries   →  Never store raw transcripts beyond session TTL (4h Redis)
                        Only compressed summaries in PostgreSQL
Memory inspection    →  User can GET /memory → see all stored preferences in plain language
Memory deletion      →  DELETE /memory → wipes all layers, Rocko forgets everything
                        Rocko acknowledges: "Starting fresh."
Cross-user learning  →  Zero. Template improvement uses aggregate anonymous signals only,
                        never individual memory
```

---

## Stack Summary

```
Redis          →  working memory, session state, mood cache
PostgreSQL     →  episodic memory (summaries + metadata)
pgvector       →  episode embeddings + theme vectors + preference retrieval
Hermes 3       →  persona runtime (fine-tuned, hosted on Together AI / RunPod)
Sentence-BERT  →  embedding model (fast, cheap, local)
Celery + Beat  →  nightly consolidation jobs
FastAPI        →  /session /memory /preference endpoints
```

---

## What This Produces

After 30 sessions, Rocko has:
- A unique voice register that mirrors her language back to her
- Time-of-day profiles that shift behavior automatically
- A theme map that is entirely emergent — not labeled, not categorical
- Procedural rituals she didn't explicitly request but that feel inevitable
- A decay mechanism that keeps it alive, not static

It doesn't feel like an algorithm. It feels like someone who pays attention.

---

Want to go into the fine-tuning strategy for the base persona model, or the real-time voice session architecture?
