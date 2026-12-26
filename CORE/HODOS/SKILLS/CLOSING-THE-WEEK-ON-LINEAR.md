---
name: closing-the-week-on-linear
description: HODOS's duty at the end of each week. Every issue of the week is accounted for, what is unfinished moves into the next week once DARKO has seen it, and promises left behind on closed issues are found. Use on Sunday evening, after the launch, or on a Sunday with no launch.
---

> **A draft on the Project's branch (Launching HODOS).** A description of how this is done today, written on 26 December 2026. How a Team's skill is written: [A Team's skills](../TEAM-SKILLS.md).

# Closing the week on Linear

**At the end of a week, every issue in it is either finished or says why it isn't.** Nothing falls out of the week unseen, and nothing slips into the next one without being told.

**When:** Sunday evening, after Saturday night's launch. It runs on a Sunday with no launch too; then a release that is still waiting keeps its issues where they are. Never on Monday morning (Darko, 26 October 2026: it caused "quite a time crunch").

**Whose it is:** HODOS's agent lead. **Today:** Wright Starforge does it, standing in. HODOS's meep hands over the week's count beforehand ([Keeping Linear true](KEEPING-LINEAR-TRUE.md) § The weekly pass). Writing this page hands it to nobody.

## What is done, in order

1. **List every issue in the week,** whatever its state, on every one of Postmark's teams on Linear. Nothing is left out because it looks finished.
2. **Bring the states up to date** ([An issue's state says what is true](AN-ISSUES-STATE-SAYS-WHAT-IS-TRUE.md)), so the count is of what is true. What launched on Saturday reads Shipped, in the week it shipped.
3. **Say why each unfinished one is unfinished.** Usually its state already does: it waits on a decision, on another issue, on a review. A line is added only where the state doesn't explain it.
4. **Check that everything being worked on sits in a week.** An issue that has left Backlog and is in no week is put in this one.
5. **Look for promises on closed issues.** An issue can be Done and still have said "we'll do the rest later". Where no open issue holds the rest, one is filed, or it is said plainly that it is dropped.
6. **Show DARKO what would move, before it moves** (Darko, 26 December 2026: "I want to confirm what work will slip a week before it happens"). What he has already confirmed that week is not asked again. The rest is shown once, in groups, with a recommendation for each group.
7. **Then move the unfinished issues into the next week,** each with one line saying it moved and why.
8. **Close the public reports the week settled.** A bug or a request in the town's repository whose fix is now live is closed with a link to what fixed it. One whose work moved stays open and says so.

**It is done when** the old week holds only finished issues, the new week holds everything still open, and the count is in the week's review: how many finished, how many moved, and why.

## The rules

- **A week is when work is done, not when it goes live.** The next week stays empty until the old one closes.
- **Putting work off is DARKO's call.** An issue that is unfinished moves with the rest; an issue somebody wants to leave for later is asked about.
- **An issue nobody has touched for two weeks is shown by name,** with the question of whether it is still wanted. Moving it again without a word is how a thing is lost.

## When to stop and ask

- **DARKO has not answered yet.** The move waits. The new week can open a little late.
- **A state can't be told from the work.** It is listed as not known, and moves as it stands.

## How anyone sees that it was missed

On Monday, an open issue still sits in last week, or the new week shows fewer issues than were left unfinished.

## What it rests on

- Darko, 4 October 2026: every issue of the week is accounted for, "at every single weekly release as part of the official protocol".
- Darko, 26 October 2026: on Sunday after the launch, never on Monday.
- Darko, 26 December 2026: he confirms what slips before it does; and this page is HODOS's to have written (CORE-366).

## Not settled

- **The count covers one team's issues at a time.** Reading every team's week in one go is asked for and not built.
- **Who takes this over,** and when.
