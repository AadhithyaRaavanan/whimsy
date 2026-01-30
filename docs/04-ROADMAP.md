# 04 — Roadmap & Phased Delivery

This document defines the **phased implementation plan** for Whimsy.

The goal is to:
- ship a safe, usable MVP
- avoid feature overload
- reduce risk
- layer complexity gradually

Each phase has a **clear target** and **explicit non-goals**.

---

## Phase 0 — Foundations (Internal)

> Status: Required before any feature work

### Goals
- Stable Flutter setup
- Clean repository structure
- Architecture, Security, Camouflage docs finalized
- Android & iOS build pipelines working

### Deliverables
- application/ builds successfully
- emulator + simulator verified
- docs locked and versioned

### Non-Goals
- No UI polish
- No communication features

---

## Phase 1 — MVP (Primary Target)

> **This is the MVP that must be safe and boring.**

### Core Philosophy
If Phase 1 leaks or panics incorrectly, **everything else is irrelevant**.

---

### 1.1 Public UI (Story App Surface)

**Included**
- Story list UI
- Story reader UI
- Lavender theme
- Offline local stories
- Smooth navigation between stories

**Rules**
- No visible communication UI
- No suspicious language
- Looks like a normal reading app

---

### 1.2 Secure Chat (Text Only)

**Included**
- One-to-one secure text communication
- End-to-end encrypted messages
- No message previews
- No history assumption
- Messages exist only in secure context

**Rules**
- No media
- No voice
- No calls
- No persistence by default
- No notifications revealing content

---

### 1.3 Panic System (Critical)

**Included**
- Global panic trigger (gesture-based)
- Sub-second execution
- Clears navigation stack
- Wipes in-memory state
- Redirects to random story

**Rules**
- No animation
- No confirmation
- No logs
- Always wins over any other action

---

### 1.4 Lifecycle Safety

**Included**
- Auto-reset on background
- Auto-reset on screen lock
- Safe resume to story UI
- No restoration of private screens

---

### Phase 1 Non-Goals (Explicitly Excluded)

❌ Voice messages  
❌ Audio calls  
❌ Video calls  
❌ Photo sharing  
❌ Video sharing  
❌ Media vault  
❌ Retention settings  

These are **intentionally deferred**.

---

## Phase 2 — Private Media (Controlled Expansion)

> Adds media, but still **no real-time calls**.

---

### 2.1 Voice Messages

**Included**
- Push-to-record voice notes
- Encrypted before send
- Playback only via earphones / Bluetooth
- No speaker playback by default
- No auto-play

**Rules**
- Ephemeral by default
- Optional Mobile Vault retention
- Panic stops playback instantly

---

### 2.2 Photo Sharing

**Included**
- Camera or gallery selection
- Metadata stripping
- Encrypted transmission
- In-memory viewing only

**Rules**
- No gallery exposure
- No thumbnails outside app
- Optional vault storage

---

### Phase 2 Non-Goals

❌ Audio calls  
❌ Video calls  
❌ Streaming media  
❌ Background uploads  

---

## Phase 3 — Calls (High Risk, Last)

> Real-time communication is the **highest-risk surface**.

---

### 3.1 Audio Calls

**Included**
- Peer-to-peer audio calls
- Explicit user intent required
- Auto-terminate on lifecycle change

**Rules**
- No background calls
- No call history
- No speaker by default
- Panic instantly terminates call

---

### 3.2 Video Calls

**Included**
- Optional video upgrade from audio
- No snapshots
- No thumbnails
- No recording

**Rules**
- Camera access only during call
- Immediate teardown on interruption

---

### Phase 3 Non-Goals

❌ Call recording  
❌ Call logs  
❌ Background audio  
❌ Picture-in-picture  

---

## Phase 4 — Mobile Vault (Optional, Advanced)

> Retention is **never default**.

---

### 4.1 Mobile Vault

**Included**
- Encrypted, app-bound storage
- Send / Receive separation
- Cryptographic deletion
- Vault disable = total data loss

**Rules**
- No OS access
- No file export
- No backups
- No recovery

---

## Phase Discipline Rules

- One phase at a time
- No feature leakage across phases
- No “just a small addition”
- If a feature breaks camouflage → reject
- If a feature weakens panic → reject

---

## Summary

- Phase 1 = **safe MVP**
- Phase 2 = **media, still controlled**
- Phase 3 = **calls, highest risk**
- Phase 4 = **optional retention**

Whimsy is designed to:
> grow **carefully**, or not at all.

---

_End of roadmap document._
