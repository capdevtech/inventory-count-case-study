# From Two and a Half Days to Under One: Rebuilding a Barcode Inventory Count on Microsoft Dynamics

**Role:** Director of IT, a multi-division wholesale and retail company. I designed and built the application myself.
**When:** About 2015, with improvements after every count until I left in 2021
**Scope:** Requirements, data design, Windows application, role-based permissions, approval workflow, posting to the ERP
**Environment:** Microsoft Dynamics ERP on SQL Server, a C#/.NET Windows Forms app, handheld barcode scanners, counts every six months
**Scale:** Two separate counts: the main merchandise inventory, with up to 15 counters and tens of thousands of items, and a retail store with a handful of counters.

> **Summary:** Twice a year the company counted every item it owned, and every count took two to two and a half days, ended with hundreds of errors, and needed IT to clean up the data by hand in SQL. The old scanning program had no checks at all: a bad scan, a double scan or a lost place meant starting over. I replaced it with an application that checked every scan, kept running totals as people worked, let managers watch progress live, and sent the final numbers to the CFO for approval before anything changed in Dynamics. Upstairs counts dropped to less than a day, the retail store finished before lunch, errors went from hundreds to a couple (some counts had none), and the dollar variance on the main inventory dropped by about 75–80%.

---

## The problem

Every six months we did a full physical inventory of two separate stocks: the main merchandise inventory and a retail store.

- **The old scanning app was a bare-bones Windows program.** A user started a group and scanned items, and that was it. There were no checks and no controls.
- **Errors were everywhere.** Bad scans, duplicate scans, and people who lost track of where they were and had to start a group over. Some errors came from users, and some from the application itself.
- **It took two to two and a half days,** for both stocks, with up to 15 people from merchandising, accounting, and sometimes advertising and sales.
- **IT carried the cleanup.** My staff did the prep work in SQL Server before each count. Afterward, I spent a full day fixing errors and inventory adjustments directly in the database.
- **The numbers didn't match the books.** Every count ended with a sizable dollar variance to write off or adjust, and the retail store's was worse.
- **The retail store spent most of its time searching.** Dynamics said an item should be there, nobody could find it, and the count stalled while people hunted for it.

## What I built

I wrote a new Windows Forms application in **C# and .NET**. I chose Windows Forms on purpose: the people counting were already used to that kind of screen, so there was almost nothing new to learn on count day. It ran with **handheld barcode scanners** and stored its data in **custom tables inside the Dynamics SQL Server database,** next to the inventory it was counting.

### How a count works

```mermaid
flowchart LR
    A["IT admin<br/>initializes the count"] --> B["Snapshot of quantity on hand<br/>copied to a working table"]
    B --> C["Counters scan by group<br/>(one bin or location each)"]
    C --> D["Running totals per group<br/>and per item, over or short"]
    D --> E["Managers watch progress<br/>live and run reports"]
    E --> F["Final variance report<br/>to the CFO"]
    F -->|approved| G["IT posts the inventory<br/>adjustments to Dynamics"]
```

1. **Start clean.** An IT admin initializes the count from inside the app: last count's working tables are cleared, and the current **quantity on hand** from Dynamics is copied into a working table. From that point the count compares against a fixed snapshot, not a moving target.
2. **Count by group.** A counter opens the scanning screen and is given a new **group** for a physical batch, such as one bin or one shelf location. They scan every item in it, then take the next bin and start a new group.
3. **Many people, one total.** Several people can count the same item in different places. If Dynamics says there are 7 of an item, one counter might scan 2 in their bin, a second 4 in theirs and a third 1 in theirs. The working tables keep a running total per item across every group, so the app knows it's 7 of 7, or over, or short, at any moment.
4. **Check as you go.** Every scan is checked before it's saved:
   - **Bad scans** (a misread or damaged barcode) are rejected on the spot, so the counter just scans again.
   - **Item not found** is flagged right away. Usually that meant the item was in the wrong place, such as a retail store item mixed into the main inventory or the other way around, so it could be set aside and counted in the right place.
   - **Duplicate scans** are caught by the counter. The scanning window shows a running total for the group, and when they finish a bin they count the items by hand and compare. If the totals don't match, they fix it before starting the next tray.

   Problems get caught at the bin, not two days later in SQL.
