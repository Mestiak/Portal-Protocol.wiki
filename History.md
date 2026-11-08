# History

Complete archive of all uploaded logs, paginated (default 25/page). Server-side filtering and pagination.

![History Tab](screenshots/history_tab.png)

## Filters
| Filter | Type |
|--------|------|
| Search | Text (boss name, account) |
| Mode | Normal, CM, LCM, QP |
| Status | Success, Failed, Processing |
| Boss | Distinct boss list |
| Profession | Multi-select |
| Outcome | Multi-select (Kill/Wipe) |
| Favorites | Starred only |
| Date/Time | Custom range |

All filters debounced (150ms search, immediate dropdowns).

![History Filters](screenshots/history_filter.png)

## Log Card & Context Menu
Right-click a card for: Delete, Copy Link, Add to Folder, Notes, VL Rank.

![Context Menu](screenshots/history_context_menu.png)

## Favorites & Notes
- **Star button** toggles favorite (persisted across restarts).
- **Notes** panel — add/remove notes per log.

## Delete
Removes from History with smooth slide animation. Does not affect Uploads Feed/Folders.

## Database
History stored in SQLite (`history.db`), migrated from `history.json` on first launch after update. See [Database Maintenance](Database-Maintenance).