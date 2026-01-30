# 01 — Camouflage

This document defines the **camouflage strategy** for Whimsy.

Camouflage in Whimsy is **behavioral and semantic**, not deceptive at the system level.

The goal is simple:

> **If someone casually observes the app,  
it must look like a normal story-reading application.**

---

## 1. What Camouflage Means (In This Project)

Camouflage is about:
- appearing ordinary
- behaving predictably
- using non-suspicious language
- avoiding sharp edges in UX

Camouflage is **not**:
- hiding the app from the OS
- impersonating system apps
- bypassing permissions
- disguising as another product

Whimsy must always remain:
- ethical
- platform-compliant
- boring to outsiders

---

## 2. Surface-Level Camouflage (Identity)

### App Identity Rules
- App name: **Whimsy**
- App category: Stories / Reading
- App description: Fairy tales, short stories, calm reading

Forbidden terms anywhere in the app:
- chat
- message
- call
- online
- inbox
- status
- typing
- seen

All visible language must align with:
- stories
- reading
- pages
- moments
- listening
- quiet

---

## 3. UI Camouflage

### Visual Tone
- soft colors
- low contrast
- calm typography
- no aggressive animations

UI must feel:
- slow
- intentional
- non-reactive

Fast, sharp UI feels suspicious.

---

### Navigation Camouflage

Rules:
- No visible navigation to private features
- No tabs or menus exposing functionality
- No settings related to communication

All private functionality must be:
- non-discoverable
- trigger-based
- reversible instantly

If a user explores randomly, they must **never** find anything unusual.

---

## 4. Behavioral Camouflage

### Default Behavior
- App always opens to a story
- App always resumes to a story
- Backgrounding clears sensitive state

From the OS point of view:
> Whimsy is always reading content.

---

### Panic Behavior (Critical)

Panic behavior must:
- be instant (sub-second)
- be silent (no toast, no animation)
- clear navigation stack
- destroy in-memory state
- land on a random story

To an observer:
> “The page just changed.”

Panic must never:
- explain itself
- confirm it happened
- log an event

---

## 5. Interaction Camouflage

### Trigger Design
Triggers must:
- look meaningless
- use common gestures
- avoid uniqueness

Examples:
- tapping a specific word in a story
- long-press anywhere for a short duration

Triggers must not:
- show visual feedback
- be documented in UI
- be hinted at

---

### Accidental Trigger Handling
If a trigger is activated unintentionally:
- show harmless content (e.g., story note)
- never jump directly to private UI

This prevents accidental exposure.

---

## 6. Notification Camouflage

### Notification Content Rules
Notifications must never:
- show message text
- show sender identity
- show urgency clearly

Allowed notification styles:
- “New story available”
- “Reading update”
- “…”

Even emergency communication must appear:
- incomplete
- symbolic
- ambiguous

---

## 7. Message Obfuscation (Visual)

Before secure context is established:
- messages are masked
- previews are symbolic

Examples:
- `…`
- `>))`
- partial characters

Full meaning is revealed **only** after:
- intentional interaction
- safe state confirmation

---

## 8. Lifecycle Camouflage

On lifecycle events:
- app switch
- screen lock
- backgrounding

The app must:
- immediately clear private views
- restore a story view on resume

System snapshots must never contain:
- private UI
- readable content
- sensitive state

---

## 9. Semantic Camouflage (Language Discipline)

Even internally (code & docs), avoid language that leaks intent.

Prefer:
- “session” over “call”
- “moment” over “chat”
- “listener” over “receiver”

This reduces accidental exposure in:
- logs
- crash reports
- screenshots
- memory dumps

---

## 10. What Camouflage Avoids

By design, Whimsy avoids:
- fake system dialogs
- app icon disguise
- hiding from app launcher
- secret permissions
- deceptive UX tricks

Camouflage must be:
> **boring, calm, and explainable**

---

## 11. Failure Philosophy

If camouflage fails:
- app must fall back to story mode
- no attempt to recover silently
- no retries
- no escalation

Safety > continuity.

---

## 12. Enforcement Rules

Camouflage is enforced by:
- strict UI copy rules
- navigation isolation
- lifecycle guards
- panic overrides

If a feature weakens camouflage:
> the feature is wrong.

---

## 13. Summary

Camouflage in Whimsy means:
- normal appearance
- predictable behavior
- ambiguous signals
- instant reversibility

If someone watches the app for 5 minutes and feels:
> “This is just a story app”

Then camouflage is successful.

---

_End of camouflage document._
