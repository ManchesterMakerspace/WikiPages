---
title: Register Member
description: How admins can register a member in the digital makerspace
published: true
date: '2020-06-10T02:32:22.476Z'
tags: []
editor: markdown
dateCreated: '2019-09-26T12:02:09.865Z'
---

<h1>Register a member</h1>
<p>There are 2 ways for members to register with the Makerspace. Administrators can manually register a member, or members can <a href="/digital-makerspace/sign-up">register themselves</a> and an admin adds their key fob afterwards.</p>
<h2>Manually registering a member</h2>
<ol>
  <li>Grab a registration packet from the “Member Contracts” wooden box on the lobby wall. This should include an orientation packet. The parking sticker is in the same place as the key fobs in the filing cabinet. If we are low on any of these, print or request more.</li>
  <li>In person, ask the new member to review and sign the Member Contract. This is a good time to check the member's ID. The member must have some form of ID that verifies their name and address. Combinations of different forms of ID are acceptable. If the member does not have any form of ID, <strong>you may not issue them a key</strong>; they must return at a later date before being granted a key.</li>
  <li>Get a new key fob from the filing cabinet. Notify the board if we are low on key fobs (fewer than 10 remaining).</li>
  <li>Scan the new fob at the front door. The scanner should blink red when it is done.</li>
  <li>Sign in to <a href="https://members.manchestermakerspace.org">members.manchestermakerspace.org</a> as an admin user.</li>
  <li>Open the portal menu and choose <strong>Members</strong>.</li>
  <li>Click <strong>Create New Member</strong> at the top. Fill out the member's details, set the <strong>Status</strong> and <strong>Role</strong>, and tick <strong>Member Contract Signed?</strong> to show they signed the Member Contract. The email address entered here is used to invite the member to Slack and Google Drive. The optional source question includes dated public events, the existing choices, <strong>Other</strong> with free text, <strong>I don’t know / don’t care to say</strong>, and <strong>Referral from Member</strong> with a member-name field. Open House events are omitted. Detail answers are limited to 100 characters; leaving the question blank is allowed.</li>
  <li>Click <strong>Save</strong>. You are taken to the new member's profile.</li>
  <li>If you have not already, confirm the member's ID. The member must have some form of ID that verifies their name and address. The key fob form shows the address from the member's record, and the address on their ID must match it exactly.</li>
  <li>On the profile, click <strong>Register Fob</strong> to open the <strong>Register New Fob</strong> form.</li>
  <li>Click <strong>Import New Key</strong>. This replaces the red <strong>No Card Found</strong> message with the fob's unique number. If the number does not appear, scan the fob at the front door again. For repeated problems importing a fob, check the #doorboto-private Slack channel for scanning issues or contact support. On an Android phone you can also use the <strong>Scan NFC</strong> menu item instead.</li>
  <li>Click <strong>Submit</strong> to return to the profile. The <strong>Register Fob</strong> button now says <strong>Replace Fob</strong>, which shows the key is registered.</li>
  <li>Click <strong>Renew</strong> to open the renewal form. Choose the term (1, 3, 6 or 12 months), select a <strong>Renewal reason</strong> and click <strong>Submit</strong>. If the member is on the Household plan, see <a href="#household-memberships">Household memberships</a> below.</li>
  <li>The membership is now active and the key is registered. Give the key to the member and have them try it at the front door to make sure it works. Give them a parking sticker. If a member needs a replacement sticker, they should ask in the Slack #Parking channel.</li>
  <li>Give them an orientation of the space. You are shaping how comfortable someone is going to be using the space. Make sure they understand where the lights are and our policy around the fire door. Double check what their needs will be in the space and see if it is necessary or possible to help them reach their checkout goals or find the resources they need.</li>
</ol>
<p>On the member's profile, the <strong>Slack Provisioning</strong> and <strong>Google Drive Access</strong> lines show where their invitations stand. Google Drive access is set up once the member has a future expiration date and a usable fob. The <strong>Drive</strong>, <strong>Block Drive</strong> and <strong>Slack</strong> buttons manage them by hand if needed.</p>
<h2 id="renewal-reason">Renewal reason</h2>
<p>Choose a reason whenever you renew a membership or change the expiration in <strong>Edit</strong>, including the first date or a shorter term. Choose <strong>Manual renewal</strong> for time added outside invoicing, <strong>Complimentary membership</strong> for free time, <strong>Class membership</strong> for time included with a class, <strong>Nonmember access</strong> for access without membership, or <strong>Date correction</strong> to fix an error. For <strong>Other</strong>, enter a brief explanation for the admin and board audit log.</p>
<h2 id="gift-certificate">Renew with a gift certificate</h2>
<p>Admins and Board members can redeem a gift for an individual membership. Verify the certificate and the number of months first. The portal checks for previous use only.</p>
<ol>
  <li>Choose the member in <strong>Members</strong> or open their profile. Select <strong>Renew</strong>, then <strong>Gift Certificate</strong> under <strong>Renewal reason</strong>. This option is unavailable for households.</li>
  <li>In <strong>Gift Certificate Number or last 5 of transaction ID</strong>, enter the certificate number or the last five characters of the transaction ID. Use 1–64 letters or digits. Keep leading zeros and omit the GIFT- prefix. Capitalization does not matter.</li>
  <li>Select 1, 3, 6 or 12 months and choose <strong>Submit</strong>. Check <strong>Payment History</strong> for the $0.00 gift. A member without a fob gets the time and paid months when the first fob is issued.</li>
