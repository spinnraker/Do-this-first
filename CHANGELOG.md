# Changelog

Your version is at the bottom of the Routine tab.

| Version | Date | What changed |
|---|---|---|
| **1.7.2** | Jan 2, 2027 | Beeps use sound clips, so they should no longer stop after the first exercise. |
| 1.7.1 | Jan 2, 2027 | Sound fixes: cues are set to play with the iPhone ring switch on silent, recover after calls, videos or switching apps, and beeps are louder. New Test sound button in Routine. |
| 1.7.0 | Dec 26, 2026 | Versions: see which one you have at the bottom of Routine, check for updates there, and get a banner to reload when a new one is ready. |
| 1.6.0 | Dec 26, 2026 | Express: 5, 10 and 15 minute versions of your routine, above the Start button. |
| 1.5.0 | Nov 14, 2026 | Dr. Jo's YouTube videos for the exercises, and your own video links. |
| 1.4.0 | Nov 14, 2026 | Dr. Jo exercises: shoulder circles, levator scapulae stretch, neck isometrics and nerve glide (the last two are off to start). |
| 1.3.0 | Nov 6, 2026 | Calmer sessions: soft beeps and short announcements. |
| 1.2.1 | Nov 4, 2026 | The voice download hint points to Read & Speak. |
| 1.2.0 | Nov 4, 2026 | The app is now called DTF, with a new icon. |
| 1.1.0 | Nov 4, 2026 | Voice picker and speaking speed. |
| 1.0.1 | Nov 4, 2026 | Long exercise cues wrap in the edit sheet. |
| 1.0.0 | Nov 4, 2026 | First version, as Neck PT: a timed, spoken daily neck routine that works offline. |

Versions before 1.7.0 were numbered afterwards from the commit history; the app didn't show a version then.

## Releasing

1. Bump `VERSION` and `RELEASED` in `engine.js`.
2. Set the same version in `package.json` and in the `CACHE` name in `sw.js`.
3. Add a row above, with the new version in bold.
4. If you added a file the app loads, add it to `FILES` in `sw.js` too.
5. `npm test` checks that the versions agree.
