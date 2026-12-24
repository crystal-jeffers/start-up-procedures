# Add a Field and Show It on a Page
Type: Reference

**For paid seats.** A field is a column of information, like "Permit Number" on a job. Adding one takes two parts: **create the field** in the base, then **show it** on the pages where people need it.

> **Do this**
> 1. **Create it:** open the Start-Up Hub base (not an interface), go to the right table, click **+** at the far right of the column headers, name it, pick a type, and click **Create field**.
> 2. **Show it:** open the interface, click **Edit** (top-right), click the list or record detail where it belongs, and add the field in the panel on the right.
> 3. **Publish:** click **Publish** (top-right). Now everyone sees it.

## Step 1: create the field (MOP)

**Before you start:** decide which table it belongs in. Ask "what is this a fact about?" A permit number is about a job (Jobs table). A truck plate is about a tech (Crew table). A start time is about a booking (Assignments table).

**Create**

1. Open **airtable.com**, then the **Start-Up Hub** base. Click **Data** at the top if you land on an interface.
2. Click the table's tab (for example **Jobs**).
3. Scroll right to the last column header and click **+**.
4. Type a clear name people will understand. Don't start it with "zz" (that's reserved for machinery).
5. Pick the type (see the table below), then click **Create field**.

| You want… | Pick this type |
|---|---|
| A few words (a permit number, a name) | Single line text |
| Notes or a paragraph | Long text |
| A date | Date |
| Yes / no | Checkbox |
| One choice from a fixed list | Single select (see [Dropdown Options](sop.html?role=supervisor&file=sops%2Fhub-dropdowns.md)) |
| A count or amount | Number or Currency |
| A person who uses Airtable | User |
| A link to a job, tech, or PM already in the Hub | Link to another record (ask the Hub owner first: links add a field on the other table too) |

**Check:** the new column shows up at the right end of the table, empty. Nothing else changed.

**Rollback:** made it in the wrong table or with the wrong type? Right after creating it, click the column header's arrow and choose **Delete field**. A brand-new empty field is the one kind of field that's safe to delete.

## Step 2: show it on a page

Most pages show **two** places a field can appear: the **list** (one row per record) and the **detail page** (what opens when you click a row). Add it to whichever people need, often both.

**Add it to a list**

1. Open the interface page (for example **Job Tracker**) and click **Edit** at the top-right.
2. Click the list itself. A settings panel opens on the right.
3. Find the **Fields** section and switch on your new field. Drag it to where you want it in the order.

**Add it to the detail page**

1. Still in Edit, click any row to open its detail page.
2. Click **+** (or **Add element**) where you want the field, and pick it.
3. Decide if people can change it: in the right panel, set it to **Editable** or **Read only**.

- **One detail page, many lists:** the Job Tracker and Dashboard open the same job detail page. Add a field there once and it shows everywhere jobs open.
- **Techs' pages** (My Schedule) are separate. Add it there too if techs need it.

## Step 3: publish and check

**Publish**

1. Click **Publish** at the top-right of the interface.
2. Click **Exit** (or the X) to leave Edit, and open the page as everyone else sees it.
3. Open one record and type a test value to make sure it saves. Delete the test value.

**Publishing publishes every unpublished change in that interface,** including anyone else's drafts. If you see changes you didn't make, ask before publishing.

## Organizing fields into sections (subfolders)

Airtable doesn't have folders, but you can group fields on a detail page so they're easy to find.

- **On a detail page:** in Edit, add a **section** (sometimes called a group), give it a title like "Permits", and drag fields into it.
- **On a list:** use the page's **tabs** or **dropdowns** to split records into groups. See [Change a Page or the Left Menu](sop.html?role=supervisor&file=sops%2Fhub-change-pages.md).
- **A whole new kind of thing to track** (not just a field)? That's a new table, and it should be planned with the Hub owner so it connects correctly.

