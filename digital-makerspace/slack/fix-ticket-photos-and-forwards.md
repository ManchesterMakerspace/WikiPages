---
title: Fix Ticket Photos and Forwards in Slack
description: Attach repair photos, reply in a ticket thread or turn a forwarded message into a report.
published: true
date: 2026-12-30T00:00:00.000Z
tags: portal, slack, fix-tickets, repairs
editor: markdown
dateCreated: 2026-12-30T00:00:00.000Z
---

# Fix Ticket Photos and Forwards in Slack

**Want to keep your name off a report?** Use the private form. Replying directly in the ticket thread shows your name. In either case, check the photo and text for faces, name tags and personal details. People in the central Slack channel can see photos and notes even if they cannot open the ticket in the portal.

## Attach photos in a private form

Attach up to three still JPEG or PNG images per submission. Each can be up to 10 MiB and 25 megapixels.

- **Report a problem.** Type `/fix new` or `/fix-tickets new`. Fill in **Title** and **Description**, add pictures under **Photos (optional)** and check **Identity preference**. Choose **Hide my identity** to report anonymously, then **Submit report**.
- **Add information.** Type `/fix 2`, replacing 2 with the ticket number. Choose **Add note**, attach pictures under **Photos (optional)** and choose **Save**. You can leave the note blank when sending photos. Send more in another note.
- **Document a repair.** Assignees and authorized staff can include pictures with a status change. To close a repair, choose **Change status**, select **resolved**, write a note and add pictures under **Photos (optional)** before choosing **Save**. Use **Add note** for later proof. The ticket stays resolved.

If you see **Respond as**, choose **Reporter** to use the report's identity preference or **Assignee** to show your name. When the central channel is enabled, the bot posts photos from these forms and the portal in the ticket thread.

Choose **View attachments in the portal** in the private ticket view to open the pictures and any links. Opening a linked Slack file requires access to the original file in Slack.

## Reply in the ticket thread

If Slack cannot save a photo, check your private messages for the photo number and cause. For example, a missing original needs a fresh upload. If the bot lacks access to the channel, contact an admin. You can also check your own failed uploads in the private ticket view if you have ticket access.

With an active, unexpired membership linked to Slack, you can help even when you cannot open the ticket. In the central tickets channel, reply to the bot's ticket announcement with a photo. Put a caption in the same reply if you like. For example, attach a picture of a replacement belt with “Fitted and tested.”

- Up to three photos share one caption in the ticket history. Send any extras in a new reply. A text-only reply stays in Slack. For a written ticket note, use **Add note** if you have access.
- The history and notifications credit you by name, even on an anonymous ticket. They leave out your role. Your photos appear once in the thread, in your original reply.
- Your reply leaves the status and your permissions unchanged. It works after resolution too.
- The ticket keeps a separate copy of the photos and caption. Deleting your original reply or file leaves that copy in place. Slack's retention settings still apply.

## Review a forwarded message

When someone forwards a message to the central tickets channel as a new post, the bot can invite the original author by direct message. A forward alone leaves the original post unchanged and creates no ticket. Forwards in threads or the Resource Managers channel do not trigger invitations.

1. Choose **Review ticket** to open your draft or **Dismiss** to decline. You have 24 hours to review and submit it.
2. Enter a title and check **Description**. It starts with the original text Slack supplied and excludes the forwarder's comments. If part is missing or too long, fill in or shorten it to fit 3,000 characters.
3. Check **Photos from the original message**. The first three available pictures start selected. Uncheck any you want to omit or replace. Add missing pictures under **Photos (optional)**. Count existing selections and new uploads together toward the limit of three.
4. Review **Identity preference** and **Slack file links (optional)**. Links to other files, such as a PDF manual or video, start unchecked. Leave them that way to keep the uploader's identity private. To include a link on an anonymous report, select it and tick **I understand these links may reveal who uploaded the files** under **Link privacy**.
5. Check the rest of the form and choose **Submit report** to create the ticket. Your usual reporting eligibility and open-ticket limit apply.

See [Report a Problem](/digital-makerspace/members/report-a-problem) for the portal steps and [Troubleshooting](/digital-makerspace/troubleshooting#fix-tickets) for missing pictures or invitations.
