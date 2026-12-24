# What Undo Can't Undo
Type: Reference

Most mistakes in the Start-Up Hub can be fixed in under a minute. A few can't. This page tells you which is which, and what to do first.

> **Made a mistake just now? Do these in order.**
> 1. **Stop.** Don't try a second fix on top of the first one.
> 2. **Press Ctrl + Z** (Cmd + Z on a Mac) if you're still on the same page. It reverses your last few edits.
> 3. **Job detail changed?** Open **Service Setup > Job Changes**, find the row, and tick **Undo**.
> 4. **Still broken, or it's in the red table below?** Message the Hub owner before changing anything else. Say what you changed, where, and about what time.

## What Undo CAN fix

The **Undo** box on the **Job Changes** page puts back one job detail exactly as it was. It works for these fields on any job:

Job Name, Job Number, Status, Job Type, Site Address, Commissioning In Scope, Notes, Job Start, Deadline, Job Category, Lead Tech, Assigned Crew, Project Manager, Official Job Name, Contract Type, Customer, Project Coordinator, City, Warranty Start, and Warranty Term.

- **Who changed it** and **when** are on every row, so you can see what happened before you undo it.
- **Rows are kept for 90 days.** After that, the history is gone.

## What Undo CAN'T fix (and what to do instead)

| If you… | What happens | What to do |
|---|---|---|
| Changed a job more than 90 days ago | The history row was deleted on day 91. | Fix the field by hand on the Job Tracker. |
| Ticked or unticked a checklist item | Checklists aren't tracked on Job Changes. | Tick it back by hand on **Job Checklists**. |
| Moved, deleted, or edited a booking on the calendar | Bookings aren't tracked on Job Changes. | Ctrl + Z right away. Otherwise re-book it by hand. |
| Changed a crew member, holiday, tool, or email setting | Only job details are tracked. | Ctrl + Z right away. Otherwise change it back by hand. |
| Set a job to **Active** by mistake | Undo puts the status back, but the checklist and Coverage Board dates it created stay. The dates clear overnight. The checklist stays on the job. | Undo the status. Leave the checklist alone: it's harmless and is reused if the job goes Active later. |
| Did anything that sent an email | Emails can't be unsent. | Send a short correction to whoever got it. |
| Want to undo a status that was changed before a dropdown option was renamed | Undo may look for the old name, which no longer exists, and fail. | Set the status by hand. |

## 🛑 Permanent changes: ask before you do these

These can't be reversed by you, by Undo, or (sometimes) at all. If you think one of these needs doing, read [Changing the System Safely](sop.html?role=supervisor&file=sops%2Fhub-change-safely.md) first, or ask the Hub owner.

| Change | Why it's permanent | If it already happened |
|---|---|---|
| **Deleting a job, crew member, or other record** | Its links to bookings, checklists, and history break. | Ctrl + Z immediately. If you've left the page, tell the Hub owner today. |
| **Deleting a dropdown option** (for example a Status or Role) | Every record that had it goes blank. Airtable doesn't remember which records those were. | Tell the Hub owner today. Don't re-add the option yourself: that won't refill the blanks. |
| **Deleting a field (column)** | Its data disappears from every record, and anything that used it stops working. | Tell the Hub owner right away. Deleted fields can be restored from Airtable's trash for a short time only. |
| **Renaming a protected dropdown option** (Active, Archived, Set Status, Add Warranty, Under Warranty, Superintendent, Service Manager) | Automations look for these exact words and quietly stop working. | Rename it back to the exact spelling. That fully fixes it. |
| **Turning off an automation** | Anything that happens while it's off is skipped for good. Turning it back on doesn't catch up. | Turn it back on, then ask the Hub owner to check what was missed. |
| **Restoring the base from a snapshot** | It creates a separate copy. Links, logins, and automations don't come with it. | Hub owner only, last resort. |

## Why some things can't be undone

- **Job Changes only watches job details.** Watching every table would slow the Hub down and fill it with noise, so it tracks the fields people actually need back.
- **Automations act on what they see, once.** When a job goes Active, the checklist is created right then. Undoing the status changes the status, not what already happened because of it.
- **Deleting is different from changing.** A changed value still has a record to go back to. A deleted record or option has nothing to go back to.

