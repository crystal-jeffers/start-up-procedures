# Add This Month's Jobs
Type: Reference

New jobs come from the **NorCal Active Job List**. The Hub adds any job it doesn't have yet. It never changes jobs it already has.

> **Do this**
> 1. **Usually, do nothing.** When the job list arrives by email, the Hub imports it on its own.
> 2. **Got the file some other way?** In **Start-Up Workspace**, open the **Job Tracker** and click **Import Job List**. Drop in the file exactly as you received it (.xlsx or .csv) and submit. (The same button is on **Import History** in Service Setup.)
> 3. **Wait a minute or two,** then check **Import History**. The newest row says what was added.
> 4. **Open the Job Tracker,** set the **Status** dropdown to **Set Status**, and give each new job a real status. See [Job Statuses](sop.html?role=supervisor&file=sops%2Fhub-job-statuses.md).

## What the import does (and doesn't do)

**It does:**

- Add every job number that isn't in the Hub yet, with Status **Set Status** and Job Type **Start-Up Job**.
- Fill in the official job name, category, contract type, customer, project coordinator, city, address, and PM from the list.
- Add any PM who isn't on the **PM Roster** yet.
- Log every added job and PM on **Job Changes**.

**It doesn't:**

- Change a job that's already in the Hub. Keep those details up to date on the Job Tracker yourself.
- Create checklists or Coverage Board dates. Those come when a job turns Active.
- Remove jobs that dropped off the list.

## Read the import summary

Each upload gets a row on **Import History** with:

- **Import Status:** Running, **Done**, or **Failed**.
- **Summary:** how many jobs were on the list, which jobs and PMs were added, and how many were already in the Hub.
- **Notes** about anything left blank, like a job category or contract type the Hub doesn't have as an option yet.

**A note says a category or contract type was left blank?** Add that option to the dropdown (see [Dropdown Options](sop.html?role=supervisor&file=sops%2Fhub-dropdowns.md)), then fill it in on the job by hand.

## The import failed

Open the **Failed** row on Import History. The **Error** field says why in plain words.

| Error says… | Fix |
|---|---|
| Old .xls format | Open it in Excel, choose Save As, pick .xlsx or .csv, and upload again. |
| Could not find a "Job Number" column header | Wrong file. Make sure it's the NorCal Active Job List, not a different report. |
| Missing required column(s) | The list's layout changed. Check that "Job Number" and "Job Name" columns still exist, spelled exactly that way. |
| The new-job Status option… was deleted | Someone deleted the Set Status option. Follow the system alert email to add it back, then upload again. |
| Stopped partway | Some jobs may already be added. Check Job Changes before uploading again. Uploading again never creates duplicates, because jobs already in the Hub are skipped. |

## Fix a PM name that came in wrong

The import matches PMs ignoring capitals, extra spaces, and periods. If the list spells someone differently (for example "Jon Smith" vs "Jonathan Smith"), the import adds them as a new PM.

**Merge a duplicate PM**

1. In **Service Setup**, open **PM Roster**.
2. On the correct PM, add the other spelling to **Also Spelled As**. Future imports will match it.
3. Move any jobs from the duplicate PM to the correct one, then untick **Active** on the duplicate.

