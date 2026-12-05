# StateSync Web: Websites That Resume Themselves

A web app that reconstructs a user's exact working state across devices, instead of only restoring saved data.

## The problem
Web apps lose context when users change devices, lose connectivity, close the browser, switch tabs, crash, or return after days. Only explicitly saved data comes back. UI position, unsaved work, workflow stage, selections, temporary calculations and half-completed actions are lost.

## The idea
Every action is captured as an **event** (event sourcing). Any device replays the events to rebuild the exact state, so the user sees: *"You were editing this dashboard, at this workflow stage, with these unsaved changes."*

## Demo: Dashboard Designer
A mini dashboard builder with a three-stage workflow: **Design → Configure → Publish**. Two simulated devices (Laptop A and Tablet B) work on the same dashboard.

## Features
| Requirement | How it works |
|---|---|
| State capture | Edits, selections, step changes and form input become events (UI position, unsaved work, workflow stage, selected widget, live calculation, half-filled publish form) |
| Synchronization | Events go to a shared event log; online devices pick up changes immediately |
| Conflict resolution | Per-field version numbers. Different fields merge automatically. Same field edited on two devices shows a "Keep mine / Take theirs" prompt. UI position (step, selection) uses last-writer-wins |
| Cross-device recovery | A new device signs in, replays the log and shows a "resume where you left off" card |
| Offline / online | Offline edits are queued on the device and synced on reconnect. A badge shows online status and unsaved count |
| Unfinished workflows | Closing and reopening the browser resumes the same step with the same partial data |
| Permissions | Editor / Viewer roles, plus per-widget locks held by the locking device |
| Time travel | A slider replays the event log to any earlier moment |
| Persistence | State, queues and log survive a page refresh (localStorage) |

## Run it
No build step. Open `index.html` in a browser, or host it on GitHub Pages.

Try this:
1. Click **Play conflict scenario**, then turn Laptop A **Online**. A conflict appears on one field while the other field merges automatically.
2. Click **Close browser** on a device, then **Reopen browser** to see the resume card.
3. Click **Reset demo**, then **Sign in and resume** on Tablet B.
4. Set a device to **Viewer**, or **Lock** a widget on one device and try editing it from the other.
5. Drag the **time travel** slider.

## Tech
HTML5, CSS3, vanilla JavaScript (ES6), event sourcing, version-based conflict detection, local persistence.

## Current limitations
Both "devices" run in one browser page and the shared server is an in-memory object, so cross-device sync is simulated. The conflict, merge, replay and offline-queue logic is real.

## Future scope
Real backend (Node.js, Express, Socket.IO, MongoDB) for true multi-device sync, IndexedDB with a service worker for offline-first loading, QR-based "continue on phone", and CRDT-based merging for text fields.
