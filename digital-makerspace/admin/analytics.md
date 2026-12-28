---
title: Analytics
description: >-
  For admins and board members: the Analytics page shows membership, volunteer
  and door activity charts.
published: true
date: '2026-10-23T14:00:00.000Z'
tags:
  - portal
  - admin
  - board
  - analytics
editor: markdown
dateCreated: '2026-10-23T14:00:00.000Z'
---

# Analytics

Analytics shows how the makerspace is doing: members joining and leaving, volunteer activity, and how many people use the space. Open **Analytics** from the portal menu. Only admins and board members see it. The page only shows information. Nothing you do here changes any record.

## The numbers at the top

Across the top are six counts: **Active Members**, **New This Month**, **Lost This Month**, **Subscribed**, **Past Due** and **Refunds Pending**. The page describes them as covering a rolling 30 day window. Below them are three tabs.

## Membership

- Choose a **Year**, or **All time**.
- **New vs. Lost Members per Month** compares new members with lost ones. A member counts as lost only after their membership has actually expired without renewing, never for an expiration date that is still in the future.
- **Activated Member Count Over Time** shows members who have an unexpired membership and an activated fob, month by month. It is built from a daily snapshot, so a range from before the snapshots began can be empty.

## Active Fobs

Admins and board members can open **Active Fobs** to see fobs with activeMember or nonMember validity that have yet to expire. Each fob counts once.

**Active fobs by reason** shows what set the current expiration. Select a bar or its label to open Members filtered to that reason, including estimated matches. Use Back to return to the chart. A household member shares the primary member’s reason when the dates come from the same household term. A separate extension has its own reason. Bars identify estimates from older records. **Manual change, reason unknown** means a staff edit set the date without a recorded reason. **Unrecorded** means the available records could not establish a reason.

For paid memberships, **Subscription** covers recurring subscription payments. **Braintree non-recurring pre-paid** covers one-time online payments, including members who pay for one month at a time. **Cash/check** covers payments staff record as received offline. These payments set the reason automatically. Choose **Manual renewal** only when adding time outside the invoice process.

**Active fobs by expiration date** shows daily totals in Manchester local time. Hover over a point for the two validity counts. A dashed break skips at least 30 consecutive days without expirations. Select a point or open **View expiration data** and follow a date link to see the matching members.

## Volunteer

The year filter and monthly groups use UTC. An entry at midnight UTC on January 1 belongs to the new year, even if it is still December 31 in New Hampshire. **Pending** counts remain global rather than being limited to the selected year.

Choose a **Year** or **All time**. You see how many volunteer entries and how many points were issued, and how many are still **Pending**, then charts of points issued per month, tasks completed per month, and **Top Volunteers**. The chart labels still say "credits". Read it as volunteer points. Top Volunteers shows member names, so share screenshots carefully.

## Space Usage

Counts how many different members came through the door, from door access card scans. A member counts once per day however many times they come in. Choose **Monthly**, **Daily** or **Rolling 30 Days**, and for monthly and daily views pick the year and month. The chart notes the peak number of members in a single day or month, and says how far back the data goes.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| A chart is empty | There may be no data for that range. For the member count, the daily snapshot must have run. Try **All time**. |
| Numbers differ from the member list | Analytics counts lost members only after expiry, and counts fobs that are activated. |
| You cannot see Analytics | It is only for admins and board members. |

*Last reviewed: October 2026*
