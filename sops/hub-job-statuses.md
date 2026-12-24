# Job Statuses, Start to Finish
Type: Reference

Every job has one **Status**. Most changes happen on their own. You only set a status by hand at three points: when a new job arrives, when work pauses, and when you enter its warranty.

> **What do I need to do?**
> 1. **New job shows Set Status?** Open it and pick **Backlog** (booked, not started) or **Active** (work underway). Add the **Job Start** date if you know it.
> 2. **Job shows Add Warranty?** Open it and fill in **Warranty Start** and **Warranty Term**. The status moves to Under Warranty by itself.
> 3. **Work paused?** Set **On Hold**. Set it back to Active when work restarts.
>
> Everything else happens automatically.

## Every status, in order

| Status | What it means | How it gets here | What happens next |
|---|---|---|---|
| **Set Status** | Nobody has looked at it yet. A Status needs to be added. | Added by the monthly job-list import | You pick Backlog, Active, On Hold, etc. |
| **Backlog** | Booked, not started. | You set it | Turns Active **by itself** on its start date, once it also has a Job Number, a Lead Tech, and a PM. Set it Active sooner by hand any time. |
| **Active** | Work is underway. | You set it, OR automatically on the start date (see Backlog). | Gets its full SOP checklist and Coverage Board dates right away. |
| **On Hold** | Paused (owner hold, waiting on equipment, etc.). | You set it | Drops off the Coverage Board overnight. Set Status to Active to resume. The checklist stays. |
| **Add Warranty** | Every checkpoint is closed (100%). Warranty dates are needed. | Automatic at 100% | You enter Warranty Start and Warranty Term. |
| **Under Warranty** | Job is done and under warranty. | Automatic once both warranty fields are filled | Archives itself the day after **Warranty End**. |
| **Archived** | Finished, warranty over. Kept for the record. | Automatic | Nothing. You can still open it, and you can [restore it](sop.html?role=supervisor&file=sops%2Fhub-restore-archived-job.md) any time. |

## Warranty: the details

- **Warranty End** is calculated for you, to the exact anniversary: 1/15/2026 + 1 Year = 1/15/2027.
- **The job archives the next morning** after Warranty End.
- **Warranty dates already in the past?** The job goes straight to Archived as soon as you enter them.
- **Cleared a warranty date by mistake?** The job drops back to **Add Warranty** until both fields are filled again.
- **No warranty on this job?** Set the status to **Archived** by hand.
- **Need a new term length** (like 4 Year)? Add it to the Warranty Term dropdown with the same spelling pattern: a number, a space, then "Year". See [Dropdown Options](sop.html?role=supervisor&file=sops%2Fhub-dropdowns.md).

## Things that surprise people

- **A Backlog job turned Active on its own.** Its start date arrived and it has a Job Number, a Lead Tech, and a PM. That's on purpose. If the start slipped, change Job Start to the new date and set it back to Backlog.
- **A job has a number but isn't Active yet.** Its start date hasn't come. It switches on its own that day. Need it Active sooner? Set it by hand.
- **No start date yet?** It won't switch on its own. Set it Active by hand when work begins (and add the Job Start date).
- **Unticking a checkpoint doesn't reopen a finished job.** If a job really reopens, set its status back to Active by hand.
- **Setting a job back to Active doesn't create a second checklist.** It reuses the one it has.
- **Training and Internal jobs** never get a checklist or Coverage Board dates, whatever their status.

## Don't rename these statuses

The Hub's automations look for these exact words: **Set Status, Active, Add Warranty, Under Warranty, Archived**. Renaming one is caught within the hour by the system alert email, which explains how to put it back. If you truly need different wording, follow [Dropdown Options](sop.html?role=supervisor&file=sops%2Fhub-dropdowns.md) first.

