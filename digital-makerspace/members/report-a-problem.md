---
title: Report a Problem (Fix Tickets)
description: How to report something broken, damaged, missing or worth donating, follow what happens to your report, and use /fix in Slack.
published: true
date: 2026-10-21T21:00:00.000Z
tags: portal, fix-tickets, repairs, members, slack
editor: markdown
dateCreated: 2026-10-21T21:00:00.000Z
---

# Report a Problem (Fix Tickets)

If something in the makerspace is broken, damaged or missing, or you want to offer a donation, tell us with a **fix ticket**. The right people are told, and you can follow what happens to it. You can report from the member portal, or with **/fix** in Slack.

## Report a problem in the portal

Keep identifying details out of the title and description if you want to remain anonymous. The **Open Tickets** canvas in Slack can show both to everyone in the ticket channel, even for a private report. It leaves out submitter details.

1. Sign in and choose **Fix Tickets** from the portal menu.
2. Choose **Report a problem**.
3. Fill in the form:

| Field | What to enter |
| --- | --- |
| **Title** (required) | A short name for the problem. Use letters, numbers, spaces and . , _ ( ) / - only. |
| **Description** (required) | What is wrong, and anything that helps someone find or fix it. |
| **Choose photos** (optional) | Add up to three still JPEG or PNG images, each at most 10 MiB and 25 megapixels. Check the previews. Use the numbered button, such as **Remove photo 1**, to leave out a picture. You still need a description. |
| **Issue type** | **Damaged**, **Broken**, **Missing**, **Donation offer** or **Other**. |
| **Show my identity** | Leave unticked to stay private. See below. |
| **Shop** and **Tool** (optional) | Where the problem is. If the tool is not in the list, type its name in **Uncatalogued tool name**. |
| **Priority** | 1 is the highest, 10 the lowest. You cannot change it later. Tickets already at that priority move down one, and anything past 10 becomes unprioritized. |
| **I broke it** | Tick it if you caused the damage. |
| **I can fix it!** | Tick it if you are willing to fix it yourself. |
| **Public (read-only)** | Tick it to let current members read the whole ticket, including notes, photos, captions and file links. |

4. Choose **Submit report**. You see **Report submitted.** and your ticket appears in the list. If an upload failed, use **Add note** on that ticket to resubmit just the pictures listed in the warning.

![The Report a problem form](/images/fix-tickets/member-report-form.png){width=450px}

**Your privacy.** Leave **Show my identity** unticked to hide your name as the reporter. A **Donation offer** starts with it ticked. Only an admin can reveal a hidden reporter, and that access is recorded.

**Check the picture before sending it.** The portal removes image metadata, but a face, a name tag or text can still identify you. Crop out anything private. If the central Slack channel is enabled, the bot posts full notes and photos in the ticket thread. People in that channel may see them even on a private ticket they cannot open. Ticket photos stay out of public tool galleries.

**Limit.** The page shows how many open reports you have, for example "1 open reports · Limit 10". When you reach the limit, wait for one to be closed before you report another.

## Follow your ticket

Your tickets are in the **Fix tickets** list. The columns are the ticket, its priority, status, shop and tool, and the dates it was created and last updated. Use the filters at the top to narrow the list by **Shop**, **Priority**, **Statuses**, **Category**, **Confirmation**, **Tool** or **Assignee**. The default view shows every ticket you are allowed to read, including public ones, and starts with the open statuses selected.

![The ticket list](/images/fix-tickets/member-list.png){width=700px}

Open a ticket to see report photos below the description and later photos with the corresponding update in **History and notes**. Select a thumbnail to enlarge it. Choose **Close** or press Escape to return.

If a photo fails to upload, check the photo number and the reason shown to you. Other readers may see a failed photo without the reason. After the ticket saves, use **Add note** to send just the failed pictures again.

![A ticket](/images/fix-tickets/member-ticket.png){width=700px}

| What you see | What it means |
| --- | --- |
| **Open** | Reported and waiting. |
| **In progress** | Someone is working on it. |
| **Waiting for parts** | The fix needs something to be ordered or delivered first. |
| **Resolved** | It is fixed. |
| **Rejected** | It will not be worked on. A note says why. |
| **Withdrawn** | You or staff took it back. |
| **Unverified**, **Confirmed**, **Could not confirm** | Whether someone has checked the problem is real. |
| **Private** or **Public** | Whether other members can read it. |

On your own open ticket you can choose **Withdraw** to take it back. If Slack is linked to your account you also get updates. See [Fix Ticket Notifications in Slack](/digital-makerspace/slack/fix-ticket-notifications).

### Add a photo or note

1. Open the ticket and choose **Add note**. To find a completed repair, include **Resolved** in **Statuses (clear for all)**.
2. Write a note, use **Choose photos**, or do both. A photo alone is enough here. If you write a note, use at least two non-space characters and at most 10,000 characters.
3. If you both reported the problem and took the assignment, choose **Respond as** even for a photo alone. **Reporter** follows your original privacy choice. **Assignee** shows your name.
4. Choose **Confirm**. You can add three more photos with each new note, even after resolution. The ticket stays resolved.

If you have read-only access, you can still [contribute a photo in Slack](/digital-makerspace/slack/fix-ticket-photos-and-forwards) with an active, linked membership. A direct thread reply shows your name.

## Use Slack

Type these in any Slack channel. The commands open private views. The bot shares submitted notes and photos in the central ticket thread when enabled.

- **/fix new** opens the report form. **Shop (optional)** is a dropdown of every shop that is not hidden, in alphabetical order, with **No Shop Selected** first. In a shop's own channel that shop is already selected; anywhere else, **No Shop Selected** is. You can change it, including choosing no shop. Picking a tool from the list still uses that tool's shop.
- **/fix mine** lists your reports.
- **/fix public** lists public tickets.
- **/fix 2** opens ticket number 2.
- **/fix-tickets show** lists the tickets you can see. In a shop's channel it shows only that shop's tickets.

See [Fix Ticket Photos and Forwards in Slack](/digital-makerspace/slack/fix-ticket-photos-and-forwards) to attach photos in the form, reply in a thread or review a forwarded message.

## Fixing something yourself

If you want to help, look at the volunteer bounties. Staff can turn a ticket into a bounty so a member can claim and fix it. See [Volunteering at the Makerspace](/volunteer-credit). Reporters cannot claim a bounty for their own ticket.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| The Title is rejected | Use only letters, numbers, spaces and . , _ ( ) / - . |
| You cannot submit a report | You may have reached your limit of open reports, or a required field is empty. |
| You cannot choose a shop or tool | The Slack report form lists every shop that is not hidden, without a search. If the Shop list says "Nothing could be found", close the form and type **/fix new** again. If your shop is hidden or none applies, leave **No Shop Selected** and say where the problem is in **Description**. Some tools are hidden from members too. |
| Nobody has answered | Add a note, or ask in the shop's Slack channel. |

For missing photos, file links or invitations, see [Troubleshooting](/digital-makerspace/troubleshooting#fix-tickets).

*Last reviewed: October 2026*
