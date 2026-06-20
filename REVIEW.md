# Review Notes

I went through the vendor's code against the spec. Findings are grouped by severity — Critical, High, Medium, Low.

---

## Deliverable 1 — Code Review Findings

---

### Critical

#### 1. Loading and loaded states are swapped

- **Severity:** Critical  
- **Description:** When `isLoading` is true, the component shows the message list. When it's false, it shows the spinner. That's backwards from what the spec asks for.  
- **Why it matters:** Users see an empty list while data is loading, then a spinner once messages arrive — so the screen looks broken either way.

---

#### 2. History GET has no auth header

- **Severity:** Critical  
- **Description:** The initial fetch for `/sessions/{sessionId}/messages` never sends `Authorization: Bearer <token>`. The component gets `token` from `useAuth()` and uses it for mood and send, but not for loading history. The spec says every request needs that header.  
- **Why it matters:** Anywhere auth is enforced, history just won't load. That's the main point of this screen.

---

#### 3. Errors get swallowed — users see an empty chat instead

- **Severity:** Critical  
- **Description:** There's an `error` state, but it's never set and never shown. No Retry button anywhere. On failure, the catch block clears messages and turns loading off, which — once the loading bug is fixed — would look like a successful empty session. The spec wants a clear error state and says failures shouldn't look like "no messages."  
- **Why it matters:** A 500 or bad Wi‑Fi looks like "you have no messages." No way to retry, and people might start typing thinking it's a new conversation when the load actually failed.

---

#### 4. History doesn't refetch when `sessionId` changes

- **Severity:** Critical  
- **Description:** The REST effect has an empty dependency array. The spec says if `sessionId` changes while the screen is open, history should reload.  
- **Why it matters:** Switch sessions in the app and you'll keep seeing the old conversation. Wrong data on the wrong session — hard to fix without a full refresh.

---

#### 5. No protection against stale fetch responses

- **Severity:** Critical  
- **Description:** If `sessionId` changes while a request is still in flight, nothing stops the older response from updating messages after the newer one. The spec asks for an abort or some kind of guard.  
- **Why it matters:** Even after fixing the dependency array, fast navigation can still show the wrong messages briefly — or for good. Same kind of bug as #4.

---

#### 6. WebSocket handler mutates state in place

- **Severity:** Critical  
- **Description:** Incoming messages do `messages.push(msg)` then `setMessages(messages)` — same array, changed in place. The spec wants `setMessages(prev => [...prev, msg])`. The handler also closes over `messages` from when the effect ran, so it can miss updates.  
- **Why it matters:** React often won't re-render when the reference hasn't changed, so live mentor messages might never show up. When they do, you're sharing a mutated array across renders, which gets messy fast.

---

#### 7. WebSocket never gets closed

- **Severity:** Critical  
- **Description:** The WebSocket effect has no cleanup — no `return () => ws.close()`. The spec says to close on unmount and when `sessionId` changes.  
- **Why it matters:** Navigate away and the socket keeps running, pushing messages into a component that's gone. Classic leak, and you'll get cross-session bleed if the user comes back.

---

#### 8. Reconnect logic doesn't actually reconnect

- **Severity:** Critical  
- **Description:** On an unclean close, the code creates a new `WebSocket` inside `setTimeout` but never stores it or re-attaches `onmessage` / `onclose`. The recursive `retry()` also doesn't keep one managed connection. The spec wants exponential backoff that actually restores a working subscription.  
- **Why it matters:** Drop Wi‑Fi for two seconds and real-time messaging is dead for the rest of the session. The user has no idea mentor replies aren't coming through.

---

### High

#### 9. URLs hardcoded in the component

- **Severity:** High  
- **Description:** `API_BASE_URL` and `WS_BASE_URL` are literal staging URLs in the file. The spec says these should come from `app.config.ts`.  
- **Why it matters:** You can't point the same build at dev, staging, or prod without editing source. Worse, the component says staging and `app.config.ts` says localhost — two different sources of truth.

---

#### 10. Timing constants duplicated (and mood debounce is wrong)

- **Severity:** High  
- **Description:** Reconnect settings and `MOOD_DEBOUNCE_MS = 400` are copy-pasted into the component instead of imported from config. The spec says 250ms for mood.  
- **Why it matters:** These values will drift the moment someone updates config and forgets the component. Extra mood API calls at 400ms too — small on its own, but it's the wrong number.

