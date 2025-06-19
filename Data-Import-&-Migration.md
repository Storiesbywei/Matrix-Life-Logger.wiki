# Data Import & Migration

### 1 · SQLite Importer
```swift
let importer = SQLiteImporter(path: "life_logger.db")
try importer.run()
```
	•	Maps legacy columns to JournalEntry.
	•	Deduplicates by (timestamp + content hash).

2 · Legacy Converter

Transforms JSON / CSV exports into canonical JournalEntry objects.

3 · Bulk Import UI
	•	File-picker in Settings → Import Data
	•	Progress bar + error log
	•	Post-import: spatial preview before commit