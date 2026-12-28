---
title: Transactions
description: How to manage individual transactions
published: true
date: '2023-03-09T23:17:12.670Z'
tags: []
editor: markdown
dateCreated: '2019-09-26T12:05:50.422Z'
---

<h1>Transactions</h1>
<p>You can review transactions for everyone from Billing Central, or for one member from their profile. For processor transactions you can also log into <a href="https://www.braintreegateway.com/login">Braintree</a> and do the same task there.</p>
<h2>Gift certificates</h2>
<p>Use <strong>Filters</strong> to find <strong>Gift Certificate — Held</strong> or <strong>Gift Certificate — Redeemed</strong>. Choose <strong>View Transaction</strong> to check the GIFT- ID. Each gift contributes $0.00 to the download. Gift redemptions are recorded locally and cannot be refunded or voided through Braintree.</p>
<p><strong>Held until first fob</strong> reserves the certificate until issuance. For <strong>Held for review</strong>, ask an administrator to check the original redemption and household status. Do not issue a second renewal.</p>
<h2>View and refund processor transactions from Billing Central</h2>
<ol>
  <li>Sign in as an admin or board member, choose <strong>Billing</strong> from the portal menu, and open the <strong>Transactions</strong> tab.</li>
  <li>Use <strong>Filters</strong> to narrow the list. You can filter by amount (minimum and maximum), the number of transactions returned, the type (<strong>Sale</strong>, <strong>Credit</strong> or both), whether it was refunded, the start and end dates, the status, and the discount used. <strong>Download Table</strong> saves the list.</li>
  <li>To refund one, tick the row, click <strong>Refund Transaction</strong>, and confirm. The box shows the date and amount so you can check it. <strong>Only transactions that are paid (settled) can be refunded.</strong> A pending transaction can be voided in Braintree, as below.</li>
</ol>
<p>The <strong>Refunds Pending</strong> count at the top of Billing Central shows refund requests members have made and that are waiting for review.</p>
<h2>View and refund one member's transactions</h2>
<ol>
  <li>Open the member's profile and choose the <strong>Payment History</strong> tab.</li>
  <li>The same filters, <strong>Download Table</strong> and <strong>View Transaction</strong> are there.</li>
  <li>Tick the transaction, click <strong>Refund Transaction</strong>, and confirm.</li>
</ol>
<p>Refunds are generally not given. Members who believe they are owed one are told to email the contact address. See <a href="/digital-makerspace/refunds">Payment History and Refunds</a>.</p>
<h2>Void a transaction</h2>
<p>If a member has just paid by mistake, you can void the transaction before it settles. Once it has settled, use a refund instead.</p>
<ol>
  <li>Log into <a href="https://braintreegateway.com">Braintree Gateway</a> with the makerspace's Braintree login.</li>
  <li>Open <strong>Transactions</strong> from the header.</li>
  <li>Search for the transaction. To see everything that can be voided, set the Status filter to “Authorized”, “Submitted For Settlement” and “Settlement Pending”.</li>
  <li>Click the transaction ID to see its details.</li>
  <li>Click the red <strong>Void</strong> button at the top left.</li>
</ol>
<h2>Failed transactions</h2>
<p>Every transaction, successful or not, is announced in the members relations Slack channel (set in Portal Settings; the default is <code>members_relations</code>). The member also gets a private Slack message. For a failure, the message includes the reason. If you are unsure what a status means, see the <a href="https://developers.braintreepayments.com/reference/general/statuses">Braintree transaction status definitions</a>.</p>
<h2>Retry a failed payment</h2>
<ol>
  <li>Log into <a href="https://braintreegateway.com">Braintree Gateway</a>.</li>
  <li>Open <strong>Subscriptions</strong> from the header and search for the subscription, with the Status filter on “Past Due”.</li>
  <li>Click <strong>Retry</strong> on the right side of the row.</li>
  <li>Check the details and create a new transaction.</li>
</ol>
<h2>Change the payment method</h2>
<p>You cannot change the payment method on a failed one-time transaction. Void the failed transaction and create a new one. For a failed subscription payment, the member changes the subscription's payment method. See <a href="/digital-makerspace/manage-membership">Manage Membership</a>.</p>
<p style="text-align:right;"><em>Last reviewed: October 2026</em></p>
