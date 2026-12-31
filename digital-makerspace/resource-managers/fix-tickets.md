---
title: Manage Fix Tickets
description: "For Resource Managers, board members and admins: work through fix tickets, change status, assign people, publish a ticket as a bounty, and handle reporter privacy."
published: true
date: 2026-10-21T21:00:00.000Z
tags: portal, fix-tickets, repairs, resource-managers, admin
editor: markdown
dateCreated: 2026-10-21T21:00:00.000Z
---

# Manage Fix Tickets

Members report problems as fix tickets. See [Report a Problem](/digital-makerspace/members/report-a-problem) for what they see. Admins and board members can work on every ticket. Resource Managers (RMs) can work on tickets for the shops they manage. People who are assigned a ticket are kept informed and may be able to work on it.

Open **Fix Tickets** from the portal menu. The list shows every ticket you may read. The filters let you narrow it by shop, priority, status, category, confirmation, tool and assignee. Open a ticket to work on it.

![A ticket, as a manager sees it](/images/fix-tickets/manager-ticket.png){width=700px}

## What you can do on a ticket

| Button | What it does |
| --- | --- |
| **Add note** | Adds up to three photos, a written note or both to the history. Use at least two non-space characters if you enter text. |
| **Change status** | Sets the status and the confirmation. You can include up to three photos with a status change. |
| **Edit ticket** | Changes the title, description, category, shop, tool and visibility. |
| **Assignees** | Assigns active members to the ticket. |
| **Make this a bounty** | Publishes the ticket as a volunteer bounty. |
| **Reveal Reporter** | Admins only. Shows who reported it. |

### Change status

Choose a **Status**: **Open**, **In progress**, **Waiting for parts**, **Resolved** or **Rejected**. Choose the **Confirmation**: **Unverified**, **Confirmed** or **Could not confirm**. A note is required to close or reopen a ticket, and when you choose **Could not confirm**. The people involved are told by Slack message.

![Change Status](/images/fix-tickets/manager-status.png){width=450px}

#### Document a completed repair

1. If you are assigned to the ticket or have staff permission to change its status, choose **Change status** and select **Resolved**.
2. Write a note describing the repair and any testing.
3. To include photos, use **Choose photos** in the portal or **Photos (optional)** in the private Slack form. Attach up to three JPEG or PNG images, each at most 10 MiB and 25 megapixels.
4. Choose **Confirm** in the portal or **Save** in Slack.

**For later proof or a failed photo**, use **Add note** on the resolved ticket. A photo alone works and leaves the ticket resolved. If **Respond as** appears, **Assignee** shows your name and **Reporter** follows your original privacy choice.

Closing a ticket (resolved, rejected or withdrawn) does not put a tool back in service. If you marked a tool out of service because of a ticket, use **Mark out of service** on the tool to change it. See [Add and Manage Tools and Shops](/digital-makerspace/resource-managers/tools-and-shops).

### Edit a ticket

**Edit ticket** also lets you make the ticket **Public (read-only)**. Review notes, photos, captions and Slack file links first. All become visible to current members, though Slack still controls who can open linked files. You can also tick **Announce to shop/tool Slack channel** and add a short announcement note, if the shop or tool has a channel.

### Assign people

**Assignees** searches active members. Assigned people get updates about the ticket.

### Make a ticket a bounty

Use this when a ticket is a job a volunteer could do.

1. Choose **Make this a bounty**.
2. Edit the **Bounty title**, write a **Public bounty description**, and set the **Volunteer points**. Points go from 0.5 to 2 in steps of 0.5.
3. Choose **Confirm**.

Saving publishes the ticket and its history to current members, so review the text, photos and links first. The ticket stays public while its bounty is active. A member claims and completes the bounty like any other volunteer task, and the reporter cannot claim their own. Withdrawing the ticket cancels an unclaimed bounty.

![Make this a bounty](/images/fix-tickets/manager-bounty.png){width=450px}

## Reporter privacy

Reporters are anonymous unless they chose **Show my identity**. Admins can use **Reveal Reporter**, which asks you to confirm that you have a legitimate administrative need. The access is recorded in the audit log. Do not reveal a reporter unless you must, and do not repeat what you learn.

Anyone with an active, unexpired membership linked to Slack can contribute a photo in the ticket thread. History and notifications credit that person by name without identifying their role. Contributing grants no access to read or manage the ticket. See [Fix Ticket Photos and Forwards in Slack](/digital-makerspace/slack/fix-ticket-photos-and-forwards).

## Open Tickets in Slack

If your makerspace uses a separate **Fix Tickets Channel**, open its **Open Tickets** tab to review active reports across all shops. Select a title to open the ticket in the portal. Change the ticket there or in Slack. The bot updates the list automatically and replaces manual canvas edits during a full rebuild.

The list leaves out submitter details, but everyone in the channel can read descriptions of private tickets. Keep identifying details out of titles and descriptions. When the ticket and RM channels are the same, look for one central post or thread reply.

## Settings (admins)

- **Open ticket limit per reporter** and the **maximum bounty points** (default 2) are set in **Portal Settings**.
- Members and assignees receive updates by Slack message. Check the **Fix Tickets Channel** setting in [Portal Settings](/digital-makerspace/admin/portal-settings#slack). Everyone in that channel can see full notes and photos, including those on private tickets.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| You cannot see a ticket | You may not manage that shop, and it is private or not assigned to you. Ask an admin or board member. |
| A button is missing | Some buttons are only for admins (**Reveal Reporter**) or for people who manage the shop. |
| A member cannot report | They may have reached the open-ticket limit. |
| The bounty is not in the task list | It may already be claimed, or the member is the reporter, or does not meet the prerequisites. |
| Slack messages are not arriving | The member may have no linked Slack account, or the central channel is not set. |

*Last reviewed: October 2026*
