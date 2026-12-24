# What the Automations Do
Type: Reference

**For paid seats.** Automations are the Hub's background helpers. They create checklists, add holidays, send forecasts, and keep the calendar clean. They all start with **SVC -** and live in the base under **Automations** (top of the screen).

> **The one rule:** leave them on. An automation that's off **skips** everything that happens while it's off, and turning it back on doesn't catch up.
>
> **Something looks broken?** Check the automation's **Run history** before changing anything (steps below).

## Check if an automation is working

**Read the run history**

1. Open the Start-Up Hub base and click **Automations** at the top.
2. Click the automation by name. Its toggle shows **On** or **Off**.
3. Click **Run history**. Each run shows a green check (worked) or a red mark (failed).
4. Click a failed run to see which step failed and the error message, in plain words where possible.

- **Shows "unpublished changes"?** Someone edited it but didn't click **Update**. The old version is still running.
- **Failed once, worked after?** Usually a hiccup. Nothing to do.
- **Failing every time?** Don't edit its steps. Note the error and the time, and contact the Hub owner.

## Turning one off safely

Only turn one off if it's actively causing harm (for example, sending wrong emails). Then:

1. Write down the **date and time** you turned it off.
2. Fix the cause, or contact the Hub owner.
3. Turn it back on.
4. Check whether anything that happened while it was off needs doing by hand. For example, jobs set Active while "Create Checklist" was off won't have a checklist. The daily health check email lists those.

## Every automation, in plain words

**Jobs**

- **Job - Auto Activate:** turns a Backlog or Set Status job Active on its start date, once it has a Job Number, Lead Tech, and PM.
- **Job Active - Create Checklist:** gives every newly Active start-up job its full SOP checklist (once per job).
- **Job Active - Add Job Dates:** adds the job's days to the Coverage Board when it turns Active.
- **Job - 100% to Add Warranty:** moves a job to Add Warranty when every checkpoint is closed.
- **Job - Warranty Status:** moves Add Warranty jobs to Under Warranty once warranty dates are in (or back, if a date is cleared).
- **Daily - Archive Expired Warranties:** archives jobs the morning after their warranty ends.
- **Job List - Receive by Email / Job List - Import:** pick up the emailed job list and add new jobs and PMs.
- **Job - Start Change Tracking / Job - Log Changes / Job Changes - Undo:** keep the Job Changes log and make Undo work.

**Calendar and bookings**

- **Booking - Default Type to Job / Pull From Other Job / Half Day Split:** fill in booking details and split days.
- **Assignment - Sync Label & Color / Link to Job Dates:** keep calendar bars labeled, colored, and counted on the Coverage Board.

**Coverage Board and forecasts**

- **Daily - Add Next Job Date / Job Date Created - Crew & Options / Job Date - Add Techs / Crew Option - Assign Tech / Coverage Board - Fill In Added Booking / New Tech - Add to Coverage Board:** build and fill the Coverage Board.
- **Labor Forecast (Mon & Thu):** emails each supervisor their techs' open days.
- **Labor Forecast - Send Me a Test / New Supervisor - Turn On Forecast Emails / Settings Changed - Confirmation Notice:** forecast email settings.

**Holidays**

- **Holidays - Add to Crew Calendars / Add to New Crew Member / Flag Job Booked on a Holiday / Flag Jobs Already Booked:** put paid holidays on calendars and flag jobs booked on them.

**Crew and tools**

- **New Tech - Setup / Checklist Access Sync / Hourly - Role Keys:** set up new techs, checklist visibility, and the fixed role codes.
- **Tools - Process Return / Stock Check on Checkout / Monday Overdue Email:** track tools in and out.

**Keeping the Hub healthy**

- **Hourly - Maintenance:** removes abandoned blank rows and fixes stuck bookings.
- **Nightly - Cleanup:** removes past Coverage Board dates and log rows older than 90 days.
- **Hourly - Guardrail:** catches deleted fields, renamed protected options, and broken formulas, and emails how to fix them.
- **Daily Health Check:** emails a morning list of data problems (only when it finds some).

**Off on purpose** (not in use yet, or replaced): the weekly tech schedule email, Missing Start Dates digest, Van Stock and Draft Queue steps, and older versions marked as replaced in their descriptions. Leave these off unless the Hub owner says otherwise.