5. **Watch it live.** Managers see counts for each group and each item update as people scan, and can run reports during the count to send people where items are still missing.
6. **Approve, then post.** When the count is done, the app produces the variance report. I sent it to the CFO, and only after he approved it did I post the inventory adjustments into Dynamics, from inside the application.

### The data design (simplified)

```mermaid
erDiagram
    COUNT_SNAPSHOT ||--o{ COUNT_DETAIL : "compared against"
    COUNT_GROUP ||--|{ COUNT_DETAIL : contains
    COUNT_SNAPSHOT {
        string item_number
        int qty_on_hand "copied from Dynamics at start"
        int qty_counted "running total across all groups"
    }
    COUNT_GROUP {
        int group_id
        string counted_by
        string location "bin or shelf"
        datetime started
    }
    COUNT_DETAIL {
        int group_id
        string item_number
        int qty_scanned
    }
```

The main inventory and the retail store used **separate sets of tables with the same design,** so each count could run, be reviewed and be posted on its own.

### Separate permissions for separate jobs

| Role | Who | What they could do |
|---|---|---|
| **User** | Counters from merchandising, accounting, advertising and sales | Scan items into their own groups. Nothing else. |
| **Manager** | Department managers | See counts in real time and run progress and variance reports. |
| **Admin** | IT staff | Initialize the count, fix mistakes **inside the application** instead of in SQL Server, and post approved adjustments to Dynamics. |

Moving corrections into the app mattered as much as anything else. Before, fixing a count meant someone in IT editing the database by hand. After, every correction went through the same screens and rules as everything else.

## Results

| | Before | After |
|---|---|---|
| **Main inventory count** (up to 15 people, tens of thousands of items) | 2 to 2.5 days | **Less than 1 day** |
| **Retail store count** (a handful of people) | 2 to 2.5 days | **Done before lunch** |
| **Errors to clean up afterward** | Hundreds, and a full day of IT time | **A couple, and some counts had none** |
| **Main inventory dollar variance** | Baseline | **Down about 75–80%, and one count came out nearly exact** |
| **Who fixed errors** | IT, by hand in SQL | Admins, inside the app |

The main inventory, with many times more items, consistently came out more accurate than the store. The store's write-offs also went way down, but stayed higher, because of how items were handled day to day. A better count shows you a process problem; it can't fix one on its own.

The retail store's time savings were the biggest. Most of their old time went to hunting for items that Dynamics said should be there. With live running totals, they could see exactly which items were still short and focus on those.

Version 1 took me about three months to build. After every count, I collected what had slowed people down and made improvements before the next one, six months later.

## What I learned

- **Build for the people using it.** I picked Windows Forms because the counters already knew it. The best design doesn't help if people need training the morning of the count.
- **Catch errors where they happen.** Rejecting bad scans, flagging unknown items, and showing a running total for each bin let counters fix mistakes in seconds, before they turned into a cleanup job for IT.
- **Freeze the baseline.** Counting against a snapshot of quantity on hand, rather than live data, made the over/short numbers mean something.
- **Separate duties, especially near the books.** Counters scan, managers watch, IT prepares and posts, and the CFO approves. No one person could change inventory values alone.
- **Software exposes process problems; it doesn't fix them.** The store's remaining variances came from day-to-day handling, which is a management conversation, not a code change.
- **Keep improving.** A twice-a-year process gives you a natural point to collect feedback and make the next count better.

## Skills shown

Business process redesign · Requirements gathering with finance and operations · C# / .NET Windows Forms · SQL Server data design · Microsoft Dynamics ERP integration · Role-based access control · Separation of duties and approval workflow · Barcode hardware · Continuous improvement
