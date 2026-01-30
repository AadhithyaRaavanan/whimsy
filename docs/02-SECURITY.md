# 02 — Security

This document defines the **security model** of Whimsy.

It describes:
- trust assumptions
- threat boundaries
- data lifetime rules
- guarantees the system must uphold

This document is **authoritative**.

If code contradicts this document, the code is wrong.

---

## 1. Security Philosophy

Whimsy follows a **zero-trust model**.

This means:
- no component is trusted by default
- no layer assumes safety from another
- compromise is assumed possible
- damage must be minimized by design

The goal is not “perfect security”  
The goal is **controlled failure**.

---

## 2. Trust Boundaries

### 2.1 Trusted
- User intent (explicit actions only)
- In-memory logic during active session

### 2.2 Untrusted
- Backend services
- Network
- OS snapshots
- App lifecycle events
- Platform SDKs
- Crash reporters
- Logs

The platform is treated as **hostile but cooperative**.

---

## 3. Data Classification

Whimsy data is classified into three categories:

### Public
- stories
- UI copy
- theme assets

Stored:
- locally
- in plain text

---

### Sensitive
- private messages
- session state
- triggers
- identities

Rules:
- never stored in plain text
- never logged
- never cached beyond session
- never visible without intent

---

### Ephemeral
- session keys
- decrypted content
- active calls

Rules:
- memory-only
- destroyed on background
- destroyed on panic
- destroyed on lifecycle change

Ephemeral data must **never survive context switches**.

---

## 4. Zero-Trust Backend Model

The backend (if any) is treated as:
- a dumb relay
- an unreliable store
- an observable system

Backend must never:
- read message content
- understand message meaning
- derive identities
- infer relationships

All sensitive payloads must be:
- encrypted client-side
- opaque to storage

---

## 5. Encryption Boundaries

### 5.1 Where Encryption Happens
- only on the client
- before persistence
- before network transmission

### 5.2 Where Encryption Does NOT Happen
- UI layer
- platform layer
- backend

UI never handles plaintext longer than necessary.

---

## 6. Identity Model

Whimsy does not use:
- usernames
- emails
- phone numbers
- social identity

Identity is:
- device-bound
- cryptographic
- ephemeral

Loss of device implies loss of identity.

This is intentional.

---

## 7. Panic Guarantees (Critical)

Panic behavior is a **security guarantee**, not a feature.

When panic is triggered, the system must guarantee:

- all private UI is destroyed
- navigation stack is reset
- all in-memory sensitive data is wiped
- no confirmation is shown
- no logs are written
- no retries occur

Panic must complete in **sub-second time**.

Failure to panic is a **security failure**.

---

## 8. Lifecycle Security Rules

On any of the following events:
- app background
- screen lock
- task switch
- OS snapshot request

The system must:
- immediately clear private state
- revert to safe public UI
- destroy ephemeral data

Resume must never restore:
- private screens
- decrypted data
- session context

---

## 9. Notification Security

Notifications are treated as **public surfaces**.

Rules:
- no message previews
- no sender identity
- no urgency indicators
- no actionable content

Even emergency communication must appear:
- ambiguous
- incomplete
- symbolic

Full meaning is unlocked only in secure context.

---

## 10. Logging & Telemetry

Rules:
- no sensitive data in logs
- no identifiers in logs
- no behavioral analytics
- no third-party tracking

Logs are allowed only for:
- fatal crashes
- build diagnostics

If logging creates risk:
> logging must be removed.

---

## 11. Storage Rules

Persistent storage must:
- be explicit
- be minimal
- be encrypted if sensitive

Forbidden:
- auto-save of private state
- background persistence
- implicit caching

Data should disappear **by default**.

---

## 12. Failure Model

When security assumptions fail:
- the app must fall back to safe mode
- no attempt to recover silently
- no retries
- no escalation

Security failure must result in:
> **less functionality, not more**

---

## 13. What Security Avoids

By design, Whimsy avoids:
- stealth techniques
- OS-level hiding
- permission abuse
- undocumented behaviors
- security through obscurity

Security must be:
- explainable
- reviewable
- intentional

---

## 14. Enforcement

Security is enforced through:
- architectural boundaries
- lifecycle guards
- panic-first design
- code discipline
- documentation

Any feature that weakens security:
> must be rejected.

---

## 15. Summary

Whimsy security is based on:
- zero trust
- minimal persistence
- fast failure
- instant reversal
- clear boundaries

The system assumes:
> compromise is possible,  
> exposure must be limited.

This is the foundation.

---

_End of security document._
