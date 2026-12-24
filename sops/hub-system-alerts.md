# Got a System Alert Email?
Type: Reference

Two automatic checks watch the Hub and email the people on the **System Alerts** list when something needs fixing. Nothing is changed for you. The email tells you what to do.

> **Do this**
> 1. **Read the first item.** Each one has four parts: **What happened**, **What it affects**, **Fix it now**, and **If you meant to do it**.
> 2. **Follow "Fix it now"** step by step. Most fixes take under two minutes.
> 3. **Wait for the next check.** When everything is fixed, you get a short "all clear" email. An unfixed item is repeated once a day.

## The two kinds of email

| Email | When | What it catches |
|---|---|---|
| **Start-Up Hub Guardrail** "N thing(s) need fixing" | Within an hour of the problem | Deleted tables or fields, renamed or deleted protected dropdown options, and broken formulas: changes to how the Hub is **built**. |
| **Start-Up Hub Health Check** "N thing(s) to look at" | 7:13 AM, only on days it finds something | Data problems: bookings missing a job or type, techs missing a supervisor or union local, active jobs missing a checklist or Coverage Board dates. |

## A field was deleted

The email names the exact field and table, and the **date** it must be restored by.

**Restore it**

1. Open the Start-Up Hub base itself (not an interface).
2. Click the **base history** icon (the clock) next to **Share** at the top-right.
3. Click **Trash**.
4. Find the field named in the email and click **Restore**.

- **Only a Creator can restore fields and tables,** and only for **7 days**. Do it the same day if you can.
- **Formulas that used it come back to life** on their own once it's restored.

## A dropdown option was renamed or deleted

- **Renamed:** rename it back to the exact spelling in the email. That fully fixes it, and no data was lost.
- **Deleted:** add it back with the exact spelling to stop further breakage. Records that had it are blank now. Fix the most important ones by hand, or ask the Hub owner about restoring values.
- **Meant to change it?** The email lists which formulas use the old wording. Those must be updated first. Then tick **Accept Current Setup** (see [Changing the Hub Safely](sop.html?role=supervisor&file=sops%2Fhub-change-safely.md)).

## Who gets these emails

- The list is set by the Hub owner in the base, on the Supervisors table (**zz Gets System Alerts**, with optional start and stop dates).
- Each supervisor can see whether they're on it on **My Email Settings** ("Always on" or "Not included").
- **If nobody is on the list,** every active supervisor gets the emails, so they're never lost.

