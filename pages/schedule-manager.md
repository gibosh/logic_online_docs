---
page-id: schedule-manager
route: /schedule-manager
title: Schedule Manager
audience: external
status: draft
version: 1.2.46
last-reviewed: 2026-12-14
---

Schedule Manager is where you upload and manage the schedule files for one project. Select a project first, from **[All projects](pages/all-projects.md)** or the Project dropdown at the top of the sidebar, then open **Schedule Manager** in the left-hand navigation.

The breadcrumb at the top reads **All projects / [project name] / Schedule Manager**, and the first two parts take you back to All projects. Your role on the project (for example **Owner**) shows as a badge beside the page title.

You create, rename, archive and file projects into folders on the **[All projects](pages/all-projects.md)** page.

What you can do here depends on your role on the project. See **[Permissions and Access](pages/permissions.md)**. An access button at the top of the page shows who has access: it reads **Manage access** for Owners and Project Admins, and **View access** for everyone else. Buttons you don't have permission for are greyed out. **Viewers** can open and analyse schedules, but can't upload, edit, download or archive them.

## Key concepts

**Schedule**: an uploaded schedule file, which is a snapshot of the project at one point in time. Logic+ compares the schedules in a project to show trends and changes.

## The schedule files table

Each row is one uploaded schedule. The columns, left to right, are a selection checkbox, **Filename**, any [custom fields](#custom-fields) your project has defined, **Data date**, **Exclude** (see [below](#excluding-a-schedule-from-analysis)), **Status**, **Author** (who uploaded it) and **Actions**. Double-click a row to open that schedule in the Schedule Viewer.

**Selecting and archiving multiple schedules.** Tick individual row checkboxes, or tick the header checkbox to select every schedule at once (it shows as partly ticked when only some are selected). Once at least one is selected, an **Archive *N* schedules** button appears above the table (singular for one). Confirm in the dialog that follows (*"This moves the selected schedules to Archived files and removes them from this project"*) to archive them all at once. You can [restore](#archived-files) them later.

## Uploading schedules

Drag a file onto the page, or click **Upload** to browse for one. You can select several files at once, and they upload one after another.

**Quick steps**

![Uploading schedules](images/upload-schedules/upload-schedules.gif ':size=720')

1. Open **Schedule Manager** for the project.

2. Click **Upload** and choose your schedule files. You can select several at once, and they are listed as they are added.

3. Each file shows its status while Logic+ reads it: **Queued**, **Uploading…**, then **Ready**.

**Supported formats:** `.xer` (Primavera P6), `.mpp` (Microsoft Project), `.pp` (Asta Powerproject) and `.xml` (MSPDI). Logic+ checks the file name against these formats and rejects anything else with the message *"Use XER, MPP, Asta PP or MSPDI XML files."*

**Maximum file size:** 100 MB per file.

Logic+ processes each schedule automatically after upload. Files you upload together show **Queued** and then **Uploading…** in turn. While any schedule is still processing, the page checks for updates every few seconds.

If an upload fails, the message says what to do. For example, files over 100 MB are rejected. If the connection drops, check the table before uploading again, because the file may already have arrived.

## Schedule status

| Status shown | Meaning |
|---|---|
| Uploading… | The file is being sent to Logic+ |
| Queued | Uploaded and waiting to be processed (also shown when you upload several files together) |
| Processing… | Being processed. It shows for the whole time, with no progress steps. |
| Ready | Processing is complete and the schedule can be opened |
| Excluded | The schedule has been [excluded from analysis](#excluding-a-schedule-from-analysis) |
| Processing failed | An error occurred. Click the **info** button beside the status to see why. |

### Schedules without a data date

Some files, such as Microsoft Project files saved without a status date, don't contain a data date. These still process and show **Ready**, but the **Data date** column shows a warning: **Not set**. A warning triangle also appears beside **Project** at the top of the sidebar. Hover it to see how many schedules in the project are missing a data date.

You can open an undated schedule in the Schedule Viewer, including its activity history, but analysis needs a data date. The analytics leave undated schedules out, and show a **No data date** notice if none of the project's schedules has one. Delay Analysis and Time-Impact Analysis show the same notice when you select an undated schedule. To fix it, open **Edit schedule** (the pencil icon) and set the **Data date**. See [Editing a schedule](#editing-a-schedule).

### When processing fails

The **info** button beside **Processing failed** (*View import error for [filename]*) explains what went wrong and what to do. The common reasons are:

| Reason | What to do |
|---|---|
| **No project was found in this file** | Export a schedule that contains a project and upload it again |
| **Not a supported schedule format** | Export an XER, MPP, Asta PP or Microsoft Project XML file. Renaming the extension isn't enough. |
| **Duplicate Activity ID**, or **duplicate full WBS code** | The message names the first duplicate and the two items sharing it. Fix them in the source application, then export and upload a corrected file. Retrying the unchanged file will fail, and there may be more duplicates than the one named. Repeated WBS codes in a Primavera P6 XER file don't cause this error. |
| **The schedule could not be read** | Check the file opens in its source application and export a fresh copy. If that fails too, contact support with the filename. |
| **Timed out, or the processing service couldn't be reached** | Click **Retry processing**. You don't need to upload the file again. |
| **Anything else** | Retry processing. If it fails again, contact support with the filename. |

To retry, open the schedule's **Edit schedule** dialog (the pencil icon) and click **Retry processing**. A schedule that still shows **Queued** has **Start processing** there instead.

## Excluding a schedule from analysis

Each schedule row has an **Exclude from analysis** checkbox. Ticking it removes the schedule from every analysis in the project: it drops out of the Schedule Viewer's schedule selectors, can't be picked as a traceback target, and is left out of the Calibrated profile's training data. While it's ticked, the Status column shows **"Excluded"** in place of the normal status.

The switch applies to the whole project, so you can't exclude a schedule from one analytic and keep it in another. Use it for a schedule you want to keep on record but not let influence any analysis, such as a client-rejected upload you still want to open and review on its own.

## Editing a schedule

Click the pencil (**Edit schedule**) in a schedule's row to:

- Rename it. The **Name** field is a display name only. The original uploaded file name still shows alongside it in the file list.
- Set or correct its **Data date**.
- See the **Original data date** Logic+ detected from the file itself. If it couldn't detect one, this reads "Not available in the source file". It may also read that for some older uploads.
- Click **Reset to original** to put the Data date field back to the date in the file, undoing any manual correction. This only updates the field; you still need to click **Save**.
- Fill in any **custom fields** your project has defined (see below).

## Custom fields

Click **Preferences** (top of the page) to define your own fields for this project's schedules, such as a revision label or an internal reference. Each field holds plain text.

- **To add a field:** click **Add field** and type a name. A project can have up to 100 fields.
- **To reorder fields:** use the up and down arrows next to each one.
- **To delete a field:** click its trash icon. If the field existed before this editing session, a confirmation appears first: *"Are you sure you want to delete this field? Deleting "[field name]" will remove its value from all schedules in this project when you save preferences."*
- **Schedule Display:** pick one custom field to show next to the filename wherever schedules are listed in the Gantt chart, for example a revision label beside each file name.

Once you've defined a field, it appears as an extra column in the schedule files table and as an extra field in each schedule's **Edit schedule** dialog, where you set its value for that schedule.

Custom fields are separate from the User Defined Fields (UDFs) inside a P6 or MSP schedule file. UDFs are per-activity fields that appear in the Gantt chart's column picker, and you don't define them here.

## Other actions

Each schedule row has these icon buttons (hover for the name):

- **Open Schedule Viewer** opens the schedule in the viewer, the same as double-clicking the row. It's disabled until the schedule is ready.
- **Edit schedule**: see above.
- **Download** (the download icon) opens a menu. **Download original** downloads the file exactly as it was uploaded. **Convert to Primavera XER** and **Convert to XML** download a converted copy; each conversion is offered only when the file isn't already in that format. Downloading needs the **Edit** role, so Viewers can't download.
- **Archive schedule** takes the schedule out of the project and moves it to **Archived files**. A confirmation dialog appears first ("Archive [name]?"). You can undo archiving: see below.

## Archived files

**Project Admins** see an **Archived files** button at the top of the page. It lists schedules archived from **any project** in your organisation, with each schedule's **Filename**, **Project**, **Data date** and **Actions**. Other users archive schedules here but ask a Project Admin to restore or permanently delete them.

- **To restore a schedule:** click **Restore** on its row. It goes back into its original project.
- **To delete schedules permanently:** tick one or more rows and click **Permanently delete selected (*N*)**. A confirmation appears first: *"This permanently deletes the selected archived schedules and their source files. This cannot be undone."* Unlike archiving, **permanent deletion can't be undone**.

Archiving, restoring and permanently deleting all need the **Edit** role or above on the project, so Viewers can't do any of them. Archiving a whole project or folder works differently: see [Archiving and restoring](pages/all-projects.md#archiving-and-restoring).

## Schedule logs

Project Admins also see a **Schedule logs** button beside the upload controls. It opens a record of schedule actions across the organisation: renames, data-date and custom-field edits, exclusions, archiving, restoring, permanent deletion and preference changes. Uploads aren't logged. The log shows **When**, **Who**, **Action** and **Name**, and **Download TXT** saves it. See also **Logs** on [All projects](pages/all-projects.md#logs).
