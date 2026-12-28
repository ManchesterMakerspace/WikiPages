---
title: Billing Options
description: How to setup billing options in digital makerspace
published: true
date: '2019-09-26T12:04:51.976Z'
tags: []
editor: markdown
dateCreated: '2019-09-26T12:04:45.111Z'
---

<h1>Billing Options</h1>
<p>Billing Options are how members pay for things. Think of them as pre-made invoices that members can choose from, such as a membership term or a rental. Options that are attached to a <strong>Billing Plan</strong> create recurring subscription payments. Billing Plans are created in Braintree, so it is strongly suggested that you only create Billing Options that are attached to a plan.</p>
<h2>Billing Central</h2>
<p>Open Billing Central from the portal menu by choosing <strong>Billing</strong>. Only admins and board members see it. The top of the page shows counts: number of members, new members in the prior 30 days, members on a subscription, members with payment methods expiring this month, past due invoices, and refunds pending. Below are four tabs:</p>
<ul>
  <li><strong>Billing Options</strong>: the options members choose from (this page).</li>
  <li><strong>Subscriptions</strong>: see and cancel subscriptions. See <a href="/digital-makerspace/admin/subscriptions">Subscriptions</a>.</li>
  <li><strong>Transactions</strong>: review and refund payments. See <a href="/digital-makerspace/admin/transactions">Transactions</a>.</li>
  <li><strong>Outstanding Invoices / Dues</strong>: everything currently owed. See below.</li>
</ul>
<h2>The Billing Options tab</h2>
<p>The table lists each option with its name, description, billing frequency (in months), amount and status. The <strong>Promotion</strong> column says <strong>Yes</strong> or <strong>No</strong>. Tick a row to enable <strong>Edit Billing Option</strong> and <strong>Delete Billing Option</strong>. <strong>Create Billing Option</strong> is always available.</p>
<p>Members see membership options when they <a href="/digital-makerspace/sign-up">sign up</a> or change their subscription in their <a href="/digital-makerspace/manage-membership">account settings</a>. Rental options are chosen per rental type. See <a href="/digital-makerspace/admin/rentals">Rental Management</a>.</p>
<h2>Create a billing option</h2>
<h3>Step 1: make the plan in Braintree (only if it does not exist yet)</h3>
<ol>
  <li>Log in to <a href="https://www.braintreegateway.com/login">Braintree</a> using the “Login with PayPal” option.</li>
  <li>Select “Subscriptions” from the top navigation and “Plans” underneath once Subscriptions loads.</li>
  <li>Click the <strong>New Plan</strong> button to open the create form.</li>
  <li>Fill out the Plan ID as a series of hyphenated words. <strong>Important:</strong> include “membership” in the ID of a membership plan (for example monthly-membership-subscription), or “rental” in the ID of a rental plan (for example quarterly-locker-rental-subscription).</li>
  <li>Fill out the rest of the details, including payment and billing cycle, then click create. The next time you open the Billing Option form, the plan is in the list.</li>
  <li>To create a discount for the plan, select AddOns/Discounts from the sub-navigation next to Subscriptions, click “New Discount” at the bottom left, and fill out the amount. <strong>Important:</strong> include “membership” in the discount ID (for example monthly-membership-discount).</li>
</ol>
<h3>Step 2: create the option in the portal</h3>
<ol>
  <li>Open Billing Central and the <strong>Billing Options</strong> tab, then click <strong>Create Billing Option</strong>.</li>
  <li>Choose the <strong>Type</strong>: <strong>Membership</strong> or <strong>Rental</strong>.</li>
  <li>Choose the <strong>Billing Plan (optional)</strong> from the list of Braintree plans of that type. If it offers a discount, choose it under <strong>Subscription 10% Discount (optional)</strong>.</li>
  <li>Fill out the <strong>Name</strong>, <strong>Description</strong>, <strong>Amount ($)</strong> and <strong>Length (months)</strong>. Check every field before you save.</li>
  <li><strong>Disable Invoice Option</strong> keeps the option from being offered to members. It is a good way to create several options and then enable them together.</li>
  <li>Use <strong>Expiration Date</strong> only if the option should stop being offered on a date.</li>
  <li>Click <strong>Save</strong>. The option is available to members straight away, unless you disabled it.</li>
</ol>
<figure class="image"><img src="/images/billing/create-billing-option.png" style="width:450px;"></figure>
<h2>Edit or delete a billing option</h2>
<p>Tick the row and click <strong>Edit Billing Option</strong> to change it, or <strong>Delete Billing Option</strong> and confirm. The delete box shows the name, description and amount so you can check you have the right one. Editing or deleting an option does not change subscriptions that are already active.</p>
<h2>Outstanding Invoices / Dues</h2>
<p>This tab lists everything members currently owe, with the member, the type, the due date, the amount and the status. Use <strong>Filters</strong> to narrow the list.</p>
<ul>
  <li><strong>View</strong> opens <strong>Invoice Details</strong>. <strong>Mark as Paid</strong> settles the invoice without a payment through the portal. You are asked to confirm.</li>
  <li>If <strong>Orphaned Only</strong> is available under <strong>Filters</strong>, use it to check orphaned subscription invoices. Confirm that the subscription is already cancelled in Braintree before choosing <strong>Clean Up</strong>. Check the subscription in the dialog. Confirming <strong>Clean Up</strong> removes all unsettled invoices for that subscription and clears the member's subscription fields. Choose <strong>Cancel</strong> to leave them unchanged.</li>
  <li><strong>Delete Invoice</strong> removes the invoice you ticked. The box shows the member, description, amount and due date to confirm.</li>
  <li>To create an invoice, open the member's profile and use <strong>Create New Invoice</strong> on the <strong>Dues</strong> tab. Choose <strong>Membership</strong> or <strong>Rental</strong>, the <strong>Billing Option</strong>, and tick <strong>Apply Discount</strong> if it applies, then click <strong>Save</strong>.</li>
</ul>
<figure class="image"><img src="/images/billing/create-invoice.png" style="width:450px;"></figure>
<p style="text-align:right;"><em>Last reviewed: October 2026</em></p>
