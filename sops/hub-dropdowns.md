# Add or Change Dropdown Options
Type: Reference

**For paid seats.** Dropdowns (single select fields) are things like Status, Job Category, Role, and Union Local.

> **Do this**
> - **Add an option:** open the base, click the field's column header arrow, choose **Edit field**, click **Add option**, type it, and click **Save**. Always safe.
> - **Rename an option:** same steps, then click the option's text and retype it. Every record that has it updates at once. Safe for most dropdowns, **but check the list below first**.
> - **Delete an option:** don't. See why below.

## Can I rename this one?

- **Yes, freely:** Crew > Role, Crew > Level, Jobs > Job Category, Jobs > Contract Type, and any dropdown not listed below.
- **No (keep the exact words):** Jobs > Status, Jobs > Job Type, Assignments > Type, Crew > Team, Crew > Union Local, and every Holidays dropdown. The full list is on [Changing the Hub Safely](sop.html?role=supervisor&file=sops%2Fhub-change-safely.md).
- **Pattern only:** Jobs > Warranty Term. New terms are fine if they follow "number + space + Year" (for example "4 Year").

**Renamed a protected one by accident?** Rename it back to the exact old spelling. That fully fixes it. The system alert email gives the exact spelling.

## Why not delete an option?

When you delete an option, every record that had it goes **blank**, and Airtable doesn't remember which records those were. Adding the option back doesn't refill them.

**Retire an option instead:** rename it with "(old)" at the end, for example "Commissioning Technician (old)", and stop picking it. Records keep their value, and the old name tells people not to use it. (Don't do this to the protected ones.)

## New job category or contract type from the job list

If the monthly job list has a category or contract type the Hub doesn't have, the import leaves that field blank on the new job and says so in its summary.

**Fix it**

1. Add the new option to **Jobs > Job Category** (use the short code, like SERVICE) or **Jobs > Contract Type** (use the exact wording from the list).
2. Open each new job and pick the value.
3. Future imports fill it in automatically.
4. Want it as a Dashboard tab too? See [Change a Page](sop.html?role=supervisor&file=sops%2Fhub-change-pages.md).

## New union local

A local has to be added in **two** places, spelled exactly the same, or its techs get no holidays:

1. Crew > **Union Local**
2. Holidays > **Locals** (and **Off Day Locals** if that local gets the extra days off listed there)

The system alert email warns you if they don't match.

