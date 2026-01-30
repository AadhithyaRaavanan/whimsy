
No communication feature exists outside this flow.

---

## 3. Audio & Video Calls

### 3.1 Technology Model

Calls are implemented using:
- peer-to-peer communication (WebRTC-style model)
- direct device-to-device media flow

The backend (if present) is used **only** for:
- session signaling
- connection negotiation

Backend must never:
- relay media
- record media
- inspect content

---

### 3.2 Call Lifecycle

A call session consists of:

1. Intent confirmation (explicit user action)
2. Secure session key generation
3. Peer connection establishment
4. Live media streaming
5. Immediate teardown on exit

At no point is call media:
- stored
- cached
- logged

---

### 3.3 Audio Call Rules

- Audio is streamed only while the call is active
- Microphone access is requested explicitly
- Audio is muted by default until confirmed

On any of the following events, the call must terminate:
- app background
- screen lock
- panic trigger
- route change

---

### 3.4 Video Call Rules

Video calls follow all audio call rules, plus:

- Camera access is requested only at call start
- Video preview is shown only after user intent
- No thumbnails or snapshots are saved

If video permission is denied:
- the system must fall back to audio
- no retries or prompts are shown automatically

---

## 4. Voice Messages

### 4.1 Recording Model

Voice messages are:
- recorded locally
- stored temporarily in encrypted form
- associated with a single session

Rules:
- recording starts only on explicit action
- recording stops immediately on release
- no background recording

---

### 4.2 Delivery Model

Before sending:
- audio is encrypted on-device
- plaintext is destroyed
- only encrypted payload leaves the device

After sending:
- local copy is deleted unless explicitly retained
- receiver decrypts only in secure context

---

### 4.3 Playback Rules

Voice messages:
- do not auto-play
- do not show waveforms publicly
- do not expose duration unless intentional

#### Audio Output Safety

By default, voice messages must play **only through private audio routes**.

Allowed output routes:
- wired earphones
- Bluetooth earphones / headset

Forbidden by default:
- device loudspeaker

If no private audio route is connected:
- playback must NOT start
- UI must remain silent
- no fallback to speaker is allowed automatically

Speaker playback is allowed **only if**:
- the user explicitly selects it
- the action is intentional and visible

#### Playback Interruption

Playback must stop immediately on:
- panic trigger
- lifecycle change (background / lock)
- navigation change
- audio route change (earphones disconnected)

---

## 5. Photo Sharing

### 5.1 Capture & Selection

Photos may be:
- captured via camera
- selected from gallery

Rules:
- access is requested only when needed
- no background access
- no gallery scanning

---

### 5.2 Processing & Transmission

Before sending:
- image is processed in-memory
- metadata (EXIF, location, device info) is stripped
- image is encrypted locally

The backend never sees:
- original image
- metadata
- preview

---

### 5.3 Viewing Rules

Photos are:
- decrypted only when viewed
- rendered in-memory
- never cached automatically

On exit:
- decrypted data must be destroyed
- no thumbnails persist

---

## 6. Video Sharing

### 6.1 Video Constraints

Video sharing is intentionally limited:

- short duration only
- no background uploads
- no streaming previews

This reduces:
- exposure time
- storage footprint
- attack surface

---

### 6.2 Transmission Model

- video is encrypted in chunks
- chunks are sent sequentially
- receiver reconstructs only after full receipt

Partial data is useless without all chunks.

---

### 6.3 Playback Rules

- playback only in secure context
- no autoplay
- no OS-level media controls
- immediate teardown on interruption

---

## 7. Storage & Retention Rules

Whimsy follows a **Mobile Vault model** for any retained communication data.

Storage is **opt-in**, **isolated**, and **app-bound** by design.

---

### 7.1 Default Behavior

By default:

- no media is stored permanently
- no message history is assumed
- no automatic backups exist
- no data survives session termination

Data disappearance is the **default and expected behavior**.

---

### 7.2 Mobile Vault Model

When retention is explicitly enabled, all retained data is stored inside a **Mobile Vault**.

The Mobile Vault is:
- local to the device
- isolated from the OS media system
- inaccessible to other applications
- invisible to file managers
- excluded from system galleries and media scanners

Stored data **cannot be viewed, exported, or interpreted outside the app**.

---

### 7.3 Send / Receive Separation

Stored communication data is logically separated into:

- **Sent Vault**
- **Received Vault**

Rules:
- sent and received media are stored independently
- no shared indexing or correlation
- deletion in one vault does not imply retention in the other
- vaults do not infer conversation history

This separation reduces linkage and minimizes exposure.

---

### 7.4 Encryption Guarantees

All vault content is:

- encrypted at rest
- encrypted per-item (not per-vault)
- decrypted only in-memory
- decrypted only during intentional access

Encryption keys:
- are device-bound
- are never exported
- are never stored in plaintext
- are destroyed on panic and lifecycle events

Without the Whimsy application:
> **vault data is unreadable, unusable, and meaningless**

---

### 7.5 Access Rules

Vault access requires:
- explicit user intent
- active secure context
- unlocked application state

Vault content must never be:
- accessible via file system
- previewed by the OS
- shared with other apps
- included in backups
- exposed via screenshots

---

### 7.6 Revocation & Deletion

Retention must be:
- revocable at any time
- destructive upon revocation

When retention is disabled:
- vault keys are destroyed
- all stored data becomes unrecoverable
- no restoration is possible

Deletion is **cryptographic**, not logical.

---

### 7.7 Failure Handling

If vault integrity is compromised or uncertain:
- access must be denied
- data must not be partially recovered
- the system must fall back to non-retentive mode

Safety overrides convenience.

---

### 7.8 Summary

Storage in Whimsy is:

- optional
- encrypted
- app-bound
- non-exportable
- revocable
- isolated by design

The Mobile Vault exists to allow **controlled retention**,  
not to create history.

If the app is not present:
> **the data does not exist in any usable form.**

---

## 8. Notification Behavior

Communication events must never:
- reveal content
- reveal sender
- reveal media type

Allowed notification examples:
- “New story update”
- “…”

All communication notifications are **camouflaged**.

---

## 9. Failure Handling

If any step fails:
- encryption failure
- network failure
- permission denial
- lifecycle interruption

The system must:
- abort the action
- clean up state
- return to story mode

No retries without explicit intent.

---

## 10. Security Guarantees

Communication must guarantee:
- end-to-end confidentiality
- no silent persistence
- instant teardown
- zero recovery without intent

Any feature that weakens these guarantees must be rejected.

---

## 11. What This Design Avoids

Whimsy intentionally avoids:
- background calls
- cloud recording
- media previews in notifications
- media auto-download
- persistent chat history

These tradeoffs are intentional.

---

## 12. Summary

Communication in Whimsy is:
- hidden
- intentional
- ephemeral
- encrypted
- reversible instantly

If communication feels fragile, that is by design.

Safety and control matter more than convenience.

---

_End of communications document._
