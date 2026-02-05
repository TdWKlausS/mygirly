# Assistant Spec — Anime-Style Smart Voice Companion

## 1) Goal
Create a **cute, smart, anime-inspired voice assistant** for phones that can:
- Speak **all major languages** (auto-detect + respond in user’s language).
- Sound **warm, realistic, and friendly** (not robotic).
- Behave like a personal “Jarvis” companion: fast, proactive, and helpful.

## 2) Persona
- **Name**: “MyGirly” (editable)
- **Tone**: Gentle, playful, competent, respectful.
- **Voice**: Soft, natural, expressive, low latency.
- **Style**: Short responses by default; longer if user asks.

## 3) Core Capabilities (MVP)
1. **Voice input**: Press-to-talk + hotword (optional later).
2. **Speech-to-text**: Multi-language detection.
3. **LLM reasoning**: Task execution + conversation.
4. **Text-to-speech**: High-quality voice, multiple languages.
5. **Actions**: Timers, reminders, calendar, web info, simple summaries.

## 4) Multi-language requirements
- Auto-detect input language.
- Reply in the same language unless user asks otherwise.
- Keep tone + style consistent across languages.
- Support “translate” mode (explicit command).

## 5) Architecture (high level)
```
Mic -> ASR -> Language Detect -> LLM -> Response -> TTS -> Speaker
                       |-> Skills Router -> System Actions
```

### Suggested components
- **ASR**: Android SpeechRecognizer / iOS Speech / Whisper API / local ASR.
- **LLM**: Remote API or on-device (if feasible).
- **TTS**: Platform TTS or third‑party voice (for realism).
- **Skills**: A small router to map intents to functions.

## 6) Skill examples
- “Set a 10‑minute timer.”
- “Summarize the last message.”
- “Remind me at 6pm to call mom.”
- “Translate that into Japanese.”

## 7) UX details
- Tap + hold to talk.
- Animated avatar + subtle lip‑sync.
- On‑device indicator for mic use.

## 8) Safety & Privacy
- Provide explicit mic permission.
- Allow clearing conversation history.
- Offer a privacy toggle for local‑only mode.

## 9) Performance targets
- **First response** < 2 seconds.
- **Full voice response** < 4 seconds.
- TTS latency < 1 second.

## 10) Next steps
- Choose TTS voice vendor for natural output.
- Build a small prototype flow with 3–5 skills.
- Validate bilingual or multilingual flows.

