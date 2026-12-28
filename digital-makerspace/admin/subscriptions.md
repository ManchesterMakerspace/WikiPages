---
title: Subscriptions
description: How to manage individual subscriptions
published: true
date: '2020-01-22T14:11:01.694Z'
tags: []
editor: markdown
dateCreated: '2019-09-26T12:06:44.545Z'
---

<h1>Subscriptions</h1>
<p>If the portal has any problem, you can log into <a href="https://www.braintreegateway.com/login">Braintree</a> and do the same task there.</p>
<h2>View and cancel subscriptions</h2>
<p>Subscriptions cannot be paused. They can only be cancelled, and a cancelled subscription cannot be recovered.</p>
<ol>
  <li>Sign in as an admin or board member, choose <strong>Billing</strong> from the portal menu, and open the <strong>Subscriptions</strong> tab.</li>
  <li>The table lists each subscription with its member, type, amount, status and next billing date. It can take a while to load.</li>
  <li>Use <strong>Filters</strong> to narrow it by the subscription's end date, its <strong>status</strong> (Active, Canceled, Past Due, Pending or Expired), and its <strong>billing plan</strong> (membership plans or rental plans).</li>
  <li>To cancel one, tick its row, click <strong>Cancel Subscription</strong>, and confirm.</li>
</ol>
<p>A member's own subscription also appears on their profile. The <strong>Manage Subscription</strong> and <strong>View in Braintree</strong> links there open the portal's subscription screen and the subscription in Braintree. Members can cancel their own subscription or change its payment method in their account settings. See <a href="/digital-makerspace/manage-membership">Manage Membership</a>.</p>
<h2>Failed subscription payments</h2>
<p>Braintree tries failed subscription payments again automatically. When this page was written, it resubmitted after 2 days and then retried every 5 days until the payment worked or the subscription was cancelled. Check Braintree if you need to see the current schedule.</p>
<p>Every subscription payment, successful or not, is announced in the members relations Slack channel (set in Portal Settings; the default is <code>members_relations</code>). The member also gets a private Slack message. For a failure, the message includes the reason. If you are unsure what a status means, see the <a href="https://developers.braintreepayments.com/reference/general/statuses">Braintree transaction status definitions</a>.</p>
<h2>Retry a subscription payment by hand</h2>
<ol>
  <li>Log into <a href="https://braintreegateway.com">Braintree Gateway</a> with the makerspace's Braintree login.</li>
  <li>Open <strong>Subscriptions</strong> from the header.</li>
  <li>Search for the subscription. To see everything that can be retried, set the Status filter to “Past Due”.</li>
  <li>In the results, click the subscription ID to see its transactions.</li>
  <li>Click <strong>Retry Charge</strong> at the top left to resubmit the payment.</li>
</ol>
<h2>Change a payment method</h2>
<p>When a member changes their subscription's payment method, the next payment attempt uses the new one. See <a href="/digital-makerspace/manage-membership">Manage Membership</a>.</p>
<p style="text-align:right;"><em>Last reviewed: October 2026</em></p>
