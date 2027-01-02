# DTF

DTF: a daily neck routine for cervical spondylosis that runs the session for you: it reads out each exercise, times the holds, counts reps and sides, and keeps your history. Same look and setup as Habito: black and white, no account, works offline.

## Use it

```sh
npm start          # http://localhost:8080
npm test           # engine tests
```

No dependencies and no build step. To put it on your iPhone, host the folder on any static host (GitHub Pages works: Settings → Pages → deploy from this branch), open it in Safari, then Share → Add to Home Screen. It runs full-screen and offline. Data stays on the device; use Routine → Export backup to keep a copy.

## The session

Tap **Start today’s routine** and put the phone face-up on a table. For each exercise:

1. **Next up** card (8 s): the voice announces the exercise name only ("Next: Side bends"). The description stays on screen. Tap *Start now* to skip ahead.
2. **Get ready** (3 s). For each-side exercises the voice says which side to start on.
3. **Hold**: a big countdown ring. A soft low tone starts the hold, quiet ticks mark the last 3 seconds, and a gentle two-note tone ends it. No spoken countdown.
4. **Rest** (3 s between reps, 10 s between sets and when switching sides), then the next rep. Side switches are announced ("Switch to right side"); alternating exercises just say "Left" or "Right".

Moving reps with no hold (wall angels) are either auto-paced (one every 4 s, counted aloud) or tap-to-count with a big +1 button. Choose in Routine.

Controls: Pause/Resume, Back one rep, Skip exercise, End. **Stop & get seen** pauses and lists the warning signs.

- The screen stays awake (Screen Wake Lock, iOS 16.4+).
- Switching away from the app pauses the session. Closing or reloading the app keeps your place; reopen and tap Resume.
- A session left unfinished on an earlier day is saved to History as "ended early".

After the session there's an optional check-in: pain before and after (0–10), whether any exercise made arm tingling or numbness worse (with an offer to turn that exercise off), and a note.

## Express versions

Short on time? Pick **5**, **10** or **15 min** above the Start button (**Full** is the default each day). Express is built from the exercises you have turned on, so anything you turned off stays off:

- It only cuts sets and reps, never above your routine. Hold and rest times don't change.
- It fits in as many exercises as it can (stretches at 1 set, others at 5 reps), then adds sets and reps back with the time left. At 5 minutes some exercises are left out, starting with overlapping stretches and the warm-up.
- A finished express session counts for the day and your streak, and is labelled in History.
- A length is hidden if your full routine is already that short.

## Differences from the original spec

Built as a home-screen web app like Habito instead of Expo, so:

- **Reminders** go through Calendar. Routine → Add to Calendar creates a daily "Neck PT" event with an alert (one or two times a day). iPhone home-screen web apps can't schedule their own notifications.
- **Haptics**: iPhone Safari has no vibration API, so cues are tones and voice instead. Android phones also vibrate.
- **Voice and tones** use the Web Speech API and short generated sound clips. On iOS 16.4+ the app asks to play as media so the ring switch shouldn't mute it, which can pause other music. If you hear nothing, tap Routine → Test sound, turn up the volume while it plays, and check that the phone isn't connected to Bluetooth.

## How it works

- `engine.js` is pure logic with tests. It compiles the enabled exercises into a flat list of timed steps (intro → ready → hold → rest …). The app walks that list using wall-clock time, so pausing, going back a rep and resuming after a reload stay accurate.
- Exercises marked "Dr. Jo" follow Ask Doctor Jo (askdoctorjo.com): shoulder circles and the levator scapulae stretch from her cervical spondylosis routine, plus neck isometrics and a nerve glide (both off by default; check with your PT). New exercises are added once to existing routines without changing your edits. Her YouTube videos play inside the app (▶ on Today, "Watch video" in a session, which pauses first). Any exercise can have a video: paste a YouTube link in its edit sheet. Videos need an internet connection; everything else works offline.
- Each session stores a snapshot of the exercises as they were when it started. Editing the routine only changes future sessions.
- `app.js` handles the UI and saves to `localStorage` (`neckpt:v1`). Saved and imported data is checked when it loads. Anything that can't be read is kept under a `neckpt:v1:unreadable:*` key instead of being overwritten.
- `sw.js` caches the app for offline use. Each release bumps the version in `engine.js`, `package.json`, `sw.js` and [CHANGELOG.md](CHANGELOG.md); `npm test` checks they agree. The app shows its version at the bottom of Routine, and a banner offers to reload when a new one has downloaded.

This app times and logs the routine your clinician gave you. It isn't medical advice.
