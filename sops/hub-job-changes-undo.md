# Fix a Job Detail with Undo
Type: Reference

Every change to a job's details is logged on **Job Changes**: what changed, the old value, the new value, who did it, and when. Any of those changes can be put back with one tick.

> **Do this**
> 1. In **Service Setup**, open **Job Changes**.
> 2. Find the row: search for the job name, or sort by date.
> 3. Check **Old Value** is what you want back.
> 4. Tick **Undo**. The job's field goes back to the old value within seconds, and the undo is logged as its own row.

## What's tracked

Job Name, Job Number, Status, Job Type, Site Address, Commissioning In Scope, Notes, Job Start, Deadline, Job Category, Lead Tech, Assigned Crew, Project Manager, Official Job Name, Contract Type, Customer, Project Coordinator, City, Warranty Start, and Warranty Term.

Changes are tracked from every page, by every person, and by automations. **Changed By** shows a person's name, "Automation", or "Job List Import".

## Before you tick Undo

- **Undo puts back that one field only.** If someone changed three fields, undo three rows.
- **Undo the newest change first.** If a field changed twice, undoing the older row puts back the oldest value and skips the middle one.
- **Undoing a status doesn't undo what the status triggered.** For example, setting a job Active creates its checklist. Undoing the status leaves the checklist in place (it's harmless, and it's reused if the job goes Active again).
- **Rows are kept for 90 days.** Older changes can't be undone here.

For everything Undo can't fix, see [What Undo Can't Undo](sop.html?role=supervisor&file=sops%2Fhub-what-undo-cant-undo.md).

## Find who changed something

**Trace a change**

1. On **Job Changes**, search for the job.
2. Look at the **Field**, **Old Value**, **New Value**, and **Changed By** columns.
3. "Automation" means the Hub did it on purpose (for example Backlog to Active on the job's start date). See [Job Statuses](sop.html?role=supervisor&file=sops%2Fhub-job-statuses.md) for what happens automatically.

