---
title: Troubleshooting
description: Why didn't that work? Quick answers for members about logging in, payments, key fobs, invitations, checkouts and rentals.
published: true
date: 2026-11-22T00:00:00.000Z
tags: troubleshooting, members, help
editor: markdown
dateCreated: 2020-01-22T13:33:00.704Z
---

# Troubleshooting

Something did not happen the way you expected? Find your situation below. If you cannot fix it yourself, ask in **#discuss-talk-to-the-board** on Slack, or come to an open house.

## Appearance

### The portal looks too light or too dark

Open the half-filled circle marked [Appearance](/digital-makerspace/members/home-and-navigation#appearance) in the top bar. Choose **Light** or **Dark** for a fixed appearance, or **System** to follow your device. If the preference disappears, check whether your browser clears site data. Your choice is local to the browser or app. QR codes, signature areas, payment fields and receipts can stay light.
## Missing renewal reason

When changing a membership expiration, select a **Renewal reason**. If the field is missing, reload the portal and reopen **Renew** or **Edit**. For **Other**, enter a description containing more than spaces before submitting again.

## Gift certificates

For “This gift certificate has already been redeemed.” ask staff to check **Payment History**, **Transactions** and **Audit Log**. A held gift is already reserved. A five-character reference also matches the end of a longer number, even when the shorter reference was entered first. Different full numbers can share those last five characters. Verify the original number before retrying.

For an invalid reference, use only 1–64 letters or digits without the GIFT- prefix. **Gift Certificate** is available only in **Renew Membership** for individuals. If your gift is held after you receive a fob, ask an administrator to review the original transaction. Do not submit another renewal.

If **Delete Account** says the member has a held gift certificate, check **Payment History** to confirm which account holds the gift. Keep that account for the first fob assignment. If the gift was recorded on the wrong account, ask an administrator to review it before deleting either account.

## Continuous paid membership count

### My count is missing or lower than expected

Choose **Retry** if the profile could not load the count. It credits paid months
when membership time is applied; a payment held until your first key fob counts
when released. Gift certificates count when applied. Other manual renewals and earned membership add no paid months. Refunds
reduce the original paid contribution, and only whole months are displayed. A
240-hour lapse past expiration or a revocation resets the count.

**Estimated history** means older records or continuity are incomplete. Ask an
administrator to review your receipts and payment history. A Resource Manager
cannot read another member's count through that role. Do not share private
receipts or account details in a public channel.

### An administrator cannot save an increase

Enter a greater whole number and a **Correction reason**. If **Paid membership
changed** appears, review the refreshed current value before saving again. A
revoked, deadline-expired or missing-expiration account must have its appropriate
eligibility/expiration restored first; that does not automatically recover the
old paid streak. **Increase paid membership months** is Admin only. See
[Paid Membership Months](/digital-makerspace/admin/paid-membership-months).

## Signing in

### An event is missing from the signup question

The optional source question lists public events starting from two calendar months ago through one month ahead. Open House events and unavailable events are omitted. Use **Retry** if choices could not load, or **Refresh event choices** if your selected event became unavailable. You can choose another answer, **Other**, **I don’t know / don’t care to say**, or leave the question blank. A saved answer keeps its event name and date even after the event leaves the list.

### Imported event history has a different email

Resource Managers, Board and Admins can see an **Email link mismatch** flag in Eventbrite history. An existing attendee link stays with its original member when an email changes; it is not automatically transferred to someone else. Ask an admin to investigate. The browser is read-only, and imported history does not change membership, billing or access.

### Eventbrite imports stopped after a configuration change

Ask an administrator to check for an **Eventbrite webhook disabled** warning. An invalid `EVENTBRITE_WEBHOOK_PATH` disables the listener while allowing Rails and scheduled tasks to start. Supply only a path with a leading `/`, no trailing `/`, and a final segment of at least 32 randomly generated letters, digits, `_` or `-`; do not include the hostname or query parameters. Application prefixes such as `/api` are reserved. Correct the setting, restart Rails, and configure Eventbrite with the full HTTPS URL before sending a dashboard test. Never share the private path or API token in screenshots or support messages. A blank path intentionally disables the listener without a warning.

An **ORGANIZATION_NOT_ALLOWED** delivery failure means the event's organization is outside a configured `EVENTBRITE_ORGANIZATION_IDS` allowlist. An administrator can correct the comma-separated organization IDs, or leave the setting blank to permit any organization the API token can read. Blank/unset is supported; the token remains required. Restart after changing configuration, then run `bundle exec rake eventbrite:retry_failed` in the intended environment to requeue failed deliveries. New backfills discover token-accessible organizations when no allowlist is set; resumed runs retain their original organization list.

### An Eventbrite backfill reports Invalid API path

If an order backfill reports `shape=events//` and `repeated_slash`, an order in
the event-scoped listing has no event ID. Deploy the parent-event fallback fix,
then resume the existing run with
`RESUME_RUN_ID=<run ID> bundle exec rake eventbrite:backfill_orders` in the same
environment. It uses the listing's known event for these orders and their
attendees. Completed pages are retained; replaying the failed page does not
duplicate records. An explicit different event ID still resolves the moved
order's destination. Do not delete imported records or reset the run to recover.

This failure occurs locally before a request is sent. After deploying the path
diagnostics update, resume the existing run and inspect its refreshed `last_error`.
It shows the endpoint's shape with IDs redacted, segment byte lengths, and flags
such as `leading_slash`, `version_prefix`, `missing_trailing_slash`, `repeated_slash`
or `whitespace`. For example, `shape=events//orders/` indicates an empty segment.
Share that diagnostic with the maintainer. Do not share credentials, the private
receiver path, or a raw request URL. The diagnostic does not relax validation or
send the rejected request; earlier stored errors only gain detail when retried.

### An Eventbrite backfill reports ARGUMENTS_ERROR

If the diagnostic says **status - "both" is not a valid choice**, deploy the order
backfill correction and resume the existing run. It omits the rejected status filter
and keeps attendee/refund details. Older order cursors restart once because the
query changed; saved event progress and name filters remain. Check that known
refunded orders are present before treating the historical import as complete.

An administrator can inspect the failed run in `eventbrite_sync_runs`. After the
diagnostic update is deployed, resume the same run with
`RESUME_RUN_ID=<run ID> bundle exec rake eventbrite:backfill_orders` in the intended
environment. The refreshed `last_error` includes a redacted, single-line provider
description, limited to 512 characters. Sensitive details may be omitted. Share
only that diagnostic, never the API token, private receiver URL, or full provider
response. Capturing the description helps identify the rejected argument; it does
not fix the rejection. Historical errors gain details only when retried.

### I cannot sign in, or I forgot my password

On the sign-in page choose **Forgot your password?**, enter the email address on your membership, and submit. Check your spam folder, because the email comes from the makerspace. The link in the email works for 24 hours. If it has expired, request a new one. You can also sign in with a connected Google, Apple, GitHub or Microsoft account if you set one up. See [Log In](/digital-makerspace/log-in).

### I never set a password

If a board member or admin created your account, it has no password yet. Use **Forgot your password?** to set one.

### The email address is wrong, or I changed it

You can change the email on your profile, or ask a board member to correct it. Please also change your email in Slack at the same time, in Slack's account settings. Slack sends a confirmation to the new address. Tell the board you did it. That keeps the same Slack account instead of creating a new one.

Your Google Drive access moves to the new address automatically. If you do not change your email in Slack, a board member has to send a new Slack invitation to the new address, which deactivates your old Slack account. Accept the new invitation from your email.

## Your membership and key fob

### I paid, but my membership is not active

Your membership time starts when you receive your key fob, not when you pay, and you do not lose any time while you wait. Come to an open house for your orientation and fob, or ask in #discuss-talk-to-the-board. If a long time passes between paying and getting your fob, your billing date and your expiration date will not match. That is normal.

### My key fob does not open the door

A fob works only while your membership is active and not expired, and only if it is registered to you. Check your expiration date on the portal's **Home** page. A fob that was reported lost or stolen is turned off on purpose. Ask the board or come to an open house for a replacement.

### My expiration date looks wrong

Look at **Subscriptions** in the portal menu. If you pay by subscription, the date moves forward after each successful payment. If something does not look right, tell the board.

### The entrance display did not show my agenda

Some doors update the Recent check-ins list without opening a welcome on this kiosk. A door that sends only your name can show the large first-name greeting immediately. Your agenda opens when the kiosk receives your fob’s card ID and verifies your membership. If the greeting stays on screen, tap your own active fob on the reader beside the display. If there is no recommendation on a busy agenda, tap through to your details. A missing or expired paragraph leaves the usual details unchanged. Check your expiration date on the portal Home page and your door scans in [Check-In Activity](/digital-makerspace/members/check-in-activity). If the local tap or a welcome-enabled door still fails, tell the board which reader you used and when.

### The volunteer board or today’s Eventbrite list is unavailable

Tell the operator which list and kiosk you saw and the time. Operators can check `journalctl -u welcomepi.service` or the configured syslog for the feed and reason. A missing or rejected station token can send the kiosk to MongoDB. For HTTP 401 or 403 check the station in **Member Portal Settings → WelcomePi Stations** and its token in `/etc/welcomepi.env`. For timeouts check HTTPS access to `RAILS_URI`. If the fallback also failed, check the kiosk’s MongoDB read access. The kiosk retries automatically.

### My reservation scan did not confirm

Use the kiosk’s attached reader and present your active fob and the **Reservations** card within 30 seconds. Check that the booking belongs to you, covers a tool or shop served by the station, is approved, and is fully paid if a fee applies. Check-in opens 30 minutes before the start. Another member’s ongoing booking on an overlapping resource can block check-in. Checkout opens at the booked start. If the confirmation was interrupted, check your current reservation before trying again. Tell the operator which station you used and when.

### The entrance display did not show a camera snapshot

Look for a QR on the public board or the last page of a loaded agenda. A photo waits up to 30 seconds for one. On the kiosk LAN, open `/stats.html` and check **Recent Unparsed messages** for the topic, original payload and error. For a pixel-limit error, lower the camera resolution to 1920 × 1080 or smaller and send a fresh snapshot. To see a public photo on your phone, reload `/index.image` during its 30-second window. The viewer refreshes automatically every three minutes.

If the photo never appeared, tell the kiosk operator when you expected it and which page was showing. On the Pi, the operator can run `sudo journalctl -b -u welcomepi.service` and follow the MQTT topic and receipt number. The entries show which URL check failed, whether the camera returned an image, and whether the kiosk displayed it or ran out of time waiting for a QR.

### My Ledger character sheet shows a rank icon instead of my custom avatar

If you have a current custom avatar and avatars are enabled in your Ledger preferences, tell the kiosk operator when you opened your character sheet. The operator can look for **Custom Ledger avatar** in the service journal or configured syslog. Entries marked **Slack returned HTML** include the HTTP status and the page source, with numbered parts for longer pages. A Slack sign-in page or permission error calls for checking the kiosk token’s access to the Ledger DM. A **file size mismatch** shows the number of bytes received and the size Slack reported. If both image sizes fail validation, a Ledger administrator can inspect the pair with `/ledger-admin avatar @member`.

### A workshop lamp stays monochrome

Open `http://welcomepi.local:8080/stats.html` on the kiosk LAN. **Never** under **Last seen** means no sensor topic has matched that shop since startup or since the shop was added. Check **Recent Unparsed messages** for the topic and payload preview, then ask the operator to check the shop aliases, sensor value and broker read grants. A zero reading, `off` or `snow` clears that sensor. The lamp returns to monochrome when every sensor has cleared or faded to zero.

### The entrance monitor shows No Signal

After four quiet hours the kiosk either shows solid black or puts the monitor into standby. Some monitors show **No Signal** in standby. Tap your active fob once on the reader beside it and give the monitor a few seconds to show your welcome. If it stays dark, tell the board which reader you used and when.

### The entrance display showed another welcome while I was reading

To see your checkout columns or details after a door welcome, first tap the reader beside the screen to start your local visit. Lift and tap the same fob when you see **Tap Again**. A door arrival can replace an agenda immediately. Opening your checkout columns, character sheet or kudos gives you 30 seconds before a waiting arrival with a verified fob takes over. A name-only arrival leaves that view on screen. Tap your fob to open your agenda again. You can also scan the portal QR code and use your own phone.

### I can't find the tool or didn't get a Slack card

If you see a QR code in place of a photo, scan it to open the public tool page. **Shop location only** and **Location unavailable** mean the map has incomplete placement information. Ask the shop's Resource Manager for help. For **Tool catalog unavailable**, tell the kiosk operator when you tapped the tag.

For a Slack copy, wait for the collectible and countdown before tapping your member fob. A tap during the map opens your greeting. If **Could not send to Slack** appears, check your Slack link and active fob with an admin. Check your DMs before trying again. A new check-in or the end of the countdown can close the card.

### An entrance information card did not open its list

Hold the information card steady on the reader beside the display. If a different card was scanned or someone just checked in at a door, lift and tap the information card again. The kiosk also returns to the board after 15 minutes. If the list opens but fails to load, it retries automatically. For Tasks, operators can check the volunteer feed and MongoDB fallback messages in the service journal. If it still fails, tell the board which card you used, what the display showed and when.

If a card fails immediately after wake, allow time for the live assignment check, then lift and tap it again. If repeated taps fail, tell the board the kiosk, card type and approximate time. Operators can check the directory head for a rejected station token (401) or stale source progress (503).

If Skills shows no sign-offs, lift and retap the same card to look back further. If Busy Times reports a read failure, leave the card screen open for its next retry. Slashed cells have no coverage. On Workshop Activity, slashed intervals are normal after a restart or while a sensor is silent. Report a persistent gap with the workshop name.

On the impact card, **No activity recorded in the past seven days.** means all weekly totals rounded to zero or below. If the screen says that **Makerspace** or **Ledger** totals are temporarily unavailable, it shows any totals it could read and retries on the next refresh. Include the source named on the display when reporting a persistent problem.

## Payments

### My saved payment methods did not load

Use **Retry** in Payment Methods or **Refresh payment methods** during sign-up. Check the method name and account details before continuing. You can select a method even if its logo is missing.

### My payment failed

You should get an email, and a Slack message if your Slack account is linked. The message includes the reason. Open **Payment Methods** in the portal menu to add a new card or change the one on file, then pay what is due from the **Dues** tab on your profile. A failed subscription payment is also tried again automatically. See [Making Payments](/digital-makerspace/payments).

### “Payment already received. Membership time is held until the first fob is issued.”

Staff have already recorded your cash/check payment. It appears as paid while
the membership time waits for your first key fob. Come to an open house for
orientation and a fob, or ask in #discuss-talk-to-the-board. Once it is issued,
the paid time and paid-membership count are applied. Do not submit another
payment for that receipt.
If the fob has been issued and the time still has not appeared, ask an Admin to
check and retry applying the recorded receipt.

### I was charged and I think it was a mistake

Refunds are generally not given. See [Payment History and Refunds](/digital-makerspace/refunds) for what to do.

### I do not want to renew

Cancel your subscription before the renewal date. See [Manage Membership](/digital-makerspace/manage-membership).

## Invitations and messages

### I never got my Slack or Google Drive invitation

Your Slack invitation is sent once your membership is active. The Google Drive invitation also needs your key fob to be registered. Both can take a little while after you join, because they are sent in batches. Check your spam folder, and make sure you are checking the email address on your membership. If it still has not arrived, ask in #discuss-talk-to-the-board.

### I am not getting emails or Slack messages

Check your spam folder first. Billing and rental messages are always sent. If you unsubscribed from makerspace emails, you will still get these. Messages in Slack only reach you if your Slack account is linked to your membership. Slack accounts are matched to members by email address.

If an email to you could not be delivered, for example because the address has a typo or the mailbox no longer exists, and your Slack account is linked, you get a Slack message saying so. The board is told as well. Update the email address on your profile, or ask a board member to correct it.

## Fix tickets

### The Open Tickets tab is missing or out of date

Check **Fix Tickets Channel** and **RM Channel** with an admin. The bot maintains the tab only when the two settings point to different Slack channels. A shared channel gets one announcement. A blank ticket channel turns off updates.

If the channels differ, ask an admin to confirm the bot can find both channels and read and edit canvases in the ticket channel. Under **Jobs**, choose **Run Now** for **Reservation Canvas Rebuild** and check its status. Resolved, rejected and withdrawn tickets are intentionally absent. Seeing a title on the canvas does not grant access to a private ticket.

### Slack will not open a ticket form or list

Read the private reply from `/fix-tickets` or `/fix`. The shop channel only selects a shop for you.

- If Slack did not identify your workspace or account, run the command again in the makerspace workspace. If the portal cannot verify the workspace, contact an admin.
- If your Slack account has no linked member, ask an admin to check the link. Contact an admin about an inactive, suspended or revoked membership.
- If `/fix-tickets mine` opens but `/fix-tickets new` fails, check your membership status and expiration date in the portal. Renew an expired membership or ask an admin about a missing date. If you reached the ticket limit, close or withdraw a report that no longer needs work.

### A photo failed or the form will not submit

- **Skipped selection** means you should check the numbered files. Use up to three still JPEG or PNG images, each at most 10 MiB and 25 megapixels. Resize large photos or export them as JPEG.
- Read the cause after **failed to upload**. If the browser could not read the image, select a local copy. If the connection failed, reconnect and check which photos were saved. For a Slack error such as `missing_scope` or `not_in_channel`, give an admin the error code and approximate time.
- If **Photo unavailable. Select the photo again.** appears before saving, remove the old selection and use **Choose photos** to attach it again.
- A new report needs a description. Resolving a ticket needs a written note. **Add note** accepts a photo alone. If you enter a note, use at least two non-space characters. Choose a role if **Respond as** appears.

If an upload fails after you submit, the ticket keeps valid text, status changes and successful pictures. Check the portal message or private Slack message and send only the failed pictures with **Add note**, even if the ticket is resolved. If every picture in a photo-only note fails, the history stays unchanged. Choose the photos again and retry.

### I cannot find a resolved ticket or its photo

Include **Resolved** in **Statuses (clear for all)** or open the ticket by number in Slack. Sign in with the account that can read the ticket.

- If a photo is processing, give it time. If **Retry** appears, choose it to load the picture again.
- If Slack deletes the stored photo or it expires, the image becomes unavailable. The repair history remains. Someone with note access can add another copy.
- **These files require Slack access** means you need permission to open the original file in Slack.

### My Slack reply did not appear on the ticket

Attach your own photo to a new reply in the bot's ticket thread in the central tickets channel. Check that your membership is active and unexpired and that your Slack account is linked. Text alone stays in Slack. Send up to three photos per reply. If the bot identifies extra or failed photos, send just those in another reply. Contributing a photo does not let you open a private ticket.

### I did not get an invitation or my draft is incomplete

Only the original author can get a private invitation. The forward must be a new post in **Fix Tickets Channel**, outside a thread. The bot needs to identify the author, and the channel must be separate from **RM Channel**. Check your linked account and open-ticket limit. If the attachment selection is unavailable, reopen the invitation. If you are eligible to report and the invitation is missing, expired or dismissed, use `/fix new` to report directly.

If the preview is incomplete, supply the missing text and photos yourself. Select at most three photos across the original message and new uploads. If **Link privacy** stops you from submitting, clear the selected Slack links or acknowledge that opening them can reveal who uploaded the files. See [Fix Ticket Photos and Forwards in Slack](/digital-makerspace/slack/fix-ticket-photos-and-forwards).

## Tools

### I cannot request a checkout, or my request has not been approved

See [Troubleshooting: Tool Checkouts](/digital-makerspace/troubleshooting/checkouts). It explains every message you can see and what to do.

## Storage rentals

### I cannot rent a space

You need an active membership and no past-due invoices. See [Rent a Storage Space](/digital-makerspace/members/rent-a-space), which has a table of the messages you may see.

## Volunteering

### My volunteer work does not show yet

Points are added after the work is reviewed. If you completed a task, mark it complete in the **Volunteer** tab on your profile, then ask in #discuss-talk-to-the-board if it has not been recognized after a few days.

## The portal itself

### A page will not load, or something looks wrong

Use the **Retry** button if you see one. If the page is still broken, sign out and back in, then try another browser. If it keeps happening, tell the board what you were doing and what you saw, and include the time.

### I cannot find something in the menu

Some menu items depend on your role. See [The Member Portal Home Page and Menu](/digital-makerspace/members/home-and-navigation).

*Last reviewed: October 2026*

## Eventbrite Slack messages

For missing announcements or **Ticket availability unavailable**, see
[Event announcement troubleshooting](/digital-makerspace/slack/event-announcements#troubleshooting).
