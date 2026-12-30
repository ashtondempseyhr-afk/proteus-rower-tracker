# Proteus PAR-5000 — User Manual

This guide covers everyday use of the **Proteus PAR-5000** rowing stroke counter on your Android phone.

---

## 1. Before You Row

1. Open the app page in **Android Chrome** (bookmark it or add it to your Home screen).
2. Turn your phone's **Media volume** up—all cadence prompts and phase announcements play through the phone speaker.
3. Make sure your **profile** is selected at the top of the screen (e.g., **Ashton** or **Jos**). The active profile button is highlighted in blue.
4. Check the summary line under the profiles to confirm your **Damper (Resistance)**, **Session length (min)**, and **SPM targets** (Warm-Up / Main / Cool-Down).

---

## 2. Starting a Session

1. Tap the green **START** button.
   - This unlocks audio, preloads the `.wav` prompts, and keeps the screen awake.
   - The status badge will change to **ARMED**.
2. Place the phone securely **under the rowing machine seat**.
3. Begin rowing normally.
   - After **2 rhythmic strokes** are detected, the status switches to **ROWING**, the **Warm-Up** announcement plays (`warmup.wav`), and the **stroke cadence prompt** (`stroke.wav`) begins at your Warm-Up SPM.

---

## 3. During the Session

Your workout automatically splits into three phases based on total session minutes:

- **Warm-Up (10%)** — starts with `warmup.wav`.
- **Main (75%)** — transitions with `main.wav`.
- **Cool-Down (15%)** — transitions with `cooldown.wav`.

**Audio Behaviour:**
- `stroke.wav` repeats at the target SPM for the current phase.
- To keep phase announcements clear, `stroke.wav` pauses briefly before each transition and resumes `1.5 seconds` after the announcement finishes.

**Auto-Pause:**
- If you stop rowing for **5 seconds**, the app switches to **AUTO PAUSED**, trims active time back to your last completed stroke, and suspends all audio.
- Start rowing again to **resume automatically**—no buttons needed.

---

## 4. Ending a Session

- **Automatic End:** When your active rowing time reaches the target session length, the app plays `sessionend.wav` and ends the session.
- **Manual End:** Tap the red **END SESSION** button at any time. The app plays `sessionend.wav` and stops tracking.

After the session ends, the **Session Summary** card displays:
- **Active Time**
- **Strokes**
- **Avg SPM**
- **Est. kcal**

The app then saves your workout to the **Japan 2028 Sheet** and displays a green confirmation line (`Saved to Rower tab...`).

---

## 5. Offline Sessions & Retry Queue

If your phone has no Wi-Fi or mobile signal when a session ends:
- Your session is **not lost**—it is saved locally in an offline queue.
- A yellow bar will appear showing the number of queued sessions and a **Retry Now** button.
- Queued sessions also retry automatically the next time you open the app with an internet connection.

---

## 6. Settings & Profiles

Tap **Settings** (top right) to open the profile drawer:

- **Resistance Dial (1–8):** Match this to the damper setting on your rowing machine (used in the kcal estimate).
- **Session (min):** Total target workout length (`3–120 min`).
- **kcal Factor:** Personal calorie scaling multiplier.
- **Accel Thresh:** Motion sensitivity for stroke detection (`0.8–4.5`). Increase slightly if bumps trigger false strokes; decrease slightly if gentle strokes are missed.
- **WU / Main / Cool SPM:** Target stroke rate for each phase.
- **Cadence Audio Pacer:** Toggle `.wav` audio **On** or **Off (Silent)**.
- **Optional Note for Next Session:** Add a brief comment (e.g., *Knee felt great*). It clears after the session uploads.
- **Save Profile:** Saves changes for the currently selected user and closes the drawer.
- **+ Add Profile:** Creates a new user profile copying the current profile's settings.
- **Recent Saved (Local):** Shows your last 5 completed sessions on this phone.

---

## 7. Quick Troubleshooting

| Issue | What to Try |
| :--- | :--- |
| **No sound** | Check Android **Media volume**, confirm **Cadence Audio Pacer** is set to **On**, and tap **START** to unlock audio. |
| **Strokes not counting / stuck on ARMED** | Ensure the phone is flat and secure under the seat, then lower **Accel Thresh** slightly (e.g., by `0.1–0.2`). |
| **False strokes counted** | Raise **Accel Thresh** slightly in **Settings**. |
| **Old version showing after an update** | Refresh Chrome, open in an Incognito tab, or append `/?v=2` to the URL to clear cached files. |
| **Session didn't upload** | Wait until you are back online and tap **Retry Now** on the yellow queue bar. |