DAYPOINTS - UPDATE AND LLM CONFIGURATION WORKFLOW

IMPORTANT BEFORE UPDATING
1. Open Settings and choose Export full backup. Keep the JSON file somewhere safe.
2. Replace the files in the existing GitHub Pages repository with all files in this ZIP.
3. Commit the changes, then reopen the hosted app. The service-worker cache version has been updated.

NEW FEATURES
- One-off category activities: create broad categories such as Finance, then log a specific activity and its points directly to the Journal. These are journal entries, not recurring tasks.
- Score History uses a line chart with Daily and Cumulative modes and retains the month selector.
- Collect beside Relapse awards completed abstinence hours without double-counting; timestamps drive the calculation.
- Separate Data Snapshot and App Configuration exports for LLM review.
- Configuration import creates a review screen with individually selectable changes. Nothing is applied until you approve it.
- Configuration changes can add, rename, edit, or archive tasks/categories and change the daily target. Archiving preserves all historical journal records. Task type changes are blocked when that task has history.
- Historical events, scores and abstinence records are never modified by configuration import.

USING AN LLM TO REVIEW YOUR SETUP
1. Settings -> Export data snapshot. This contains timestamped event records and daily score totals, not your editable app setup. Treat it as personal data.
2. Settings -> Export configuration. This contains task/category definitions and the daily target, not your journal history.
3. Share both files with your LLM and ask it to analyse activity patterns and suggest configuration changes. Ask it to return a complete edited configuration JSON, preserving IDs for existing items and preserving all fields. For a new task/category, it must generate a unique ID using only letters, numbers, underscores or hyphens. To archive something, set archived:true; do not delete historical records. Omitted items are left unchanged.
4. In DayPoints, Settings -> Review proposed changes, select the edited configuration JSON. Review each change and approve only the ones you want.
5. Export a full backup before applying a batch of changes.

CONFIGURATION FORMAT
The configuration file must retain format="daypoints-configuration", version=1, and contain tasks[], categories[], and target. Existing IDs must not be changed. Omitted existing items are left untouched; set archived:true to archive an item. Do not edit data snapshots and import them as configuration.

DATA AND PRIVACY
DayPoints stores data in browser LocalStorage on each device. It does not sync between devices or upload data to GitHub. A phone and laptop have separate data. Clearing browser/site data can erase records. The data snapshot includes personal activity timestamps; only share it with an LLM/service you trust.

RESTORE
Settings -> Import full backup replaces current local DayPoints data. It is separate from the configuration review workflow.

SUGGESTED LLM INSTRUCTION
"Analyse my DayPoints data snapshot and configuration. Identify patterns and suggest practical changes to task frequency, task names, point values, categories and daily target. Do not alter historical events or scores. Return a complete daypoints-configuration JSON object (format and version unchanged), preserving all existing IDs and fields. Include every existing task/category. For additions, create unique IDs using only letters, numbers, underscores or hyphens. To archive an item, set archived:true. Do not omit existing items. Explain each recommendation separately so I can review it in DayPoints."
