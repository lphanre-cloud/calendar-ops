# Calendar Ops

**Running my personal calendar like an operations system.**

My schedule, bills and appointments were spread across three calendars with no single view of the day. I treated it like an ops problem: I moved everything into one system, sorted it into color-coded categories, and designed a live iPhone widget to run my day, testing and fixing it with daily use.

## The problem

- Three separate Apple calendars (Personal, Work, Bills)
- Duplicate events and default work blocks I didn't need
- Bills, paydays and appointments competing for attention
- No quick way to see what today actually looks like

## Goals

- One calendar of record
- See what today looks like at a glance
- Bills and money dates easy to spot
- Low upkeep: one tap to act or open the details

## Approach

1. **Inventory:** exported each calendar and reviewed what was there.
2. **Moving:** moved upcoming events into Google Calendar, dropped old and default events, and kept paydays with their notes.
3. **Categories:** grouped about 170 events and repeating series into color groups.
4. **Interface:** designed a Home Screen widget for small, medium, large and extra large sizes, each with its own layout.
5. **Testing:** used it every day and fixed what got in the way.

## Color system

| Color | Category |
| --- | --- |
| Blue | Bills and payments |
| Green | Paydays, savings moves, work |
| Pink | Self-care, appointments, travel, errands, birthdays |
| Purple | Social plans and anniversaries |
| Yellow | Pet care |
| Grey | Pet-sitting jobs |

The widget uses the same colors, softened to fit its sage design, so the calendar and the widget read as one system.

## Widget features

- Week strip with arrows and a back-to-today button
- Event rows that open the event in Google Calendar
- Done button with a second tap to confirm
- "End of list" marker so paging never feels endless
- Notes shown under events
- Full-width "Open Google Calendar" button that opens the day you're viewing

## What I tested and changed

| What I noticed | What I changed |
| --- | --- |
| "Again" after the first Done tap was confusing | Renamed it to "Confirm" |
| Week arrows jumped to the wrong day | Each week now starts on its Sunday |
| The last page repeated events | Added an end-of-list row |
| Events past a certain date were missing | Raised the event limit |
| Tapping blank space opened the wrong app | Added a full-width button that opens Google Calendar on the day you're viewing |

## Results

- 3 calendars merged into 1
- About 170 events and series sorted into categories
- Seeing my day takes seconds instead of opening and scrolling an app

## What I'd do next

- Limit Done to to-dos only, so appointments and bills can't be deleted by accident
- Add a "bills due this week" count

## Demo

![Sage Week widget with sample events, showing the Done and Confirm buttons](assets/2026-12-20-sage-week-demo.png)

*Sample events only, not my real calendar.*

🎬 A short walkthrough video is coming in January 2027, also using a demo calendar.

## Privacy

This repo is public, so real bill amounts, account details, appointment names and other people's names and birthdays are left out on purpose. All screenshots use sample data.

## Earlier project

My first project in this repo, **Move Smart** (an AI playbook tested on a real move), is kept in [`archive/move-smart`](archive/move-smart/).

## About

Built by Linh Phan, using Claude (AI) to help with the build. Questions and feedback are welcome.
