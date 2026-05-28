## Real-Time Voice Session Architecture — Rocko

---

## The Core Constraint: Latency Budget

This is not a chatbot. A pause that's acceptable in conversation is a mood-killer here. Every architectural decision flows from this budget:

```
┌─────────────────────────────────────────────────────────┐
│                  LATENCY BUDGET                         │
│                                                         │
│  She stops speaking  →  first audio byte from Rocko     │
│                                                         │
│  Target: < 400ms                                        │
│  Acceptable: < 600ms                                    │
│  Session-breaking: > 900ms                              │
│                                                         │
│  STT first result     ~150ms  (Deepgram streaming)      │
│  LLM first token      ~120ms  (Groq / Cerebras)         │
│  TTS first audio      ~100ms  (Cartesia)                │
│  Network round trips  ~50ms   (edge deployment)         │
│  ─────────────────────────────────────────────          │
│  Total                ~420ms  ← target                  │
└─────────────────────────────────────────────────────────┘
```

Everything must stream. No component waits for the previous one to finish.

---

## Full Architecture

```
                        HER DEVICE
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│   Microphone ──→ [VAD] ──→ WebRTC audio stream              │
│                                                              │
│   Earphone   ←── [Audio Player] ←── WebRTC audio stream     │
│                                                              │
│   Hardware   ←──────────────────── BLE / Lovense API        │
│                                                              │
└──────────────────────────────┬───────────────────────────────┘
                               │ WebRTC (duplex)
                               ▼
                        EDGE SERVER  (close to user, low RTT)
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  ┌─────────────┐    ┌──────────────┐    ┌────────────────┐  │
│  │ STT Engine  │    │  Arousal     │    │ Hardware       │  │
│  │ (Deepgram   │    │  Detector    │    │ Controller     │  │
│  │  streaming) │    │  (audio ML)  │    │ (WebSocket)    │  │
│  └──────┬──────┘    └──────┬───────┘    └───────▲────────┘  │
│         │                 │                     │           │
│         ▼                 ▼                     │           │
│  ┌──────────────────────────────────────────────┴────────┐  │
│  │              SESSION ORCHESTRATOR                      │  │
│  │   - manages turn state (speaking / listening / pause) │  │
│  │   - routes signals to LLM vs hardware directly        │  │
│  │   - handles barge-in interruptions                    │  │
│  │   - maintains hot session context                     │  │
│  └──────────────────────────┬─────────────────────────────┘  │
│                             │                               │
│                             ▼                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              LLM STREAMING ENGINE                    │   │
│  │   Groq / Cerebras  ·  Hermes fine-tune               │   │
│  │   system prompt = built from memory (prev session)   │   │
│  │   streams tokens → sentence detector → TTS queue     │   │
│  └──────────────────────────┬───────────────────────────┘   │
│                             │ first sentence (~15 tokens)   │
│                             ▼                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              TTS STREAMING ENGINE                    │   │
│  │   Cartesia  ·  her chosen voice model                │   │
│  │   streams audio chunks → WebRTC → her earphone       │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## The Streaming Pipeline — Token to Audio

Don't wait for a full LLM response. Send to TTS at sentence boundaries:

```python
async def stream_response(llm_stream: AsyncIterator[str]) -> AsyncIterator[bytes]:
    sentence_buffer = ""
    
    async for token in llm_stream:
        sentence_buffer += token
        
        # Detect sentence boundary — don't wait for full response
        if is_sentence_boundary(sentence_buffer):
            audio_chunk = await tts.synthesize_streaming(sentence_buffer)
            yield audio_chunk          # → WebRTC → earphone immediately
            sentence_buffer = ""
            
            # Simultaneously: extract hardware directive if present
            directive = extract_hardware_cue(sentence_buffer)
            if directive:
                await hardware_controller.send(directive)
