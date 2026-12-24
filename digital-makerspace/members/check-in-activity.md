---
title: Check-In Activity
description: "See when your key fob or card was used at the door, including scans that were refused, and how approvers and admins view it."
published: true
date: 2026-10-23T16:00:00.000Z
tags: portal, members, access, fob
editor: markdown
dateCreated: 2026-10-23T16:00:00.000Z
---

# Check-In Activity

The **Check-In Activity** tab shows when your key fob or card was scanned at the makerspace door, and any scans that were refused. Use it to check that your fob works, to see whether someone else used it, or to find out why you were turned away.

## See your own activity

1. Open **My Profile** from the portal menu.
2. Choose the **Check-In Activity** tab.
3. Under **Time Period (Weeks)**, choose how far back to look, from 1 to 12 weeks. The default is 1 week.

The list shows the newest scans first. For each one you see the **Timestamp**, the **Validity** of the scan and the **Location**. A dash means the door did not record that detail. If nothing was scanned in the period, the page says "No check-in activity found for the selected time period."

Scans include both successful entries and refused ones. If a scan was refused, the validity column is the first place to look. If you still cannot get in, see [Troubleshooting](/digital-makerspace/troubleshooting).

## At the entrance display

The **Scan fob below for personalized recommendations** box can appear anywhere on the public board. Tap your fob on the reader below the display to open your personal agenda.

When today’s date is visible on WelcomePi, it turns **blue** as the reader detects your tap. **Red** means the kiosk couldn’t accept or verify the card. The date returns to its usual color when the screen redraws. This feedback applies only to the reader beside the display.

On the public board and list and activity cards, the workshop symbols opposite the title show the latest occupancy sensor readings. An active shop displays colored artwork. The background fades as readings age, and a cleared shop returns to monochrome. Tool Discovery, your greeting, agenda and details use the full screen. The lamps return with the latest readings when your visit ends.

When you check in at a door configured to welcome members on this kiosk, or tap your fob on the reader beside the display, WelcomePi greets you with your first name in large letters. If the door sends your name first, the display shows it immediately. Once the kiosk receives your fob’s card ID for the check-in and verifies your membership, the kiosk adds “Member through” and your expiration date below your name. Your agenda opens automatically when it has data to show (or finishes loading an empty agenda) and the large welcome has been visible for at least three seconds. If only your name appears, tap your active fob on the kiosk reader to open your agenda. The door reader records your arrival. A local tap controls the display. The kiosk logs the member name and reader location for recognized scans.

**Your reservations** covers the station’s configured lookahead (eight hours by default), including time already underway. Pending and unpaid reservations carry a label. **Volunteer opportunities** shows work you can claim worth at least the configured minimum (one point by default). Tasks restricted to today's weekday get the first two places when available. After a local tap, **Checkout Requests** replaces volunteer opportunities when your assigned shops or tools have requests you can approve. Members who checked in during the past three hours come first, newest arrival first. Remaining requests appear oldest first, as space allows. Admins get a maroon local agenda with system uptime, IPv4 addresses on active non-loopback interfaces and the script update time. Space permitting, the screen also shows today's Eventbrite classes and a QR code for the portal Home page.

**Everyone near the screen can see your personal information if you open it.** Your first tap on the reader beside the display opens your local agenda. Lift the fob between taps. Whenever another personal screen is available, the **Tap Again** box shows your current page count, such as **1/2** or **2/3**. Every two seconds it switches between the count and **Tap for More** in bright red. Tap the same fob during either message to advance. On a three-screen visit, the second tap opens **Checkouts Requested** and **Checkouts Held**, sorted by shop. Your open requests include tool groups. The third tap opens your details. Admins, Resource Managers and assigned checkout approvers see **1/2** and reach details on tap two. Board members without assignments see all three screens. If The Ledger has a current paragraph for you, **Suggested next steps** appears on your details screen. With room to spare it also appears on your first local agenda without another tap. It never appears on a door greeting or the public board. Ledger participants see it with their character sheet and current avatar or rank icon. The avatar is centered vertically along the right edge inside the screen margins. On small displays it shrinks to fit beside the text. Other members see the suggestion first, then the text of kudos they have received, including private messages, followed by their current tool checkouts. If you have no kudos to display, the screen explains how to thank someone with `/kudos` in Slack. You can privately request the paragraph with `/ledger suggestions` in Slack. Future changes edit that DM. Use `/ledger suggestions stop` to stop DM updates. Use `/ledger preferences` to exclude your own recent posts in joined public and private channels from recommendations. The last screen has no Tap Again box. Tap once more to clear your details.

A different local fob starts its owner's welcome immediately. On the details screen you have 30 seconds before a waiting arrival with a verified fob takes over. A name-only arrival leaves your details on screen. After two minutes without a qualifying scan, the display returns to the five most recently checked-in members from the past 16 hours, lifetime volunteer point leaders, **Volunteer Opportunities**, and the portal QR code. Each member appears once at their latest arrival time, including arrivals at doors that do not open a welcome on this kiosk. The board shows the actual minute for the first two hours. At two hours it starts rounding to the nearest 15 minutes, at four hours to the nearest half hour, and at six hours to the nearest whole hour (for example, **10 AM**). After four quiet hours the screen goes dark until the next qualifying scan.

