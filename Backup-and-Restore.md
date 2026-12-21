# Backup and Restore

**English** · [Deutsch](Backup-and-Restore-DE)

[Home](Home) · [Quick Start](Quick-Start) · [Inventory](Inventory) · [Script Connection](Script-Connection)

Use **HA List Manager → Backup → Backups** in the administration panel to keep snapshots of HA List Manager's database. Backup management requires a Home Assistant administrator.

The separate **Import old card** tab [copies shopping, To-do or inventory data into new lists](Data-Import). Inventory import can optionally include the old EAN product database. This differs from restoring a snapshot, which replaces the whole database.

**Create, upload and restore are separate actions.** Creating or uploading a backup does not replace the active data. A restore replaces the whole local database only after a separate confirmation.

Screenshots show the English interface with neutral documentation examples. Restore and delete confirmations are shown before confirmation; merely opening these dialogs does not replace or delete data.

> **Before updating to 1.2.0b3**
>
> If you might want to switch back to an earlier version, create a HA List Manager database backup before installing the beta. The beta upgrades the database to schema 25. Keep the pre-update backup to return to the earlier version.

## 1. Understand the overview

![Complete Data backup page showing controls, all saved files, the safety copy and expanded storage locations](images/en/backup-overview.png)

| Control | What happens |
| --- | --- |
| Create backup | Takes a consistent snapshot of the current database and adds it to Saved backups. It does not automatically download it. |
| Upload backup | Opens the file picker, checks the selected database and permanently stores an accepted file in the archive. It does not restore it. |
| Refresh | Reloads the archive overview. It does not delete files or restore data. |
| Download | Downloads the selected stored snapshot, rather than taking a new snapshot of the current database. |
| Restore | Opens the selected backup's summary and replacement confirmation. |
| Delete | Opens a confirmation to permanently remove that archived backup. |

Each record shows its name, origin, storage time and size. Match the **timestamp as well as the name** when choosing a file: several snapshots can have the same display name.

### Four kinds of archived file

| Origin | How it was created |
| --- | --- |
| Created | You used Create backup in this panel. |
| Uploaded | You selected an existing file and it passed validation. |
| Safety copy before restore | HA List Manager saved the active data immediately before replacing it during a restore. Shown with an amber accent. |
| Automatically before data import | HA List Manager saved its database immediately before adding lists through Import old card. |

All four kinds can be **downloaded, restored or deleted**. They remain in the overview after a browser reload or Home Assistant restart. There is **no ten-minute expiry** and no automatic cleanup of these stored files.

A **Backup before data import** preserves the HA List Manager database from before the import. Restoring it replaces the whole database; it is not an undo of one imported list. Its archive record stays available until you delete it.

![Complete English backup record created automatically before data import, including Download, Restore and Delete](images/en/import-backup.png)

These automatic copies are created **before a restore or old-card import**, not on a periodic schedule. Create snapshots yourself when needed, and use Home Assistant's backup system for scheduled system backups.

## 2. What the database snapshot contains

A snapshot contains the integration's stored data at that point in time: products, lists and entries, inventory, groups, category/label assignments, chips/templates, settings and stored histories. It includes stored script connections and notification/provider settings held in this database. Central integration options held separately by Home Assistant, such as Tandoor credentials, product-name defaults and scanner fallback, require a Home Assistant configuration backup. The [entity archive](Entity-History) is included too: tracking settings, raw measurements, corrections and hidden-value markers.

This also includes [Alexa input](Alexa) settings and its record of processed source entries/pending cleanup. It includes the selected mode, active links, pending synchronization, the last 20 imports and each list's free-name capitalization setting. Aliases and outgoing requests—including unresolved send attempts and their duplicate guards—are also retained. The Alexa cloud list itself is not part of this snapshot. An older snapshot can restore an enabled Alexa connection and an older processing record: entries imported after that backup and still present in Alexa can be seen as new again. A database restore does not undo changes in the Alexa cloud list. In linked mode, restored local completion states can also propagate to existing Alexa links; review the restored connection settings before resuming work.

Restoring an older snapshot also restores its **stock levels, completion states, replenishment locks and recorded transfer history**. It does not replay later purchases or bookings to bring that older snapshot up to date. Entity-history edits and hidden/visible states also return to the snapshot's state; restoration replaces the database as a whole, rather than selectively merging measurements.

Keep normal Home Assistant backups too: the integration's `.db` snapshot is not a complete Home Assistant installation backup. For example, a saved script connection points to an HA script; the script itself belongs to Home Assistant configuration.

**Backup files can contain stored credentials.** Keep downloaded copies protected and do not attach a real database to a public issue or wiki page. Validation checks the database's structure and integrity; it does not anonymize its contents.

