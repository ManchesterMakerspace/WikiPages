---
title: Eventbrite records
description: Viewing imported events, orders and attendance in the member portal.
published: true
date: '2026-11-16T00:00:00.000Z'
tags:
  - portal
  - resource-managers
  - eventbrite
editor: markdown
dateCreated: '2026-11-13T07:00:00.000Z'
---

# Eventbrite records

The member-profile **Eventbrite** tab only lists that member's history. Filters narrow
this history. An unlinked order has no linked member, so it belongs in the global
**Orders** browser and does not appear in a member's profile history.

Resource Managers, Board and Admins can open **Eventbrite** from the portal menu. The **Events**, **Orders** and **Attendees** tabs show imported records from organizations permitted by the optional organization allowlist. When no allowlist is configured, all imported organizations appear. Ordinary members cannot view these records.

Search by **Name or email**, or filter by organization, event, provider status and member link. **Previous** and **Next** move between pages. **View details** opens a record; event details include ticket classes and order details include attendees. Use **Retry** if loading fails.

Records show the event and date, provider status, refund or invalidation state, and links to member profiles. A member profile also has an **Eventbrite** tab with that member's orders and attendees. An order can link to several members through its attendees; its buyer alone is not treated as an attendee.

Unpublished events, deleted ticket classes and refunded orders remain in history. Any refund, including a partial refund, marks the order invalid permanently. These flags do not change membership, billing or access privileges.

Historical refund dates come from Eventbrite's refund timestamp or its record
change timestamp. When neither is available, the date remains unknown; the time
of import is not used as a refund date. Refund status and invalidation still apply.

Attendees are matched to members by email, ignoring capitalization and surrounding spaces. Matching also runs after new signup, email changes and restoration of an account. An existing link is preserved when an email changes or is reused; **Email link mismatch** asks staff to investigate. The portal does not automatically move the link to a different profile.

This browser is read-only. Ask an administrator to investigate missing imports or conflicts. Do not share names, emails or order details publicly. See [Troubleshooting](/digital-makerspace/troubleshooting) for signup choices and email mismatch guidance.

## Slack announcements

Public events are announced with current ticket totals. Series reminders group dates,
and order changes refresh saved messages. See [Event announcements](/digital-makerspace/slack/event-announcements).
