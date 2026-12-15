# MyTokenLive: live queue and token management for clinics

**Live product:** [mytokenlive.com](https://mytokenlive.com)

MyTokenLive is a SaaS I designed, built and run on my own. It replaces the crowded waiting room in Indian clinics: patients get a token on WhatsApp, follow the live queue on their phone, and get a "come now" message when their turn is near.

> The source code is private because MyTokenLive is a live product used by clinics. This repository explains what I built and how it works. I'm happy to walk through the code in an interview.

![Reception dashboard](reception-dashboard.png)

## What it does

- **WhatsApp tokens:** patients scan the clinic's QR poster, pick a doctor and a day in WhatsApp, and receive their token with a link to the live queue
- **Live queue in the browser:** patients follow their place with an honest wait estimate, with no app to install
- **"Come now" messages** when the patient is close to the front, with an "I'm here" button
- **Reception dashboard** on phone, tablet or computer, with Recall, Absent, Delay and Next. It keeps working offline
- **Waiting-room TV display** that shows the queue
- **Per-doctor queues** with schedules, leave and one-tap doctor delays
- **Prescriptions, vitals and certificates** sent to patients on WhatsApp
- **GST receipts**, daily and weekly reports, and multi-branch views with one summary for the owner
- **Six languages** (English, Malayalam, Hindi, Tamil, Kannada, Telugu) on patient screens, the TV and WhatsApp

## Screenshots

| Reception dashboard | Patient's live queue |
| --- | --- |
| ![Reception dashboard](reception-dashboard.png) | ![Patient queue](patient-queue.png) |

| Waiting-room TV | WhatsApp booking |
| --- | --- |
| ![TV display](tv-display.png) | ![WhatsApp booking](whatsapp-booking.png) |

![Reports](reports.png)

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Vue 3, TypeScript, Vite |
| State | Pinia |
| Styling | SCSS with BEM, own design system |
| Backend | Laravel REST API, queue workers |
| Real-time | WebSockets with Laravel Reverb and Laravel Echo, with polling as a fallback |
| Offline | IndexedDB with an action outbox |
| Messaging | Meta WhatsApp Cloud API (direct), approved utility templates |
| Languages and fonts | Own i18n system, lazy-loaded language chunks, Noto Sans fonts with `unicode-range` |
| Infrastructure | Cloudflare |

## Architecture

```mermaid
flowchart LR
    R[Reception app<br/>works offline] -->|POST next, locked transaction| B[Laravel API]
    B --> D[(Database)]
    B -->|queue changed event| V[Laravel Reverb<br/>WebSockets]
    V -->|private channel| R
    V -->|public channel| P[Patient's phone]
    V -->|public channel| T[Waiting-room TV]
    P -. fetch own view .-> B
    T -. fetch own view .-> B
    B --> J[Queue worker]
    J --> W[WhatsApp Cloud API]
    Q[QR poster] --> W
    W -->|webhook| B
```

## Engineering highlights

### 1. Keeping every screen live, safely

When reception presses **Next**, the phone of every waiting patient and the TV update within moments.

- **No double calls.** Next is one API call. Inside a database transaction, Laravel locks the session row (`lockForUpdate()`), closes the current token and calls the next one. The screen also sends the token it thinks is in the room; if the queue has already moved, the API returns `409` and the screen refreshes instead of calling the wrong patient.
- **Events are only signals.** After the commit, Laravel broadcasts a small "queue changed" event through Laravel Reverb. Each screen then fetches its own view over HTTP, so the server decides what each screen may see. Staff screens use a private channel; patient phones and TVs use public channels that never carry names or phone numbers.
- **No thundering herd.** Many phones receive the same event at once, so the patient page waits a short random moment (jitter) before it refetches.

### 2. Reliable on bad networks

One composable, `useLiveRefresh`, runs on every live screen:

- Socket connected: refresh on each event, plus a slow poll every 60 seconds as a safety net.
- Socket down: poll every 10 seconds. Staff see "Updating every 10 seconds", so nobody thinks the screen froze.
- When the socket reconnects, the phone wakes or the tab comes back into view, the screen refreshes at once. A phone that slept in a pocket for 20 minutes shows the right token the moment it's unlocked.
- If no staff screen has checked in for 5 minutes, patient pages say "Clinic offline, last update hh:mm" instead of showing an old number as if it were live.

**The reception screen works fully offline.** It keeps the queue in IndexedDB and reserves a block of offline token numbers. Next, Recall, Absent, Delay and new walk-ins go into an outbox, each with an action id. When the connection returns, the outbox replays in order with the real times, and receipts make a repeated action harmless.

### 3. WhatsApp booking, "come now" and credits

Built directly on the Meta WhatsApp Cloud API.

- **Booking:** the QR poster opens WhatsApp with the clinic code filled in. A webhook replies with the clinic's doctors and their status (open, opens at 5 pm, full today). The patient picks a doctor and a day, sends their name, and gets a token with a "See your place" button. Rescheduling and cancelling work in the same chat.
- **Never slows the queue:** every message is an approved utility template, sent from a queue worker, so a slow WhatsApp API never delays the Next button.
- **"Come now" exactly once:** after each queue move, a job finds every patient now 3 places or fewer from the front (configurable). It claims the token with a conditional update (`WHERE come_now_sent_at IS NULL`), so two quick Next presses can't send the message twice.
- **Credits:** each clinic has a WhatsApp wallet. Each message costs ₹0.20 and failed messages are refunded. Free monthly credit is used first and expires after 3 months; bought credit never expires. The wallet shows "days left" based on the last 14 days of spending. **An empty wallet never blocks the queue**; only the messages stop. Clinics can also connect their own WhatsApp number through Meta's Embedded Signup.

### 4. Six languages without slowing the page

- My own small i18n system instead of vue-i18n: one JSON file per language and a `useLanguage()` composable with `t(key, params)`, dotted keys and English as the fallback.
- English is in the main bundle; every other language is its own chunk, loaded only when needed. A patient's phone downloads one language, not six. If a chunk fails on a bad network, English stays on screen and the next request tries again.
- Patient pages, the TV and WhatsApp show the clinic's language first with English below it, because in a waiting room you don't know who reads what.
- **Fonts:** Instrument Sans for Latin text and the matching Noto Sans font for Malayalam, Devanagari, Tamil, Kannada and Telugu, self-hosted in one font stack. Each font has a `unicode-range`, so the browser downloads a script's font only when that script is on screen. Token numbers (such as A-7) stay in Latin letters in every language, so they read the same for everyone in the room.

### 5. The hardest problem: an honest wait time

Telling a patient "about 24 minutes" sounds simple, but my first versions got it wrong in many ways.

- The basic estimate is the average gap between the last 10 Next presses, multiplied by the patients ahead. Until there are at least 3 gaps, it uses the doctor's usual consultation time.
- But "patients ahead" isn't just a position. Clinics mix walk-ins and appointments: a due appointment goes before walk-ins, an appointment not yet due shouldn't make walk-ins wait, a patient back from tests goes first, a priority patient can be called any time, and a late patient moves back a few places.
- So I wrote **`CallingOrder`, the single source of truth for who Next calls.** Its `predict()` method plays Next forward in time to get the real order everyone will be called in. The same function decides the actual Next, the wait estimates and the "come now" messages, so they can never disagree.
- On top of that: an appointment is never shown as earlier than its booked time, and a doctor delay (15, 30 or 60 minutes, set with one tap) is added for everyone, with one WhatsApp message to each waiting patient.

## What I learned

- **Send signals, not data.** Broadcasting "something changed" and letting each screen fetch its own view kept private data off public channels and made every screen simpler.
- **Design for the worst network, not the best.** Polling fallbacks, offline reception and "clinic offline" messages matter more in a real clinic than any feature.
- **One source of truth.** Putting the calling order in one place made the Next button, the wait times and the WhatsApp messages agree by design.

## About me

I'm Sharon, a frontend engineer with 5+ years of experience in React and Vue. I also built [FrogBill](https://frogbill.com), an invoicing and service management SaaS. See the [FrogBill showcase](https://github.com/Sharonarmin/frogbill-showcase).

[Portfolio](https://shaaron.in) · [LinkedIn](https://www.linkedin.com/in/sharonv96/)
