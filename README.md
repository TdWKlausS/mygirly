# MyGirly — Smart Anime-Style Voice Assistant (Phone)

This repo contains a lightweight product/tech spec and starter prompt for an **anime-inspired, friendly AI voice assistant** that works like a “Jarvis” companion on a phone.

It focuses on:
- **Multilingual voice + text** interaction
- **Cute but realistic voice** output
- **Hands-free workflows** (timers, reminders, quick actions)
- **Privacy-first** setup patterns for mobile

> Note: This is a *starter blueprint*. You can adapt it to Android, iOS, or cross‑platform stacks.

## What’s inside
- `docs/assistant-spec.md` — Product + technical requirements, architecture, and feature scope.
- `prompts/system_prompt.txt` — A system prompt tailored for the assistant persona.
- `config/assistant_profile.json` — A structured profile used by the app to enforce style and behavior.

## Quick start (how to use these docs)
1. Read the spec in `docs/assistant-spec.md`.
2. Customize the persona in `config/assistant_profile.json`.
3. Use the prompt in `prompts/system_prompt.txt` as your base system prompt in your app.

## Suggested implementation stacks
- **Android**: Kotlin + Jetpack + on-device ASR (or cloud), TTS engine, and a lightweight LLM API.
- **iOS**: Swift + AVFoundation + Speech framework + LLM API.
- **Cross-platform**: Flutter + platform TTS/ASR plugins + LLM API.

## Safety and consent
Make sure your app clearly discloses:
- Microphone usage
- Language data handling
- Third-party model usage

