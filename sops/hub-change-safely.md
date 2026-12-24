# Changing the Hub Safely
Type: Reference

**For paid seats.** Adding a field, renaming something, or changing a page is usually safe. A few changes quietly break things for everyone. This page tells you which is which.

> **The five rules**
> 1. **Adding is safe. Deleting is not.** Add fields, options, pages, and tabs freely. Never delete a field, table, or dropdown option without checking this page first.
> 2. **Field and table names are safe to change.** Dropdown option names sometimes aren't (see the list below).
> 3. **Fields starting with "zz" are machinery.** Don't edit, rename, or delete them, even if they look useless.
> 4. **Change layouts in draft, then Publish.** Nobody sees a layout change until you publish, so check it first.
> 5. **Got a system alert email after a change?** Follow it. It says exactly how to put things back.

## Safe, careful, or don't

**✅ Safe any time**

- Add a field
- Rename a field or table
- Add a dropdown option
- Rename a Role
- Add, rename, hide, or reorder interface pages
- Add tabs, dropdowns, or sections to a page
- Show or hide fields on a page
- Edit job, crew, or booking data

**⚠️ Careful: read the linked page first**

- [Rename a dropdown option](sop.html?role=supervisor&file=sops%2Fhub-dropdowns.md) other than Role
- [Turn an automation off](sop.html?role=supervisor&file=sops%2Fhub-automations.md)
- Change a formula field
- Edit the Job Checklist in Service Setup (changes future jobs only)
- Change who has access

**🛑 Don't (ask first)**

- Delete a field, table, or dropdown option
- Touch any field starting with "zz"
- Edit an automation's steps or script
- Delete jobs or crew members (retire them instead)
- Restore the base from a snapshot
- Delete an interface

## Words not to change

Automations and formulas look for these dropdown options **by their exact wording**. Renaming one stops something from working. The hourly system check catches it and emails you the fix.

| Where | Keep exactly | If renamed… |
|---|---|---|
| Jobs > Status | Set Status, Active, Add Warranty, Under Warranty, Archived | Checklists, Coverage Board dates, import, warranty, and archiving stop working. |
| Jobs > Job Type | Start-Up Job, Training, Internal | Start-up jobs stop getting checklists and Coverage Board dates. |
| Assignments > Type | Job, Training, Internal, Out, Holiday, Unassigned | Calendar colors and labels break, and bookings stop counting on the Coverage Board. |
| Crew > Team | Start-Up, Service | Techs drop out of the forecast, Coverage Board, and holidays. |
| Crew > Union Local, Holidays > Locals | 38, 159, 342, 343, 393, 447, 467, Non-Union | That local's techs lose their paid holidays. |
| Holidays > Agreement, Rule Type | Every current option | Holidays land on the wrong people or wrong dates. |
| Jobs > Warranty Term | The pattern "number + space + Year" | Warranty End can't be calculated. |

**Safe to rename:** Crew > Role (the Hub uses a fixed code behind the scenes), and any dropdown not in this table.

## Why field names are safe but option names aren't

Every field and table in Airtable has a hidden permanent ID. The Hub's automations and formulas point to that ID, not the name, so you can rename a field and everything follows.

Dropdown options are different. Formulas can only read an option's **wording**. So when a formula checks "is this job Active?", renaming Active to "In Progress" makes the check fail, even though every job kept its value.

## What depends on what

| If you change… | It affects… |
|---|---|
| A job's Status | Checklist creation, Coverage Board dates, dashboard counts, forecast emails, warranty, and archiving |
| A job's Job Number, Lead Tech, PM, or Job Start | Backlog and Set Status jobs turn Active once all three are filled **and** the start date arrives |
| A job's Job Number | The next import adds the old number back as a new job if it's still on the master list |
| A tech's Team, Union Local, or Active | Holidays, calendar colors, Coverage Board, and forecasts |
| A tech's Supervisor | Which forecast email they're in |
| The Job Checklist in Service Setup | Only jobs that turn Active after the change. Existing checklists stay as they are. |
| Holidays | Every matching tech's calendar, about 90 days ahead |
| A Supervisor's email | Where forecasts and system alerts go |

## After a deliberate change: tell the system check

The hourly system check remembers how the Hub is set up. If you deleted or renamed something **on purpose** and followed the safe steps, tell it that this is the new normal so it stops emailing:

**Accept a change**

1. Open the Start-Up Hub base itself (not an interface).
2. Open the **zz Hub Guardrail** table.
3. Tick **Accept Current Setup**. The next hourly check saves the current setup and unticks the box.