---

#### 11. HTTP errors treated as success

- **Severity:** High  
- **Description:** The code goes straight to `res.json()` without checking `res.ok`. A 401 or 500 still ends up in `setMessages(data)`.  
- **Why it matters:** Related to #3 but worth calling out on its own — auth failures won't hit the catch block, they'll try to parse error HTML/JSON as messages. User still gets no error UI.

---

#### 12. No empty state

- **Severity:** High  
- **Description:** A successful load with zero messages renders a blank `<ul>`. The spec wants something like "Start the conversation."  
- **Why it matters:** First-time sessions feel like something failed. Small copy fix, but the spec is clear about it.

---

#### 13. Messages keyed by index

- **Severity:** High  
- **Description:** The spec wants `key={m.id}`. They're using the loop index.  
- **Why it matters:** Messages get sorted by timestamp, so order can change after render. Index keys make React reuse the wrong DOM nodes — text jumps, scroll position gets weird.

---

#### 14. Send is a `<div>`, not a proper button

- **Severity:** High  
- **Description:** Send is `<div className="send-button" onClick={onSend}>`. Not focusable, not keyboard-friendly, and never disabled. The spec wants it disabled when input is empty or while sending, and wants real controls.  
- **Why it matters:** Keyboard users can't send. Screen readers won't treat it as a button. And double-click while `isSending` is true can fire twice — duplicate optimistic messages, duplicate POSTs.

---

#### 15. Raw `fetch` instead of `apiClient`

- **Severity:** High  
- **Description:** All three network calls use bare `fetch` in the component. The spec says to go through the shared `apiClient` for auth, base URL, and retries.  
- **Why it matters:** The missing auth header on GET is exactly the kind of thing `apiClient` is supposed to prevent. This screen will keep drifting from the rest of the app.

---

#### 16. Failed sends leave ghost messages in the UI

- **Severity:** High  
- **Description:** Optimistic append happens, then POST. If POST fails, there's no catch, no toast, no rollback — the message stays in the list.  
- **Why it matters:** User thinks they said something; backend never got it. In a coaching app that's a trust problem, not just polish.

---

### Medium

#### 17. Unmount can accidentally trigger reconnect

- **Severity:** Medium  
- **Description:** Closing a socket on unmount usually fires `onclose` with `wasClean: false`, which kicks off the reconnect path on a component that's already gone. No `isMounted` flag or similar.  
- **Why it matters:** Piles onto the leak in #7 — timers and orphan sockets running after you've navigated away.

---

#### 18. `JSON.parse` on WebSocket data can throw

