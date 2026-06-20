# 30-Second Demo GIF — Shot Script

> Goal: a recruiter watches one 30s loop and *immediately* understands the system:
> a visitor submits a lead → AI replies instantly → it lands scored in the CRM dashboard.
> Output: `assets/demo.gif` (README has the slot wired already).

---

## Before you record (setup)

1. **Two browser tabs**, both already open so there's no loading dead-air:
   - Tab 1 — Form: https://karl22puday-eng.github.io/ai-lead-qualification-system/
   - Tab 2 — Dashboard: https://karl22puday-eng.github.io/ai-lead-qualification-system/dashboard.html
2. **Hard-refresh both** (Ctrl+F5) so the form is in its blank state and the dashboard is current.
3. **Telegram** visible somewhere if you want the hot-lead ping in frame (optional but a nice flex — pre-open the @myleadqualbot chat in a small window).
4. **Zoom the browser to ~110–125%** so text is legible in a small GIF.
5. Have **Telegram on** to capture the 🔥 alert if you go for the bonus shot.

> ⚠️ This submit creates a **real** lead row. Use the sample below (it's a throwaway
> demo identity), and delete it afterward — see "Cleanup" at the bottom.

---

## The sample lead (engineered to score 100 / HOT)

Type these into the form. Big budget + ASAP + an on-niche project = max score, and
the RAG reply will cite Xenogliph's real services/pricing.

| Field | Value |
|---|---|
| **Full name** | `Jordan Blake` |
| **Email** | `jordan.blake@northgate-retail.com` |
| **Phone** | `+1 415 555 0148` |
| **Budget** | `$18k+` |
| **Urgency** | `ASAP` |
| **Message** | `We need to automate our lead intake into the CRM and add an AI assistant over our internal docs. Ready to start this week — budget approved.` |

Expected result: friendly AI reply grounded in Xenogliph services, and the row appears
on the dashboard as **100 / hot**.

---

## Shot list (≈30 seconds)

| # | Time | Shot | Action |
|---|---|---|---|
| 1 | 0–3s | **Form, blank** | Start on the clean Xenogliph form. Let it sit ~1s so it reads as the landing page. |
| 2 | 3–11s | **Fill the form** | Type the fields *briskly* (don't hunt-and-peck — pre-practice once). Budget=$18k+, Urgency=ASAP. |
| 3 | 11–13s | **Click "Send it"** | Show the button loading state. |
| 4 | 13–18s | **AI reply appears** | Pause here — let the grounded reply render fully and stay readable ~3s. This is the "wow." |
| 5 | 18–20s | *(bonus)* **Telegram 🔥** | Quick cut to the Telegram hot-lead ping landing. Skip if it complicates the recording. |
| 6 | 20–22s | **Switch to dashboard tab** | Ctrl+Tab / click tab 2. |
| 7 | 22–30s | **Dashboard shows the lead** | Jordan Blake at **100 / hot** at the top, score bar full. Let the stat cards (total/hot/warm/cold) be visible. Hold to the end. |

Keep total ≤ 30s. If tight, cut shot 5 (Telegram) — the form→reply→dashboard arc is the core story.

---

## Recording tips (ScreenToGif — free, Windows)

- **Tool:** [ScreenToGif](https://www.screentogif.com/) — record a screen region, then trim/edit frame-by-frame.
- **Capture region:** frame just the browser content area (crop out the OS taskbar/URL bar clutter; the URL bar showing the live `github.io` domain *is* a nice credibility cue, your call).
- **Frame rate:** 15 fps is plenty for UI and keeps the file small.
- **Trim dead air:** in the editor, delete idle frames between typing bursts so it feels snappy.
- **File size:** aim **< 5 MB** so it renders inline on GitHub. If over, drop fps to 10, reduce the captured region, or use ScreenToGif's "Reduce frame count" / color quantization.
- **Loop:** GIFs loop by default — make the first and last frames calm (form blank → dashboard) so the loop isn't jarring.
- **Save to:** `assets/demo.gif` in this repo.

---

## After recording

1. Save the GIF to `c:\Users\karlp\projects\ai-lead-qualification-system\assets\demo.gif`.
2. Uncomment the demo image slot in `README.md`.
3. Commit + push:
   ```powershell
   git add assets/demo.gif README.md
   git commit -m "Add demo GIF"
   git push
   ```

## Cleanup (remove the demo lead row)

Delete the throwaway lead from Supabase so the dashboard stays clean (SQL editor):

```sql
delete from leads where email = 'jordan.blake@northgate-retail.com';
```
