DAYPOINTS - ABSTINENCE PENALTIES AND TODO BOARD UPDATE

IMPORTANT BEFORE UPDATING
1. Open Settings and choose Export full backup. Keep the JSON file somewhere safe.
2. Extract this ZIP and replace the five files in the root of your existing GitHub Pages repository.
3. Commit the changes. Then open the hosted app; the service-worker cache version has been updated.

NEW FEATURES
- Abstinence is now penalty-only: no timer and no hourly reward collection. Each Relapse action records a timestamp in the Journal and immediately deducts the configured points from that day's score.
- Configure the relapse penalty when creating or editing an abstinence task. The task's points value now means points deducted per relapse.
- TODO board: use the + TODO control beside a regular habit/workout task to add it to the board. Duplicate entries are prevented.
- Complete a TODO item to log the task normally, award its points, remove it from TODO and record it in the Journal. Workout completion still asks for repetitions.
- Remove a TODO item to discard the intention without awarding points or creating a Journal completion. The underlying task remains.
- Completing a task from the Today screen also removes it from TODO.
- Existing historical journal entries and scores are preserved. Previously recorded hourly abstinence wins remain as historical entries; no new hourly wins are generated.

PREVIOUSLY INCLUDED FEATURES RETAINED
- One-off category activities: log an exact activity and manually assigned points directly to the Journal without creating a recurring task.
- Score History line chart with Daily and Cumulative modes.
- Separate data and configuration snapshots for LLM analysis.
- Configuration proposal import with individual review and approval.
- Full backup export/import and offline PWA support.

DATA SAFETY
DayPoints uses the existing LocalStorage key and keeps existing journal events and scores. Still export a full backup before replacing files. Data is local to each browser/device; GitHub Pages does not sync your records.

LLM CONFIGURATION WORKFLOW
The configuration snapshot continues to represent abstinence task points as the configured relapse penalty. Keep the existing configuration format and task IDs when asking an LLM for proposed changes. Import proposals through Settings -> Review proposed changes and approve only the changes you want.
