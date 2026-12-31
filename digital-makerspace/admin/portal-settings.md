---
title: Portal Settings
description: "For admins: what each tab of Portal Settings controls, including Slack channels, volunteer settings, scheduled jobs, two-factor enforcement and document templates."
published: true
date: 2026-10-23T12:00:00.000Z
tags: portal, admin, settings
editor: markdown
dateCreated: 2026-10-23T12:00:00.000Z
---

# Portal Settings

Portal Settings is where admins set up how the portal behaves behind the scenes. Open **Portal Settings** from the portal menu. Only admins see it. Changes take effect immediately, so check a value before you save it.

The page has six tabs: **Slack**, **Volunteer**, **Reservations**, **Jobs**, **Security** and **Templates**.

To change a text value, choose the pencil beside it, type the new value and choose the save (disk) icon. The cancel (x) icon discards the edit. Switches save as soon as you flip them. Never paste a token or other secret value into a page, message or ticket.

## Portal appearance

Everyone can select [Appearance](/digital-makerspace/members/home-and-navigation#appearance) in the top bar for this browser or app. This choice is separate from the admin settings.

Deployment operators can give the portal a background tint by setting `BGCOLOR` in the Rails environment. Use a CSS color name or a hexadecimal color such as `BGCOLOR="#336699"`. The tint uses the hue in both modes. The portal sets the brightness for legibility. Leave it unset for neutral backgrounds.

## Slack

- **Slack Channels:** the channel names, without the `#`, that the portal posts to.
  - **Treasurer Channel:** billing alerts and discount notices.
  - **RM Channel:** Resource Manager notices, such as checkout requests and reminders. The default is `resource_managers`.
  - **Members Relations Channel:** membership and volunteer approval alerts, and payment announcements. The default is `members_relations`.
  - **Logs Channel:** system logs and alerts about Slack users who are not linked to a member. If a checkout announcement fails with `channel_not_found`, look here for `[SlackChannelNotFound]`. The alert shows the channel name or ID the portal tried. For a failed `chat.update`, check the tool's announcement channel or its shop's Slack channel and confirm the bot has access.
  - **New Members Channel:** welcome messages for new Slack members.
  - **Fix Tickets Channel** receives repair announcements, full notes and photos. Review the channel membership first. Even people who cannot open a private ticket can see its thread and the description on **Open Tickets**. Saving a blank value stops canvas updates, announcements, photo imports from replies and invitations for forwards. Photos submitted through forms remain available to ticket readers.
  - **Volunteer Pending Channel:** notified when a volunteer task is waiting for review.
- **Slack Channel Cache:** shows how many public channels are cached and when the cache last updated. **Clear and Rebuild Cache** refreshes it. Use it if a new channel is not being found.
- **Slack User Sync:** **Enable Scheduled Sync** and **Enable Scheduled Profile Sync** are switches. **Run Now** matches the Slack workspace's users to members by email, which is useful after onboarding a batch of new members. **Resolve Slack Conflicts** opens the screen for members whose Slack account does not match. See [Slack Identity Conflicts](/digital-makerspace/admin/slack-identity-conflicts).

### Fix ticket photos and invitations

Invite the bot to **Fix Tickets Channel**. Before enabling it, have the Slack administrator check the app's file and channel history permissions and the `message.channels`, `message.groups` and `file_deleted` event subscriptions. Test a report and a direct photo reply with sample data.

For [forwarded reports](/digital-makerspace/slack/fix-ticket-photos-and-forwards) and the **Open Tickets** canvas, the bot must recognize **Fix Tickets Channel** and **RM Channel** as two different Slack channels. Two names for one channel count as a shared destination. In a shared channel, one central post or thread reply covers both notifications. Photo replies still work.

Review existing ticket descriptions and who can read the channel before choosing a separate destination. Saving either setting requests a refresh. If you switch channels or disable announcements, remove any obsolete canvas in Slack. Previously shared content stays in the old channel.

## Volunteer

Some labels here still say "credit". Read it as volunteer points.

- **Credits Per Discount**, **Max Discounts Per Year** and **Volunteer Discount** control how points turn into a billing discount. Changing the discount posts a notice to Slack.
- **Rolling Days Counter** and **Leaderboard Top N** control the volunteer displays.
- **Max Credit Per Task** and **Max Credits for Ticket Bounties** cap the points on bounty tasks. The ticket limit is at least 0.5 and changes are recorded in the [audit log](/digital-makerspace/admin/audit-log).
- **Public Bounty Board:** **Require Token** and **Token Value** protect the public bounty page with a token in the address.

## Reservations

**Reservation Token** protects the public 24-hour shop and tool agenda. If you leave it blank, the agenda is public.

## Jobs

To refresh **Open Tickets**, find **Reservation Canvas Rebuild** and choose **Run Now**. The job rebuilds the ticket list last, after the checkout canvases. Check the job status when it finishes.

Heroku Scheduler cannot run monthly, so a few jobs run every day and only do their work on the day of the month set here: **Slack Channel Cache refresh day**, **Card Expiration Check day** and **Garbage Collector day** (1 to 31).

**Member Reminder Emails** has two switches, both off until you turn them on:

- **Key fob reminder:** emails (and sends a Slack message to) a member who has paid but has no key fob, asking them to come to an open house to pick it up.
- **Finish-joining reminder:** does the same for a new signup who has not paid or been issued a fob.

Each has a **days** setting, a whole number from 1 to 14 (**Days after first payment**, **Days after signup**). The first email goes out that many days plus one after the payment or signup, so 7 sends it on day 8. A second reminder follows 14 days later. Nothing is sent more than 30 days after the payment or signup, and nobody with a fob is emailed. The **Member Reminder Emails** job below sends them every day, and **Run Now** runs it straight away. The wording of each email is a Google document on the **Templates** tab.

Below that, each background job shows what it does, when it last ran and whether it **Succeeded** or **Failed**. **Run Now** runs it straight away, whatever the schedule says. Examples are the database backup, the member and invoice reviews, the card expiration check, the reservation canvas rebuild, and the checkout request reminders and digest. A message under the button confirms that the job was queued.

## Security

- **Two-Factor Authentication Enforcement:** switches to require two-factor sign-in for admins, board members and Resource Managers. When required, a privileged member who has not enrolled is sent to their Security settings after login and cannot use the portal until they enroll. All members may turn on two-factor themselves. See [Log In](/digital-makerspace/log-in).
- **Open ticket limit** for repair tickets also appears here.
- **Lock Out New Signups:** sends new visitors to a maintenance page instead of the sign-up form and rejects new registrations. Members who are already part-way through signing up are not affected. Turn it off again when you are done.

## Templates

Documents such as agreements are kept as Google documents and cached by the portal. Each template shows its status: **Cached**, **Not cached**, **Empty document**, **Using embedded template**, **Permission denied** or **Invalid template**.

- **Refresh** fetches the document again. If a refresh fails, the portal keeps using the last good copy.
- **Edit** opens the document in Google.
- **Populate** fills an empty document with the default text.
- **Restore default** replaces the document's content with the built-in default. It asks you to confirm because it wipes out your changes.

Hover over a template to see its placeholders and what to fix when it has a problem.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Messages are not arriving in a Slack channel | Check the channel on the **Slack** tab and the bot's access. In test mode, new messages are redirected to `test_channel` regardless of this setting. An operator can inspect `[SlackChannelNotFound]` in application logs for the API operation, mode and actual channel argument (null, a name or an ID). |
| A new Slack channel is not found | Choose **Clear and Rebuild Cache** on the **Slack** tab. |
| A job does not seem to run | Look at its last run and status on the **Jobs** tab. Use **Run Now** and read the message. |
| A template shows **Permission denied** | Share the Google document with the portal's service account, then choose **Refresh**. |
| A privileged member is stuck on the Security screen | Two-factor is required for their role. They need to finish enrolling. |

*Last reviewed: October 2026*

## Upcoming event announcements

**Upcoming Events Channel** on the Slack tab controls Eventbrite announcements and
reminders. Blank uses `upcoming-events`. Existing messages stay in their original
channel. See [Event announcements](/digital-makerspace/slack/event-announcements).
