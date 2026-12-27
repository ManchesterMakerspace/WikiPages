---
title: Portal Settings
description: "For admins: what each tab of Portal Settings controls, including Slack channels, volunteer settings, scheduled jobs, two-factor enforcement and document templates."
published: true
date: 2026-12-27T20:31:00.000Z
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
  - **Treasurer Channel:** billing alerts, discount notices and gift certificate activity. When a purchase settles, the message includes the certificate number, buyer, price and term. Redemption adds the recipient and new expiration date. If the credit is held, a follow-up gives the date when the member receives their first fob. The redemption code stays private.
  - **RM Channel:** Resource Manager notices, such as checkout requests and reminders. The default is `resource_managers`.
  - **Members Relations Channel:** membership and volunteer approval alerts, and payment announcements. The default is `members_relations`.
  - **Logs Channel:** system logs and alerts about Slack users who are not linked to a member. If a checkout announcement fails with `channel_not_found`, look here for `[SlackChannelNotFound]`. The alert shows the channel name or ID the portal tried. For a failed `chat.update`, check the tool's announcement channel or its shop's Slack channel and confirm the bot has access.
  - **New Members Channel:** welcome messages for new Slack members.
  - **Fix Tickets Channel:** where new and updated repair tickets are announced. Saving it blank turns announcements off.
  - **Volunteer Pending Channel:** notified when a volunteer task is waiting for review.
- **Slack Channel Cache:** shows how many public channels are cached and when the cache last updated. **Clear and Rebuild Cache** refreshes it. Use it if a new channel is not being found.
- **Slack User Sync:** **Enable Scheduled Sync** and **Enable Scheduled Profile Sync** are switches. **Run Now** matches the Slack workspace's users to members by email, which is useful after onboarding a batch of new members. **Resolve Slack Conflicts** opens the screen for members whose Slack account does not match. See [Slack Identity Conflicts](/digital-makerspace/admin/slack-identity-conflicts).

## Volunteer

Some labels here still say "credit". Read it as volunteer points.

- **Credits Per Discount**, **Max Discounts Per Year** and **Volunteer Discount** control how points turn into a billing discount. Changing the discount posts a notice to Slack.
- **Rolling Days Counter** and **Leaderboard Top N** control the volunteer displays.
- **Max Credit Per Task** and **Max Credits for Ticket Bounties** cap the points on bounty tasks. The ticket limit is at least 0.5 and changes are recorded in the [audit log](/digital-makerspace/admin/audit-log).
- **Public Bounty Board:** **Require Token** and **Token Value** protect the public bounty page with a token in the address.

## Reservations

**Reservation Token** protects the public 24-hour shop and tool agenda. If you leave it blank, the agenda is public.

## Jobs

Heroku Scheduler cannot run monthly, so a few jobs run every day and only do their work on the day of the month set here: **Slack Channel Cache refresh day**, **Card Expiration Check day** and **Garbage Collector day** (1 to 31).

**Member Reminder Emails** has two switches, both off until you turn them on:

- **Key fob reminder:** emails (and sends a Slack message to) a member who has paid but has no key fob, asking them to come to an open house to pick it up.
- **Finish-joining reminder:** does the same for a new signup who has not paid or been issued a fob.

Someone who redeems a gift before receiving a fob qualifies for the key fob reminder. The date of redemption counts as a payment date. Buying a gift for someone else leaves the buyer’s membership reminders unchanged.

Each has a **days** setting, a whole number from 1 to 14 (**Days after first payment**, **Days after signup**). The first email goes out that many days plus one after the payment or signup, so 7 sends it on day 8. A second reminder follows 14 days later. Nothing is sent more than 30 days after the payment or signup, and nobody with a fob is emailed. The **Member Reminder Emails** job below sends them every day, and **Run Now** runs it straight away. The wording of each email is a Google document on the **Templates** tab.

Below that, each background job shows what it does, when it last ran and whether it **Succeeded** or **Failed**. **Run Now** runs it straight away, whatever the schedule says. Examples are the database backup, the member and invoice reviews, the card expiration check, the reservation canvas rebuild, and the checkout request reminders and digest. A message under the button confirms that the job was queued.

## Security

- **Two-Factor Authentication Enforcement:** switches to require two-factor sign-in for admins, board members and Resource Managers. When required, a privileged member who has not enrolled is sent to their Security settings after login and cannot use the portal until they enroll. All members may turn on two-factor themselves. See [Log In](/digital-makerspace/log-in).
- **Open ticket limit** for repair tickets also appears here.

### Maintenance

- **Lock Out New Signups:** sends new visitors to a maintenance page instead of the sign-up form and rejects new registrations. Members who are already part-way through signing up are not affected. Turn it off again when you are done.
- **Gift Certificate Purchase Enabled** lets eligible members buy a [gift certificate](/digital-makerspace/gift-certificates) with a saved payment method.
- **Gift Certificate Redemption Enabled** lets members redeem a certificate at signup or on their own profile.

Both gift switches start off. Admins can turn them on or off separately. While a switch is off, only eligible admins and Board members can use that action. They can still help another member redeem a gift. Resource Managers follow the same settings as other members. Turning off either switch leaves existing downloads, refund requests and credits held for a first fob available.

If you cannot turn a switch on, read the warning next to it. Hover over the switch or tab to it to see the same explanation. If a required index is missing, ask the portal operator to check the database and run `bundle exec rake db:gift_certificate_indexes`.

For a key warning, tell the portal operator the variable name and the warning. **Missing** means the portal cannot find that variable. **Malformed** means the variable is set but the value is empty or in the wrong format. **Must be different** means both keys have the same value. If certificates have already been issued, ask the operator to restore the original keys from secure storage. Never send key values in a ticket.

**On · Blocked** means the setting is saved but the action is unavailable. Leave it on to resume automatically when the problem is fixed, or turn it off to keep the action paused. Use **Recheck configuration** to check again. If a check could not finish, choose **Retry**.

Admins and Board members can open `/gift-certificates` directly. **Member access** shows both switches and any problems even when gifts are turned off. The green check confirms configuration. Below it, `GIFT_CERTIFICATE_PLAN_1` and `GIFT_CERTIFICATE_PLAN_3` show the plan IDs in use and whether each is a default or override. If only one term has a valid price, members can still buy that term when sales are enabled. A global sales pause stops purchases for everyone.

## Templates

Admins can change **Gift certificate — Authorized By** to print a name or title on new certificates. Use one line of up to 80 printable Western European characters. Clear the field to use **Manchester Makerspace**. Existing certificates keep the text saved at checkout, including on reprints.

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