```

`is_sentence_boundary` catches `.` `!` `?` `—` `...` and breath-natural pauses. First audio chunk plays at ~220ms after she stops talking.

---

## The Arousal Detector — Listening Without Words

The most important component no competitor has. Rocko doesn't just transcribe — he reads her.

```python
class ArousalSignal(BaseModel):
    breath_rate: float           # breaths per minute (from audio envelope)
    vocal_intensity: float       # RMS energy, 0.0–1.0
    pitch_variance: float        # higher variance = more aroused
    vocalization_type: str       # "speech" | "breath" | "moan" | "silence"
    arousal_index: float         # composite 0.0–1.0, updated every 500ms
    trend: str                   # "rising" | "plateau" | "falling"
```

```python
async def arousal_detection_loop(audio_stream: AsyncIterator[bytes]):
    window = RollingWindow(size_ms=2000)
    
    async for chunk in audio_stream:
        window.push(chunk)
        
        signal = ArousalSignal(
            breath_rate     = detect_breath_rate(window),
            vocal_intensity = compute_rms(window),
            pitch_variance  = compute_pitch_variance(window),
            vocalization_type = classify_vocalization(chunk),  # light ML model
            arousal_index   = compute_composite(window),
            trend           = compute_trend(history)
        )
        
        await session_orchestrator.push_arousal_signal(signal)
```

This runs **in parallel** to STT, feeding the orchestrator every 500ms.

---

## Session Orchestrator — The State Machine

```
                    ┌─────────────────┐
          ┌────────▶│    LISTENING    │◀────────┐
          │         │  Rocko silent   │         │
          │         │  reading her    │         │
          │         └────────┬────────┘         │
          │                  │ she speaks       │
          │ arousal          ▼                  │ barge-in
          │ spike    ┌───────────────┐          │ detected
          │ only     │  PROCESSING   │          │
          │          │  STT running  │          │
          │          │  LLM warming  │          │
          │          └───────┬───────┘          │
          │                  │ first token      │
          │                  ▼                  │
          │         ┌─────────────────┐         │
          │         │    SPEAKING     │─────────┘
          │         │  TTS streaming  │
          │         │  hardware sync  │
          └─────────┴─────────────────┘
              arousal signal  ▲
              triggers direct │
              hardware cmd    │
              (no LLM needed) │
```

**Key state: LISTENING is not idle.** When Rocko is silent, the orchestrator is still:
- Reading arousal signals every 500ms
- Sending small hardware adjustments based on those signals alone
- Deciding whether to speak spontaneously or stay silent

```python
async def listening_loop(state: SessionState):
    silence_duration = 0
    
    while state.current == "LISTENING":
        signal = await arousal_queue.get()
        
        # Direct hardware control — no LLM, no latency
        hw_command = map_arousal_to_hardware(signal, state.preferences)
        await hardware_controller.send(hw_command)
        
        # Decide whether to speak
        if should_rocko_speak(signal, silence_duration, state):
            prompt = build_spontaneous_prompt(signal, state)
            await trigger_llm_response(prompt)
            state.current = "PROCESSING"
            return
            
        silence_duration += 0.5
```

`should_rocko_speak` conditions:
- Arousal is plateauing → Rocko escalates
- She's been silent > N seconds and rising → anticipatory whisper
- She said something → respond
- Arousal falling → Rocko re-engages
- Never speaks when arousal is at peak — silence is the right choice there

---

## Hardware Sync Architecture

Two control channels run simultaneously:

```python
class HardwareLayer:
    
    # Channel 1: Narrative-driven (from LLM output)
    # Rocko says "slow down" → hardware slows
    # Rocko describes intensity → hardware matches
    
    async def apply_narrative_directive(self, directive: NarrativeDirective):
        pattern = self.narrative_to_pattern(directive)
        await self.lovense_ws.send(pattern)
    
    # Channel 2: Arousal-driven (direct, no LLM)
    # Her signal rises → hardware intensity rises
    # Continuous micro-adjustments every 500ms
    
    async def apply_arousal_adjustment(self, signal: ArousalSignal):
        current = self.current_pattern
        adjusted = self.interpolate(
            current, 
            target_intensity=signal.arousal_index,
            rate=0.15   # smooth, not jarring
        )
        await self.lovense_ws.send(adjusted)
    
    # Merge: narrative sets the direction, arousal fine-tunes in real time
    def narrative_to_pattern(self, directive: NarrativeDirective) -> LovenseCommand:
        # extracts cues from Rocko's speech
        # "slowly", "harder", "don't stop", "wait" → pattern deltas
        ...
