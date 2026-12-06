---
title: Customer mapping
description: Learn how to map customers between your webstore and Business Central, and how WooCommerce generates a missing username and password.
author: Bryon Burke
product: WooCommerce Connector Help
version: 1.0
audience: external
localization differences: No
date: 12/06/2026
---

<!-- markdownlint-disable MD006 MD007 MD009 MD024 MD025 MD033 MD060 -->
<!--// cspell:ignore  markdownlint allowfullscreen keyframes woocommerce webstore autoplay -->

# Customer mapping

The WooCommerce Connector provides the capability to map the specific customers that you want to synchronize between your webstore and Business Central. Customer mapping ensures that customer data appears in both platforms and that unnecessary duplicates are not created.

To assist with customer mapping, the WooCommerce Connector includes a suggest customer mapping feature that automatically maps customers between your webstore and Business Central based on their names. Learn more in [Suggest customer mapping](suggest-customer-mapping.md).

By default, a customer does not need a username and a password in Business Central to be mapped. When <b>Require Customer Credentials</b> is turned off and you leave <b>Username</b> or <b>Password</b> blank, WooCommerce generates the missing value when the WooCommerce Connector creates the customer in your webstore. Learn more in [Webstore customer credentials](webstore-customer-credentials.md) and [Require customer credentials](require-customer-credentials.md).

## To map customers

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If you have multiple setups, select the one for which you want to map customers, and then on the action bar, select <b>Manage</b> > <b>View</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the action bar, select <b>Data</b> > <b>Webstore Customer Mapping</b>.

   The <b>Webstore Customer Mapping</b> page opens.

1. For each Business Central customer that you want to appear in your webstore, perform the following steps:
   <ol type="a">
    <li><p>In <b>Username</b>, specify the customer's username. This field is required only when <b>Require Customer Credentials</b> is turned on.</p></li>
    <li><p>In <b>Password</b>, specify the customer's password. This field is required only when <b>Require Customer Credentials</b> is turned on.</p></li>
    <li><p>Select the <b>Webstore Customer</b> checkbox.</p>
      <p>During synchronization, the WooCommerce Connector creates the customers in your webstore.</p>
      <p>If a customer in Business Central was previously mapped to a WooCommerce customer, the WooCommerce Connector synchronizes that record instead.</p></li>
    <li><p>To map a Business Central customer to an existing customer in your webstore, in <b>Webstore ID</b>, specify the respective Webstore ID.</p></li>
   </ol>

## Demo video

<iframe width="350" height="197" loading="lazy" src="media/videos/customer-mapping/customer-mapping.html" title="Customer mapping"  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen style="border:1px solid; border-color:#0a0a0a;box-shadow:5px 5px 5px -5px #0a0a0a;border-radius:7px;margin-block-start:1em"></iframe>

## Related information

[Set up the WooCommerce Connector](set-up-woocommerce-connector.md)  
[Customers](customers.md)  

## Feedback

To send feedback about this page, select the following link:

[srdjan@synfynal.com](mailto:srdjan@synfynal.com?subject=Documentation%20Feedback%20Product%20Docs:%20customer-mapping)