The public board changes colors and moves the portal QR through all four corners to reduce monitor burn-in. The QR can extend past the colored title bar into a clear corner. It stays steady as the lists page, so you can keep your phone aimed at it. A fresh door check-in or a tap on the display's reader brightens a dim board. Greetings, agendas and details stay at normal brightness and use a different layout the next time you open them.

A camera photo with a timestamp can cover the portal QR for 30 seconds. A label such as **Garage 12-07 12:45 EST** gives the camera name when it fits. Smaller tiles show the timestamp alone. The QR returns when the photo expires. A photo first shown on your agenda appears on the LAN board only after the entrance display shows it on the public board.

### Checking in to a reservation

On a station with a reservations stripe, scan your member fob and the **Reservations** card within 30 seconds, in either order. You can check in up to 30 minutes early when your booking is approved and any fee has been paid. A current booking on an overlapping tool or the whole shop can prevent check-in. **You have Checked In** lists each resource and its scheduled end.

Once your booking has started, scan both cards again to finish early. **You have Checked Out** lists the tools or shop and the actual end time. The remaining time becomes available immediately and the booked fee stays the same. A door scan records building entry separately.

The public stripe shows pending in orange and unpaid in red. A bright red start means the member has yet to check in. A bright red end means less than 30 minutes remain.

### Discover a tool

Tap the **Tool Discovery** card on the entrance reader. The map finds a workshop and zooms in on one tool. **Approximate location** means the marker shows a containing cabinet or shelf. If the tool has no pin, you may see only the shop or **Location unavailable**.

The collectible shows the tool's photo or a QR code for its public page. Check the checkout badge, service status, prerequisites and instructions. Extra details change every eight seconds. You have 90 seconds from the time the card appears. Lift and tap the same tag for a different tool. The display returns to the board when you run out of tools.

To keep a copy, **wait until the collectible appears**, then tap your active member fob. You'll receive a Slack DM with the card you saw. If you need a checkout, follow the tool link, sign in and select **Request checkout**. **Card collected!** confirms the send and starts the next tour. Tapping during the map opens your usual welcome. A fresh door check-in or a different tag interrupts the visit.

The **Wildcard** tag chooses one of the ten information screens each time you lift and tap it. It may choose the same one again.

### Using an information card

Tap the information card on the reader beside the entrance display. The Eventbrite card shows ongoing and upcoming events. The tasks card shows volunteer work, descriptions, points and prerequisites. The rates card shows the portal’s current **Membership Options**. The check-ins card lists door visits over the past 24 hours, including repeat visits, with each person’s first name, last initial and local date and time. The reservations card shows bookings in progress and those starting within the configured lookahead across shops. The station’s shops and tools appear first.

Tap **Skills** to open **What Makers Are Learning**. The display checks the past 24 hours for new tool sign-offs. If fewer than four different tools had sign-offs, it looks back seven days and then, if needed, 30 days. You only need to tap once.

Check the heading for the period shown. Lift and tap the same card to see the next longer period among 3, 30, 60 and 90 days. For example, if the first tap shows seven days, the next tap shows 30 days. The **Tap again** hint disappears at 90 days.

Tool names grow with the number of sign-offs and how recently they happened. Sign-offs in the past two hours count extra, especially those in the past 15 minutes. When a new approval arrives while you’re watching, its tool takes first place. For a group approval, the last eligible tool the display hears about takes the lead.

The lead stays through retaps and refreshes until another approval takes over, the checkout is revoked or removed, or your visit ends. The cloud updates automatically after a revocation. A tool can still appear if it has other sign-offs.

Tools from the same workshop appear together in that workshop’s color. When there’s room, the largest letters can be three times as tall as the smallest. If the screen fills, the display shortens names and shows how many additional tools had checkouts.

Tap **Busy Times** to see recorded door check-ins by weekday and local hour. The chart starts with the last 24 hours and fills back through seven days. Tap **Workshop Activity** for two hours of sensor readings by workshop. Darker cells show stronger reported signals.

Tap the impact card for **This Week at the Makerspace**. It shows tool sign-offs, volunteer points, group quests completed, events hosted, kudos granted, tours conducted and new members joined over the past seven days. Only positive, whole-number totals appear. The top of the screen highlights a statistic every minute and explains how to get involved. Kudos appear as a count, including private thanks.

Long lists turn pages automatically. The Tasks card shares the hourly bounty feed and refreshes when a task or event changes. Most other lists refresh every five minutes by default and within 30 seconds of a relevant update. A list stays open for up to 15 minutes. A different card or a new check-in at any door ends it sooner. Tap your member fob to open your own welcome, or tap a different information card to switch lists.

## For admins

Admins can open the tab on a member's profile. For admins it also lists **Additional Details** for each scan, such as the **Card Holder**, plus the validity and location. Use it to help a member whose fob does not work: find their recent scans and read the validity of the refused ones. Open it only for a real need, such as a member asking for help, and do not share what you see with others.

Other members, Resource Managers and approvers see only their own tab.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| No activity shows, but you used the door | Try a longer time period. Then check that your fob is registered to you. |
| Scans are refused | Check your membership is active and your fob is activated, and ask an admin or the board for help. |
| You see "You do not have permission" | You can only open your own tab, unless you are an admin. |

*Last reviewed: October 2026*
