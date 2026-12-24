<div align="center">

# ⏱ FlowTrack

**The time tracker that logs to Jira for you: on Windows, in your browser and on
your phone.**

One hotkey to start a timer · sprint-ticket autocomplete · meeting detection ·
worklogs pushed to Jira when you stop.

[![Latest release](https://img.shields.io/github/v/release/harshit9466/flowtrack-releases?style=flat-square&color=6366f1&label=latest)](https://github.com/harshit9466/flowtrack-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20%7C%20browser%20%7C%20phone-1f2937?style=flat-square)](https://flowtrack.space)
[![Price](https://img.shields.io/badge/price-free-16a34a?style=flat-square)](https://github.com/harshit9466/flowtrack-releases/releases/latest)

[**⬇ Download for Windows**](https://github.com/harshit9466/flowtrack-releases/releases/latest) ·
[**Open in your browser**](https://app.flowtrack.space) ·
[**flowtrack.space**](https://flowtrack.space) ·
[Features](https://flowtrack.space/features.html) ·
[Changelog](https://flowtrack.space/changelog.html)

<br>

<img src="docs/og.png" alt="FlowTrack — the time tracker that logs to Jira for you" width="720">

</div>

---

This repository hosts the **signed Windows installers** and the **auto-update
manifest** (`latest.json`). The application source is private; issues and feedback
are welcome here or in the app's built-in feedback form.

---

## What it does

**Quick Capture** — Press `Ctrl+Shift+Space` from any app, type part of a ticket
number, hit Enter. The timer's running. No window to find, no mouse.

**Jira integration** — Connect with OAuth (no API token to generate). Sprint
tickets autocomplete as you type; worklogs push back to Jira when you stop a
timer. Editing a session's time updates the existing worklog rather than adding a
duplicate.

**Browser and phone** — Open [app.flowtrack.space](https://app.flowtrack.space)
and sign in: the same timers, tasks, Jira tickets and reports, on any computer,
tablet or phone. Put it on your home screen and it opens like any other app. The
tray, the hotkey, meeting detection and the reminders are the Windows app's.

**Meeting detection** (Windows) — FlowTrack sees when Teams, Zoom, Webex, Slack or
a browser meeting is using your microphone, from what Windows itself records, and
reads the window's title to name the meeting. **No audio is recorded and no call
content is read** — this runs entirely on your machine.

**Smart nudges** (Windows) — Reminders for the things people forget: returning from idle,
a timer left running past your work hours, working with no timer, the
end-of-day wrap-up. Every nudge type can be turned off.

**AI assistant (optional)** — Draft session descriptions, end-of-day summaries,
and morning plans from real session data. Six providers: the Claude and OpenAI
APIs, the Gemini API, Claude Code, Antigravity, and a local Ollama model if
you'd rather nothing leave your machine.

**Dashboard & analytics** — Daily totals, session counts, streaks, per-ticket
time, focus vs. meeting load, and CSV export. Sessions group under tasks by
ticket number.

**Auto-updates** — New versions install themselves. Turn it off in settings if
you'd rather update manually.

---

## Install

1. Download the latest `.msi` (or `-setup.exe`) from
   [Releases](https://github.com/harshit9466/flowtrack-releases/releases/latest).
2. Run the installer.
3. Launch FlowTrack from the Start menu — it lives in the system tray.
4. Create an account, then connect Jira from Settings → Integrations.

**Requirements:** Windows 10 or 11, ~100 MB disk, an internet connection for sync.
Future updates install automatically.

**No Windows, or away from it?** Open <https://app.flowtrack.space> in any browser.
On a phone or a tablet, FlowTrack shows how to put it on your home screen.

---

## Privacy

- All API traffic is HTTPS. Jira tokens and AI API keys are encrypted at rest
  with AES-256-GCM, never stored in plain text.
- Activity/window-title tracking is **local only** — it never leaves your machine,
  and only the Windows app does it.
- No telemetry, no analytics, no ad tracking. In a browser, one cookie: the one
  that keeps you signed in.
- You can export your data (CSV or JSON) or delete your account (Settings →
  Profile) at any time; deletion removes your data within 30 days.

Full policy: [flowtrack.space/privacy.html](https://flowtrack.space/privacy.html)

---

## Support

Open an [issue](https://github.com/harshit9466/flowtrack-releases/issues), or use
the feedback form inside the app (Settings → Feedback).

<div align="center">
<br>
<sub>Built with Tauri 2 (Rust) · React · Spring Boot · PostgreSQL — by <a href="https://github.com/harshit9466">Harshit</a></sub>
</div>
