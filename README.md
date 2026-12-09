# JustClaim Fundraising Desk

A shared CRM for managing relationships with fundraising partners, built for The Claim Is Just Ltd (trading as JustClaim).

Published as a private Claude Artifact backed by a shared, real-time database, so several team members can work in it side by side. This repository holds the source.

## Pages

1. **Targets** - every partner conversation in flight: name, main contact, relationship, stage, responsible team member, indicative commitment (GBP, EUR or USD), instrument, first/last conversation dates, next steps, target close date, free-text notes and a dated conversation log. Optional convertible note fields: PIK rate, cash interest rate, months to conversion and free-text note terms.
2. **Raise builder** - set a target raise in sterling and the equity offered for it, then toggle individual targets in and out to see which combinations reach it and what each costs in equity. Supports multiple named scenarios, a greedy "fill to target" helper, and a breakdown of the selection by currency.
3. **Timeline** - a Gantt-style bar per target running from first conversation to expected completion, coloured by stage, with the last conversation marked and today shown as a dotted line. Below it, a stage board showing where every conversation currently sits.

## Where the records live

The page writes to the artifact's shared database when it can reach it, and the status in the masthead says which store is in use: "Live · shared" or "This device only". A page that cannot reach the shared database falls back to this browser's local storage, where nothing is visible to anyone else; it now says so in a banner across the top of the Targets page rather than only in the status pill. If records are later found in local storage that are not in the shared database, the page offers to copy them across.

Saving needs more than being able to open the link. A viewer admitted only at view level reads all three pages and can write nothing at all: every add, edit, reorder and delete is refused. The page tests this with one small write as it loads and, if that write is refused, says so in a red banner and shows "Read only" in the masthead instead of letting people type records that cannot be saved.

Two artifacts holding the same page hold two separate databases. Records entered in one never appear in the other; moving them means exporting to CSV from the first and importing into the second.

## Conventions

- **Base currency is sterling.** EUR and USD amounts are stored in their own currency and converted for every total. Rates are point in time and entered by hand in Settings ("units per GBP"), because the published page cannot reach an external rates feed. The Targets and Raise builder pages both carry a rates box showing the values in force and the date they were last updated; that date stamps itself to today when a rate is changed, and can be overridden. The box turns amber once the rates are more than 30 days old.
- **Stages** default to Identified, Contacted, First meeting, Diligence, Term sheet, Committed, Closed, Passed. They are editable in Settings. A stage cannot be deleted while targets still sit in it.
- **Team members** are maintained in Settings and drive the "Responsible" field.
- **Going cold** flags any active conversation with no contact for more than a set number of days (21 by default, editable). Committed, closed and passed targets are not flagged.
- **The summary tiles are additive.** Active targets covers everything still to win, Committed & closed covers the stages flagged as closed, and Pipeline total is the sum of the two. Passed targets are excluded from all three and counted separately.

## Dilution model

The target raise and the equity offered for it price the round: a raise of £6m for 20% implies a post-money of £30m and a pre-money of £24m. Every selected cheque then buys equity against that £24m pre-money, so no share count or cap table is needed.

- An equity cheque of `c` takes `c / (pre-money + total converting money)`.
- A convertible note takes more. Its face value accrues interest to conversion (compounded annually by default, switchable to simple in Settings), and a discount or a valuation cap prices its conversion below the round, so the same cash buys more shares. The conversion price is the lower of the discounted round price and the cap price.
- Caps are held as a **multiple of the implied pre-money**, not as a fixed figure, so a cap is repriced whenever the target raise or the equity offered changes. A cap entered as 1.25x against a pre-money of £24m reads £30m, and becomes £45m if the round is repriced to a £36m pre-money. The note record shows the cash figure in force and whether the cap is binding; the Raise builder reports how many of the selected notes are converting at their cap. Records written with a fixed cash cap still calculate correctly, and are converted to the nearest multiple when next opened.
- Because a cap held this way sits at the same proportion of the round at every valuation, it either binds at all valuations or at none. It behaves as a second discount rather than as a ceiling. A cap that is a negotiated fixed figure in a signed note should be re-entered as the multiple it represents whenever the round is repriced.
- The Raise builder reports three positions: equity given away at face value, equity given away once interest has accrued, and equity given away once the notes convert at their discount or cap. The headline figure turns amber once it exceeds the equity offered.
- The gap between those positions is attributed in percentage points, so the cost of the accrued interest is separated from the cost of the discount or cap and the two sum exactly to the total. Interest is also reported in pounds, and as the percentage by which it increases the equity the notes take.
- Each note record carries the same calculation on its own, against the scenario currently selected on the Raise builder.

Interest is a single rate per note. There is deliberately no split between PIK and cash interest: the model assumes the whole coupon rolls up and converts.

## Data

All records live in the artifact's shared database:

| Path | Contents |
| --- | --- |
| `config/settings` | team, stages, FX rates, cold-conversation threshold |
| `targets/<id>` | one document per fundraising target |
| `scenarios/<id>` | one document per raise scenario (name, target amount, selected target ids) |

Every viewer of the artifact reads and writes the same records; changes appear live in other people's browsers. Export to CSV from the Targets page, and import from CSV in Settings: columns are matched by name, Name or Target is the only required one, and records are added rather than overwritten.

Rows can be ordered by hand. Up and down arrows sit in an Order column at the far left of the Targets table, always available. Using one adopts a manual arrangement, seeded from however the table is sorted at that moment, so nothing jumps; clicking a column heading sorts by that column again, and clicking Order returns to the arrangement. The arrows act on the whole list, so they are disabled while a search or filter is active. The order is stored on the records, so everyone sees the same arrangement.

## Running it outside Claude

`index.html` is a single self-contained file. Opened directly in a browser, with no Claude runtime present, it falls back to that browser's local storage so it still works standalone - but nothing is shared between people in that mode.

## Publishing changes

Edit `index.html`, then republish it to the same artifact URL so the team keeps the same link.

Republishing is not enough on its own. The share link stays pinned to whichever version was current when it was shared, so visitors keep running the old build until the pinned version is updated from the artifact's Share menu on claude.ai. Until that is done the team sees stale behaviour and stale error messages, however many times the page is republished.

## Telling which build someone is running

The masthead carries a build stamp next to the sync indicator. Anybody reporting a problem should read it out first. If it does not match the build last published, that browser is running the pinned version from the Share menu and the behaviour being reported has already been changed.

## The two artifacts

The original artifact (`GU798exBg1XKyezVJUiBM3`) has a share link permanently pinned to an early build, and the pin cannot be moved from this side. It is kept only as the historical copy of the data.

The live artifact is `JNoQhzuhoTAzRkHdepvMrj`, published from `.dist/crm.html`, which is a copy of `index.html` generated before publishing. All 25 targets, the base scenario and the settings were migrated into it. Publish changes to that path to keep the same URL.

Because the pin is set when a link is first shared, the link must be re-shared after any change the team needs to see, or they stay on the build that was current when they first received it.