- **Severity:** Medium  
- **Description:** Bad or non-JSON frames will throw in `onmessage` with no try/catch.  
- **Why it matters:** One malformed message could kill the handler for that socket. Reconnect would be the fallback, except reconnect is broken (#8). Less common, but not made up.

---

#### 19. Optimistic IDs can duplicate

- **Severity:** Medium  
- **Description:** ID is derived from message text (`id: \`local-${draft}\``). Send "hello" twice and you get two messages with the same key.  
- **Why it matters:** React key warnings, possible UI glitches. Easy fix — use a counter or `crypto.randomUUID()`.

---

#### 20. Mood slider accessibility is thin

- **Severity:** Medium  
- **Description:** There's a `<label>Mood</label>` wrapping a range input, which is okay, but no `aria-valuetext` for the current value and nothing tied to the config accessibility tokens.  
- **Why it matters:** Screen reader hears "Mood" but not "Mood, 7 out of 10." Not as bad as the Send div, but below where the spec wants us.

---

#### 21. No sign of responsive breakpoints from config

- **Severity:** Medium  
- **Description:** The spec expects layout to use breakpoint tokens from config (480px mobile). This file only has class names — no token imports, no responsive logic.  
- **Why it matters:** Styles might live in a separate CSS file we weren't given, so I'm not marking this Critical. But from what we have, there's no hook-up to the design system.

---

#### 22. Fetch and WebSocket logic should probably be hooks

- **Severity:** Medium  
- **Description:** The spec suggests pulling data flow into hooks like `useSessionMessages` / `useSessionStream` rather than inline effects.  
- **Why it matters:** Not a user-facing bug today. Mostly about maintainability — though I'd argue the lifecycle bugs above are easier to miss when everything lives in one 200-line component.

---

### Low

#### 23. `error` state is unused

- **Severity:** Low  
- **Description:** Declared, never touched. Looks like error handling was started and not finished.  
- **Why it matters:** Ties into #3. On its own it's just dead code, but it's a hint about what's incomplete.

---

#### 24. Refetch doesn't reset messages at the start

- **Severity:** Low  
- **Description:** New fetch sets `isLoading` true but leaves old messages on screen until the response arrives.  
- **Why it matters:** Once #4 and #5 are fixed, clearing messages at fetch start would avoid a flash of stale content. Minor.

---

#### 25. Composer input has no accessible name

- **Severity:** Low  
- **Description:** Placeholder text only — no label or `aria-label`.  
- **Why it matters:** Some assistive tech skips placeholder-only fields. Worth fixing alongside the Send button work.

---

## Deliverable 2 — Config Review Findings

---

### High

#### C1. Missing `accessibility` section

- **Severity:** High  
- **Description:** The spec requires:

  ```ts
  accessibility: {
    minTouchTargetPx: 44,
    reducedMotion: "respect",
  }
  ```

  It's not there.  
- **Why it matters:** Nothing in the app can read touch-target or reduced-motion requirements from config. The spec assumes this exists.

---

#### C2. Base URLs are hardcoded localhost

- **Severity:** High  
- **Description:** `apiBaseUrl` and `wsBaseUrl` are literal `http://localhost:8080/...`. The spec wants environment-driven values.  
- **Why it matters:** Same problem as the component's staging URLs — you can't deploy without changing code. And the two files disagree on which environment they're targeting.

---

#### C3. Mood debounce is 400ms, spec says 250ms

- **Severity:** High  
- **Description:** `moodDebounceMs: 400` vs 250 in the spec.  
- **Why it matters:** Anything importing this sends mood updates slower than product expects. The component also hardcodes 400, so they're consistent with each other — just both wrong.

---

#### C4. Mobile breakpoint is 600, spec says 480

- **Severity:** High  
- **Description:** `breakpoint.mobile: 600` should be `480` per the spec.  
- **Why it matters:** Layout won't switch to mobile until 600px wide. A lot of phones sit in the 390–480 range and would get the wrong layout.

---

### Medium

#### C5. Duplicate `color.primary` key

- **Severity:** Medium  

  ```ts
  primary: "#6366F1",  // overwritten
  primary: "#4F46E5",  // this one wins at runtime
  ```

- **Description:** JS silently drops the first key. Runtime value `#4F46E5` matches the spec, so colors work today.  
- **Why it matters:** Someone could easily delete the second line thinking `#6366F1` is the real token and ship the wrong brand color. Sloppy, and the kind of thing that causes a confusing bug later.

---

### Low

#### C6. Nothing imports this config yet

- **Severity:** Low  
- **Description:** The screen ignores `app.config.ts` entirely and defines its own constants.  
- **Why it matters:** Not strictly a bug inside the config file — reconnect defaults do match the spec. But the config can't do its job until components actually use it.

---

## Deliverable 3 — Vendor Email

---
```
To: xyz@company.com  
From: atifmoin3@gmail.com  
Subject: Code review - fixes needed

Hi XYZ,

I reviewed `SessionScreen.tsx` and `app.config.ts` against our spec and wanted to share feedback before we move this into staging.

A few things need to change before we can merge:

P0 — Critical

The history fetch is missing the auth header, and the loading/error/empty states aren't right — loading and loaded are actually flipped, and failures fall through to what looks like an empty chat with no retry. WebSocket handling needs work too: sockets aren't closed on unmount, incoming messages mutate state in place, and the reconnect path creates new sockets without attaching handlers, so real-time messaging won't recover after a drop. Send should be a real `<button>`, disabled when the input is empty or a send is in flight.

P1 — High

Pull URLs and timing constants from `app.config.ts` instead of hardcoding staging values in the component. Key list items by message `id`, not index. Surface or roll back failed sends so users don't see messages that never reached the server. On the config side: add the `accessibility` block from the spec, fix mood debounce to 250ms, mobile breakpoint to 480px, and remove the duplicate `color.primary` entry.

P2 — Low

Extract the fetch/WebSocket logic into hooks (per our integration notes) and hook responsive styles up to the breakpoint tokens.

Happy to jump on a quick call if any of this is unclear. Once the blocking items are in, we can run it against staging on our side.

Thanks,  
Atif Moin
```
---