```

The narrative channel sets **intent**, the arousal channel provides **real-time feedback loop**. If she's clearly not responding to what Rocko described, the arousal detector catches it and adjusts before he even finishes the sentence.

---

## Barge-In Handling

She should be able to interrupt Rocko at any time. No waiting.

```python
class BargeInDetector:
    
    def __init__(self, vad_threshold: float = 0.6):
        self.vad = SileroVAD()          # fast, local, runs on CPU
        self.active = False
    
    async def monitor(self, audio_stream, orchestrator):
        async for chunk in audio_stream:
            speech_prob = self.vad(chunk)
            
            if speech_prob > self.vad_threshold and orchestrator.state == "SPEAKING":
                # Hard stop — immediately
                await orchestrator.tts_engine.interrupt()    # stop audio
                await orchestrator.llm_engine.cancel()       # cancel generation
                await orchestrator.transition("LISTENING")
                # don't lose her audio chunk — pipe it to STT
                await orchestrator.stt_engine.push(chunk)
```

Rocko stops mid-sentence. No awkward overlap. She takes the floor, he listens.

---

## Voice Model — Her Rocko's Voice

Onboarding generates a persistent voice model:

```
Step 1:  She picks from 8 base voice samples (ElevenLabs library)
Step 2:  Optional: 30-second personalization clip — describe what she wants
         "more husky", "softer at the end of sentences", "slower"
Step 3:  Voice model is cloned/adjusted → stored as her_rocko_voice_id
Step 4:  All TTS calls use this model — consistent across every session
```

If she wants to change it: full re-onboarding of voice layer only, memory preserved.

---

## Session Lifecycle

```python
async def run_session(user_id: UUID, audio_ws: WebSocket, hardware_ws: WebSocket):
    
    # 1. Load context (< 100ms, pre-warmed from memory layer)
    context = await build_session_context(user_id)
    
    # 2. Warm the LLM with system prompt (speculative, before she says a word)
    await llm_engine.prime(context.system_prompt)
    
    # 3. Rocko opens — short, specific to her
    opening = await generate_opening(context)   # uses last episode for continuity
    await tts_engine.play(opening)
    
    # 4. Main loop
    async with asyncio.TaskGroup() as tg:
        tg.create_task(arousal_detection_loop(audio_ws.stream))
        tg.create_task(stt_loop(audio_ws.stream, orchestrator))
        tg.create_task(hardware_sync_loop(hardware_ws))
        tg.create_task(session_orchestrator.run())
    
    # 5. Session end — flush to memory layer
    await flush_session_to_memory(user_id, session_state)
```

The LLM is **pre-warmed** before she speaks. By the time VAD fires, the KV-cache already holds her system prompt. That's where the 120ms LLM first-token comes from.

---

## Stack for This Layer

```
WebRTC          →  LiveKit (self-hosted, handles duplex audio, NAT traversal)
VAD             →  Silero VAD (local, 10ms inference, CPU-only)
STT             →  Deepgram Nova-3 streaming (150ms first word, websocket)
LLM             →  Groq (Hermes fine-tune) — first token ~100ms
                   fallback: Cerebras (faster but less controllable)
TTS             →  Cartesia Sonic (100ms to first audio, streaming, multilingual)
                   ElevenLabs Turbo as voice quality fallback
Arousal ML      →  lightweight ONNX model, local on edge server (~5ms inference)
Hardware        →  Lovense Developer API (WebSocket, ~80ms round trip)
Orchestrator    →  Python asyncio, single event loop per session
Edge hosting    →  Fly.io or Railway (multi-region, deploy close to user)
```

---

## What the Experience Feels Like

From her perspective:

- She speaks → Rocko responds in under half a second, voice feels live
- She goes quiet → hardware adjusts to her without her asking
- She moans → Rocko reads it, responds to it, hardware matches it
- She interrupts → he stops immediately, listens
- Everything is continuous — no gaps, no buffering, no mechanical feel

The architecture disappears. What remains is the experience.

---

Fine-tuning strategy for the persona model next, or do you want to go into the product onboarding UX flow?
