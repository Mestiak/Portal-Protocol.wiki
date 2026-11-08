# Uploads Feed

The Uploads Feed is the main view — a real-time dashboard for all log activity.

![Uploads Feed](screenshots/upload_feed.png)

## How It Works
- **New logs**: ArcDPS `.evtc` files detected in your watched folder appear automatically.
- **Dragged logs**: Drag and drop `.evtc` or `.zevtc` files anywhere on the app to queue them.
- **Upload Queue**: bottom bar shows queued, active, completed, skipped (deduplicated) uploads.
- **Auto-Upload**: enabled by default.

![Upload Queue](screenshots/upload_queue.png)

## Feed vs History
| Tab | Purpose | Persistence |
|-----|---------|-------------|
| Uploads Feed | Real-time uploads in progress / recently completed | Temporary |
| History | Complete archive | Permanent |

> Deleting from the Feed only removes from this view. The log stays in History.

## Log Card
![Log Card](screenshots/log_card.png)

### Card Header
| Element | Description |
|---------|-------------|
| Boss portrait | Icon for the encounter |
| Boss name | Full encounter name |
| Badges | CM, QP, Failed, LCM, VL Rank |
| HP % | Boss HP remaining |
| Duration | Fight time |
| Players | Squad size |
| Date | Upload date |

![Expanded Log Card](screenshots/log_card_expanded.png)

### Stepper
Queued → Reading → Parsing → Uploading → Resolved (smooth transitions).

![Active Upload](screenshots/active_upload.png)

### Sub-boss HP
Twin Largos (Nikare/Kenut), Conjured Amalgamate (body + arms), etc.

## Favorites & Notes
- **Star button** on each card toggles favorite (persisted).
- **Notes** panel to attach notes to a log.

## Filters
Boss, mode, status, profession, outcome, date/time, search, favorites.

![Filters](screenshots/filters.png)