---
title: Webstore customer credentials
description: Learn how WooCommerce generates a missing username and password for a webstore customer, and how to specify the credentials manually.
author: Bryon Burke
product: WooCommerce Connector Help
version: 1.0
audience: external
localization differences: No
date: 12/06/2026
---

<!-- markdownlint-disable MD006 MD007 MD009 MD024 MD025 MD033 MD060 -->
<!--// cspell:ignore  markdownlint allowfullscreen keyframes webstore woocommerce -->

# Webstore customer credentials

By default, a customer does not need a username and a password in Business Central to be a webstore customer. When you leave <b>Username</b> or <b>Password</b> blank on the <b>Webstore Customer Mapping</b> page, WooCommerce generates the missing value when the WooCommerce Connector creates the customer in your webstore.

This behavior applies when <b>Require Customer Credentials</b> is turned off, which is the default. When <b>Require Customer Credentials</b> is turned on, a customer needs both a username and a password before you can select the customer as a webstore customer. Learn more in [Require customer credentials](require-customer-credentials.md).

Each customer needs an email address that no other webstore customer uses.

## Credentials that WooCommerce generates

WooCommerce generates the following values:

- Username: WooCommerce builds the username from the first name and the last name of the customer, for example <i>john.smith</i>. When the customer has no name, WooCommerce uses the email address of the customer.
- Password: WooCommerce creates a random password. The customer receives the WooCommerce <i>New account</i> email, which contains a link for setting a password. WooCommerce sends this email only when the email is turned on in WooCommerce.

WooCommerce generates only the value that is missing. When a customer has a username but no password, WooCommerce keeps the username and creates the password. When a customer has a password but no username, WooCommerce keeps the password and creates the username.

After the WooCommerce Connector creates the customer in your webstore, the username that WooCommerce generated appears in <b>Username</b> for the customer in Business Central. The password does not appear in Business Central.

## Credentials that you specify

You can specify a username and a password for a customer manually. After a customer exists in your webstore, you cannot change the username of the customer.

## Credentials that are required

The <b>Require Customer Credentials</b> setting controls whether a customer must have a username and a password before you can select the customer as a webstore customer. Learn more in [Require customer credentials](require-customer-credentials.md).

## Related information

[Customers](customers.md)

## Feedback

To send feedback about this page, select the following link:

[srdjan@synfynal.com](mailto:srdjan@synfynal.com?subject=Documentation%20Feedback%20Product%20Docs:%20webstore-customer-credentials)
