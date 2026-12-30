# Proteus PAR-5000 Rowing Stroke Counter

A lightweight, single-file web application (`index.html`) designed to run in **Android Chrome** on an Android 10 device placed under a rowing machine seat. It detects rowing strokes using device motion sensors, paces workouts with `.wav` audio prompts, manages per-user profiles locally, and logs completed sessions to a Google Sheet via a Google Apps Script web app.

---

## Features

- **Under-Seat Stroke Detection:** Uses the browser `devicemotion` API with an exponential moving average (EMA) filter (`ALPHA = 0.25`), configurable acceleration threshold, and refractory period (`1100 ms`) to prevent double-counting.
- **Automatic Start & Pause:** Arms on `START`, locks into `ROWING` after 2 rhythmic strokes within `4.2 s`, and auto-pauses after `5 s` of inactivity (trimming active time back to the last recorded stroke).
- **Phase-Based `.wav` Audio Pacer:** Uses the Web Audio API to play `stroke.wav` at the active phase cadence (SPM), with one-shot announcements for `warmup.wav`, `main.wav`, `cooldown.wav`, and `sessionend.wav`.
- **Announcement Protection Window:** Suppresses cadence calls from `2.5 s` before a phase boundary until `1.5 s` after any announcement finishes so spoken prompts remain clear.
- **Multi-User Profiles & Persistence:** Stores per-user settings (`resistance`, `minutes`, phase SPMs, `kcalFactor`, `thresh`, audio toggle), recent session history, and an offline upload queue in `localStorage`.
- **Google Sheets Sync with Offline Queue:** `POST`s session summaries to a Google Apps Script endpoint (`WEB_APP_URL`) using a shared token. Failed uploads queue locally and retry automatically on load or via **Retry Now**.

---

## Repository Contents

Place all files in the **same directory** (no spaces in filenames):

| File | Purpose |
| :--- | :--- |
| `index.html` | Single-file app (HTML, CSS, and JavaScript). |
| `stroke.wav` | Cadence prompt played at the current phase SPM. |
| `warmup.wav` | Played once upon 2-stroke lock-in at session start. |
| `main.wav` | Played once when transitioning from Warm-Up (10%) to Main (75%). |
| `cooldown.wav` | Played once when transitioning from Main (75%) to Cool-Down (15%). |
| `sessionend.wav` | Played once when the target duration ends or **END SESSION** is tapped. |

---

## Configuration

At the top of the `<script>` block in `index.html`, verify these constants before hosting:

```javascript
const WEB_APP_URL = 'https://script.google.com/macros/s/<YOUR_DEPLOYMENT_ID>/exec';
const SHARED_TOKEN = '<YOUR_SHARED_TOKEN>';
const PROGRAM_START_DATE = new Date('2027-01-11T00:00:00+13:00');
const AUDIO_BASE_URL = './';
```

- **Hosting:** Must be served over **HTTPS** (e.g., GitHub Pages) so Chrome grants access to `devicemotion`, `wakeLock`, and Web Audio playback.
- **Audio Assets:** Loaded relative to `AUDIO_BASE_URL` (`./`) with `playbackRate = 1.0` and `gain = 1.0`.

---

## Payload Format (Google Apps Script)

Completed sessions are sent as `POST` (`Content-Type: text/plain;charset=utf-8`) with the following JSON body:

```json
{
  "token": "<SHARED_TOKEN>",
  "user": "Ashton",
  "resistance": 3,
  "durationSeconds": 1200,
  "durationFormatted": "20:00",
  "strokes": 412,
  "avgSpm": 20.6,
  "estKcal": 122.3,
  "notes": "W1"
}
```

- **Notes:** If an optional note is entered in Settings before the session, it is appended with the program week (e.g., `Knee felt great (W1)`).

---

## Browser & Device Notes

- **Target Environment:** Android 10 Chrome (phone speaker output).
- **Screen Wake Lock:** Requested when `START` is tapped to keep the screen and motion sensors active during the row.
- **Cache Busting After Updates:** If GitHub Pages updates do not appear immediately on the phone, open the URL with a query parameter (e.g., `/?v=2`) or test in an Incognito tab.