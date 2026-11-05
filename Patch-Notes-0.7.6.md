# Portal Protocol — Version 0.7.6

This update hardens the **upload pipeline**: more reliable offline detection, faster parallel Elite Insights parsing, smarter Wingman retries, and better recovery.

---

## ✨ New Features

### 1. Faster, Parallel Uploads
- Different logs now parse with Elite Insights at the same time instead of one-by-one.

### 2. New Badges
- **Retrying in Xs** — shows the countdown while a failed Wingman retry waits for its next attempt.
- **Paused** — shown when uploads are paused and a log is queued.
- A **✕ cancel button** on queued items lets you cancel a pending retry.

### 3. Upload Audit Log
- Every Wingman result (failed / imported / completed) is saved to `upload_audit.jsonl` in your config folder for troubleshooting. Rotates at 10 MB.

### Upload Flow

1. **Log uploaded to dps.report** → returns a link + success/failed flag.
2. **Wingman import** uses the dps.report link when available (kill or wipe).
3. **On Hold** (dps.report down) → no link → app runs local Elite Insights and uploads the JSON+HTML bundle directly to Wingman (raw upload fallback).

### Wingman Badge Statuses
- **Imported** — log was already in Wingman's database (pre-check hit).
- **Verifying…** — re-checking Wingman's database for this log (light blue, spinning).
- **Uploading…** — Elite Insights is running and the bundle is being sent to Wingman.
- **Pending** — upload started; waiting for Wingman to finish processing.
- **Completed** — successfully uploaded and imported into Wingman.
- **Send to Wingman** — upload failed (Wingman unreachable); click to retry.
- **Wingman offline** — Wingman service is down; will retry when it recovers.
- **Retrying in Xs** — shows the countdown while a failed retry waits for its next attempt.
- **Paused** — shown when uploads are paused and a log is queued.

---

## 🔧 Improvements

### Reliability
- **Reliable offline detection:** a service is only marked down after 3 failed health checks in a row — no more false "offline" flaps.
- **Exponential backoff:** failed Wingman retries wait 20s, then 40s, 80s, 160s (max 5 min) instead of retrying every 20s.
- **Queue survives restarts:** the Wingman queue is saved and restored, so pending work isn't lost if you close the app.
- **Broader recovery:** recovery now also scans logs inside sessions and subfolders, and waits for Wingman to be online before sweeping.
- **Safer Elite Insights:** bundled EI is checked at startup; a hung EI run times out after 5 minutes instead of blocking forever.

### UI
- **Pending click re-checks:** clicking a Pending badge now runs a quick Wingman database check (shows the Verifying… badge).

---

## 🐛 Bug Fixes
- Pending badge click now triggers the Verifying re-check instead of a full re-upload.