The [TV Guide](TV-Guide#backups) stores its feed settings, cached listings and favorites in Home Assistant's configuration storage. To include them, choose a Home Assistant backup that includes the configuration.

Link list entries and their check settings are part of the database snapshot. The link sidebar configuration, per-list sidebar visibility, and certificate exceptions are stored by Home Assistant and are included in a Home Assistant configuration backup. See [Link Lists](Link-Lists).

## 3. Create and download a snapshot

1. Open Data backup and choose **Create backup**.
2. Wait for the success message near the controls and the new record under **Saved backups**.
3. Check its timestamp and choose **Download on that record** if you want a copy on your computer or phone.
4. Verify that your browser actually saved the file. A snapshot left only on the same HA storage is not an independent copy if that storage fails.

Creating another backup produces another archived snapshot. Downloading an older record downloads that older state, even if the active lists have changed since then.

### Download feedback and reloading

The download status and **Save download again** link appear near the file whose download you started. That fallback link belongs to the current browser page and disappears when it is reloaded.

**The stored backup is still there.** After reloading, use Download on its record again. Losing a browser download link is different from losing the archived file. File-action feedback stays near the relevant record rather than requiring you to find a message at the bottom of a long page.

## 4. Upload a saved file

1. Choose **Upload backup** and select a HA List Manager database snapshot from your device.
2. Wait for the upload and validation to finish.
3. A valid file appears in Saved backups with origin **Uploaded**. The current database is unchanged.
4. If desired, open Restore on that record to inspect its summary. Cancel if you only wanted to keep the file in the archive.

Accepted extensions are **`.db`, `.sqlite` and `.sqlite3`**, with a maximum size of **512 MiB**. A matching extension alone is insufficient: the file must be a valid, supported HA List Manager database. A Home Assistant `.tar` backup or an unrelated SQLite database is not imported here.

Validation checks database integrity, structure and relationships. **1.2.0b3 uses database schema 25** and upgrades supported older backups when restoring them, preserving existing data and IDs. Inspecting an upload leaves the archived file intact. The schema version is separate from the release number and file extension.

Rejected uploads do not enter the archive and do not replace active data. Once a successful upload is listed, it stays available after refresh or restart; you do not have to restore it within a time limit.

## 5. Restore a selected snapshot

Before proceeding, finish current bookings and other edits. A restore briefly unloads and reloads the integration. Other open cards should be reloaded afterwards.

1. Identify the desired backup by origin, timestamp and size.
2. Choose **Restore** on that record.
3. Review the summary: counts of lists, products, inventory entries and list entries, plus the database version.
4. Read the replacement notice. This restores **all local integration data**, not one list or one product, and does not merge it with the current database.
5. Only if this is the intended result, tick the confirmation checkbox and choose **Restore now**. Otherwise choose Cancel.
6. Wait for completion. Use **Reload view** and reload other open cards. Check your lists, stock and settings before resuming work.

![Complete restore confirmation showing the selected snapshot summary, unchecked replacement consent and disabled Restore now button](images/en/backup-restore.png)

*The checkbox is intentionally unchecked here, so Restore now is disabled. Opening this dialog alone does not replace data. Its counts describe the selected snapshot, not the current installation.*

The saved file is checked again before restoration and stays in the archive afterwards. The archive itself is separate from the active database: restoring an old snapshot does not roll the file overview back to that old date.

### What happens to the state being replaced?

Immediately before replacement, HA List Manager stores an additional **Safety copy before restore**. It contains the state you are about to replace and has its own timestamp and Download, Restore and Delete buttons.

For example:

- At **09:00**, you create snapshot A.
- You make stock changes during the morning.
- At **12:00**, you restore A. A new safety copy B preserves the local state immediately before that restore. The active database returns to A's state.
- If you then restore B, the integration first creates another safety copy of the state being replaced. It then restores B.

This allows returning to a prior local state, but it is not a merge or a per-item undo. Review timestamps before deleting any safety copies.

External services are **not rewound**. Restoring local data does not undo messages or script side effects, nor does it reset Bring!'s cloud list. Check external connections and current remote state after a restore.

### If a restore reports an error

Read the error before retrying. Validation failure occurs before replacement. If replacement or integration startup fails after a safety copy was created, the restore process attempts to recover the preceding state and reload the integration.

Do not assume that an error means a successful restore. Reload the view and check the active data and available safety copy. If recovery itself failed, check Home Assistant's logs and retain your backup files for investigation.

## 6. Delete an archived backup

Use the red **Delete** button on the intended record, then review the confirmation:

![Complete Delete backup confirmation with the red Delete action and Cancel](images/en/backup-delete.png)

Confirming permanently removes **that archived snapshot and its archive metadata**. The active database, other archived snapshots and copies already downloaded to your devices are unchanged. Deleting a backup created before import does not remove imported lists or products. Cancel closes the dialog without deleting anything.

Safety copies are not hidden or exempt: delete them in the same overview when you no longer need them. The archive does not automatically prune old files, so review its storage use occasionally.

## 7. Storage locations, restart and removal

Expand **Storage locations** at the bottom of Data backup to see the actual paths for your installation.

| Location | Typical path on Home Assistant OS |
| --- | --- |
| Active database | `/config/ha_list_manager.db` |
| Archived snapshots and their metadata | `/config/ha_list_manager_backups/` |

Other installation types can use a different configuration-directory path; the panel displays the actual one. The integration creates the archive directory automatically when it first stores a backup. You do not need to create it manually.

The active database and archive survive ordinary HA restarts. Removing the integration does not automatically delete these files; they can remain in the HA configuration directory. Keep a separate downloaded copy before removal or a major installation change.

Use **Create backup** to obtain a standalone, consistent SQLite snapshot. Copying only the active `.db` while it is running can omit committed changes held in its WAL sidecar. You do not need to collect `.db-wal` or `.db-shm` files for a snapshot generated by this panel.

## 8. Relationship to Home Assistant backups

Home Assistant's backup of its configuration includes the configuration directory, where this database and archive live. Ensure your chosen backup includes **Home Assistant settings/configuration**. The integration provides a backup hook to checkpoint its database during an HA backup.

Use **Settings → System → Backups** in Home Assistant for system backup scheduling and backup destinations. Follow the [official Home Assistant backup guide](https://www.home-assistant.io/common-tasks/general/backups/) for the options available to your installation.

| Backup | Restore it with |
| --- | --- |
| HA List Manager `.db` snapshot | This integration's Data backup page. |
| Home Assistant system backup | Home Assistant's own backup/restore workflow. |

An archived snapshot on the HA machine and a downloaded copy serve different purposes. Keep a copy outside that machine as part of your normal backup routine.

**Next:** [Inventory](Inventory) · [To-do Lists](To-do-Lists) · [Shopping Lists](Shopping-Lists) · [Home](Home).
