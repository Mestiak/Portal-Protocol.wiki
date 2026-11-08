# Database Maintenance

SQLite maintenance for `history.db`:
- **Optimize DB** — VACUUM (compacts after bulk deletes)
- **Rebuild Index** — REINDEX (rebuilds search indexes)
- **Check Integrity** — PRAGMA integrity_check
- **Backup DB** — timestamped copy to `history_backups/` (keeps 7)

![Storage & Cache](screenshots/settings_storage.png)