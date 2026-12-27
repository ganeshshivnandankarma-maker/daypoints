DAYPOINTS - ANDROID INSTALLATION AND UPDATE

This update preserves the existing localStorage key and data structure. Existing tasks and activity records should remain available on the device after the new files are uploaded. Export a backup before updating as a precaution.

FEATURES IN THIS UPDATE
- Undo the latest manually logged activity or relapse for each task.
- Journal with local timestamps, activity quantities, points, abstinence wins and relapses.
- Abstinence wins are recorded at each completed hour. If the app was closed, milestones are backfilled with their actual completion timestamps the next time it opens.
- Daily abstinence scoring restarts at local midnight; the relapse timestamp is retained.
- Journal filters by day and task.
- Existing score charts and yearly overview remain.
- Local export/import backup remains available.

UPDATE STEPS
1. Export a backup from Settings before replacing files.
2. Upload and replace all files in the existing GitHub Pages repository.
3. Commit the changes.
4. Open the hosted site and refresh. If an old version remains, close the installed app/browser tab and reopen it after a short wait; the service worker cache has been versioned.
5. Confirm that your tasks and history remain, then check the Journal tab.

DATA
Data remains on this device and is not uploaded to GitHub. Keep backups regularly, especially before clearing browser data or changing phones.

AI point suggestions are not included in this offline update; they would require a separate secure service and should not expose an API key in the public PWA.