</ol>
<p>A held gift blocks <strong>Delete Account</strong> even if the member has no expiration date or open invoice. Check <strong>Payment History</strong> before cleaning up a duplicate account.</p>
<p>For an already redeemed message, check <a href="/digital-makerspace/troubleshooting#gift-certificates">Gift certificates</a> before trying again. A gift leaves existing subscription billing unchanged.</p>

<h2 id="how-they-found-us">How a member found us</h2>
<p>When someone signs up themselves, they are asked <strong>How did you hear about us?</strong>. Their answer shows on their profile as <strong>How they found us</strong>. Only admins and board members see it. It is used to see how many members come over from classes and from referrals.</p>
<p>To correct or add it, open the member's profile and click <strong>Edit</strong>. Change <strong>How they found us</strong>. The <strong>Class name</strong> box appears for <em>I took a class</em>. For <em>A friend or member told me</em>, the box holds the name the member typed, and a search lets you <strong>link the member who referred them</strong>. The profile then shows <strong>Referred by</strong> with a link to that member. Changing the answer to something else clears the class name and the link. These changes are recorded in the <a href="/digital-makerspace/admin/audit-log">audit log</a>.</p>
<h2 id="email-changes">When a member's email changes</h2>
<p>Changing a member's email on their profile moves their Google Drive access to the new address automatically. Slack needs a step. The member's Slack indicator turns red, with the reason in its tooltip, and the members relations Slack channel gets a message naming the old and new address.</p>
<p>Ask the member to change their email in Slack as well, in Slack's account settings, and to confirm the link Slack sends to the new address. That keeps their existing Slack account, and the indicator should turn green after the next sync. Check the indicator before doing anything else.</p>
<p>If the member does not change it in Slack, click the <strong>Slack</strong> button on their profile. This <strong>deactivates their old Slack account</strong> and sends a new invitation to the new address, which the member accepts from their email. Do not click it if the member has already changed their email in Slack and the indicator is green or still updating: it can deactivate the account they just updated. If a member deliberately uses a different email in Slack from the one on their membership, check with an admin before clicking <strong>Slack</strong>.</p>
<h2 id="household-memberships">Household memberships</h2>
<p>The Household plan covers two adults who live at the same address. The portal does not set the household up by itself, so staff create it when the first adult is onboarded.</p>
<p>When you open the profile of a member who pays the household rate but has no household yet, a yellow <strong>Household setup needed</strong> banner appears at the top of the profile. When you register their fob or renew them, a warning message repeats the reminder, and a message is posted to the members relations Slack channel with a link to the profile. Only admins and board members see the banner and message. Members never see them.</p>
<ol>
  <li>Open the paying member's profile and click <strong>Create Household</strong>. The banner goes away once the household exists.</li>
  <li>Choose <strong>Manage Household</strong>, then <strong>Add Secondary Member</strong>, and search for the second adult.</li>
  <li>Select them and confirm. The second adult needs their own member account with the same street address and postal code as the paying member, and should not also have their own subscription.</li>
</ol>
<p>If the second adult has no account yet, register them first (steps above), then add them to the household. Use <strong>Manage Household</strong> to remove a second adult or dissolve the household later.</p>
<h2>Member self-registration</h2>
<p>Resource Managers, Board and Admins can review imported event attendance in the profile's <strong>Eventbrite</strong> tab. Matching uses the attendee email, not just the purchaser email. Old refunded records may also appear. Imports do not grant membership or access. See <a href="/digital-makerspace/resource-managers/eventbrite">Eventbrite records</a>.</p>
<ol>
  <li>Members go to members.manchestermakerspace.org and choose <strong>Sign Up</strong>. See <a href="/digital-makerspace/sign-up">Sign Up</a> for what they do.</li>
  <li>Once the member has signed up and signed the Member Contract, sign in to the portal as an admin user.</li>
  <li>Open the portal menu and choose <strong>Members</strong>.</li>
  <li>Use the search box above the table to find the member by name or email. Partial searches work, which helps when a full search shows no results. If you cannot find them, check the <strong>View only current members</strong> filter above the table.</li>
  <li>Click the member's name to open their profile.</li>
  <li>Complete the steps from “confirm the member's ID” above to register a key, start their membership and give them an orientation.</li>
</ol>
<p style="text-align:right;"><em>Last reviewed: October 2026</em></p>
