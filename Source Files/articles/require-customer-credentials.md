---
title: Require customer credentials
description: Learn how to specify whether a customer must have a username and a password in Business Central before you can select the customer as a webstore customer.
author: Bryon Burke
product: WooCommerce Connector Help
version: 1.0
audience: external
localization differences: No
date: 12/06/2026
---

<!-- markdownlint-disable MD006 MD007 MD009 MD024 MD025 MD033 MD060 -->
<!--// cspell:ignore  markdownlint allowfullscreen keyframes webstore woocommerce -->

# Require customer credentials

The WooCommerce Connector provides the capability to specify whether a customer must have a username and a password in Business Central before you can select the customer as a webstore customer.

The <b>Require Customer Credentials</b> toggle applies to one webstore. By default, <b>Require Customer Credentials</b> is turned off.

The toggle has the following effect:

- Turned on: A customer needs both a username and a password before you can select the <b>Webstore Customer</b> checkbox for the customer on the <b>Webstore Customer Mapping</b> page.
- Turned off: You can select the <b>Webstore Customer</b> checkbox for a customer that has no username and no password. WooCommerce generates the missing values when the WooCommerce Connector creates the customer in your webstore. Learn more in [Webstore customer credentials](webstore-customer-credentials.md).

When <b>Require Customer Credentials</b> is turned on and you select the <b>Webstore Customer</b> checkbox for a customer that has no username or no password, a message like the following appears:

<i>User name and password are required to enable customer 30000 School of Fine Art as webstore customer.</i>

## To configure whether customers require credentials

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>Edit</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the <b>Customers</b> FastTab, turn the <b>Require Customer Credentials</b> toggle on or off.

## Related information

[Customers](customers.md)

## Feedback

To send feedback about this page, select the following link:

[srdjan@synfynal.com](mailto:srdjan@synfynal.com?subject=Documentation%20Feedback%20Product%20Docs:%20require-customer-credentials)
