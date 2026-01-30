# 05 — MVP Guide & Governance (Phase 1)

This document defines **how Phase 1 (MVP) must be implemented and governed**.

It exists to ensure:
- safety is not diluted
- scope does not creep
- panic and camouflage remain intact
- MVP remains boring, predictable, and controlled

If implementation conflicts with this document, implementation must change.

---

## 1. MVP Definition (Authoritative)

The MVP consists of **only four systems**:

1. Public Story UI
2. Secure Text Chat (Hidden)
3. Panic System
4. Lifecycle Safety

No other functionality is permitted.

---

## 2. Core Governance Principles

### 2.1 Safety Over Features

- Any feature that weakens panic behavior is rejected
- Any feature that exposes communication UI is rejected
- Any feature that increases persistence is rejected

If unsure:
> remove the feature

---

### 2.2 Boring Is a Requirement

The MVP must:
- feel slow
- feel calm
- feel ordinary
- feel unremarkable

“Cool” UI, animations, and shortcuts are anti-goals.

---

### 2.3 One Responsibility Per Layer

- UI renders only
- Controllers coordinate only
- Domain enforces rules only
- Data stores only encrypted blobs

Mixing responsibilities is forbidden.

---

## 3. Detailed MVP Implementation Guide

---

## 3.1 Public UI (Story App Surface)

### Purpose
This is the **only visible surface** of the MVP.

### Must Implement
- Story list screen
- Story reader screen
- Lavender-based theme
- Offline story loading (local JSON)

### Must Never Implement
- Settings screens
- Menus hinting at hidden features
- Icons, labels, or gestures suggesting communication

### UI Governance Rules
- No buttons without obvious story purpose
- No empty states that invite exploration
- No debug text
- No developer language

If someone browses for 10 minutes:
> they must believe this is just a reading app

---

## 3.2 Secure Chat (Text Only)

### Purpose
Enable **private text communication** without surfacing it publicly.

### Scope (Strict)
- One-to-one only
- Plain text only
- Ephemeral by default

### Must Implement
- End-to-end encryption before send
- In-memory plaintext only
- Explicit user intent to view
- Full teardown on exit

### Must Never Implement
- Media attachments
- Emojis / stickers
- Typing indicators
- Read receipts
- Message counters
- History lists

### Chat Governance Rules
- Chat UI must not be reachable via navigation
- Chat state must never persist implicitly
- No optimistic UI that assumes delivery
- Failure must be silent and safe

Chat is a **capability**, not a surface.

---

## 3.3 Panic System (Critical Path)

### Purpose
Guarantee instant reversion to safety.

### Must Implement
- Global trigger (gesture-based)
- Sub-second execution
- Navigation stack reset
- In-memory data wipe
- Random story redirect

### Must Never Implement
- Animations
- Confirmations
- Toasts
- Alerts
- Logs
- Analytics hooks

### Panic Governance Rules
- Panic overrides all other actions
- Panic must work from any screen
- Panic failure is a blocker bug
- Panic logic must be isolated and testable

Panic is **not optional**.

---

## 3.4 Lifecycle Safety

### Purpose
Protect against OS-driven exposure.

### Must Implement
- Background detection
- Screen lock detection
- App switch handling
- Safe resume behavior

### Must Never Implement
- State restoration of private screens
- Auto-resume of secure contexts
- Cached decrypted data

### Lifecycle Governance Rules
- Lifecycle change == panic-lite
- Resume always lands on story UI
- No memory reuse across lifecycle boundaries

---

## 4. Phase 1 Explicit Non-Goals (Enforced)

The following are **forbidden in Phase 1**, even partially:

- voice messages
- audio calls
- video calls
- photo sharing
- video sharing
- media previews
- media storage
- vaults
- retention toggles

Adding scaffolding for these is also forbidden.

Future phases exist to handle them safely.

---

## 5. Change Control (Very Important)

### 5.1 Allowed Changes
- UI polish within story screens
- Bug fixes
- Panic hardening
- Lifecycle reliability improvements

### 5.2 Forbidden Changes
- “Just a small media addition”
- “Temporary debug UI”
- “We’ll remove it later”
- Feature flags for hidden features

If it’s not in Phase 1 scope:
> it does not get coded

---

## 6. Testing & Verification (MVP Level)

Minimum required tests:
- panic always clears state
- lifecycle always resets to story
- chat never renders without intent
- no plaintext persistence

Manual testing is acceptable, but discipline is required.

---

## 7. MVP Exit Criteria

Phase 1 is considered complete only if:

- App can be handed to someone else safely
- Panic works 100% of the time
- No hidden UI is discoverable
- No sensitive state survives backgrounding
- The app feels boring and predictable

If any condition fails:
> Phase 1 is not done

---

## 8. Summary

Phase 1 is successful when:

- the app is safe before it is useful
- features are fewer than planned
- nothing feels clever
- nothing leaks accidentally

The MVP exists to prove **control**, not capability.

---

_End of MVP governance document._
