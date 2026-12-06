---
title: Push customer data to the webstore
description: Learn how to configure the push of customer data from Business Central to your webstore.
author: Bryon Burke
product: WooCommerce Connector Help
version: 1.0
audience: external
localization differences: No
date: 12/06/2026
---

<!-- markdownlint-disable MD006 MD007 MD009 MD024 MD025 MD033 MD060 -->
<!--// cspell:ignore  markdownlint allowfullscreen keyframes webstore woocommerce autoplay -->

# Push customer data to the webstore

You can configure the WooCommerce Connector to control how customer data is pushed from Business Central to your webstore during a customer synchronization.

When <b>Require Customer Credentials</b> is turned off, which is the default, WooCommerce generates any missing username and password for a customer when the WooCommerce Connector creates the customer in your webstore. Learn more in [Webstore customer credentials](webstore-customer-credentials.md) and [Require customer credentials](require-customer-credentials.md).

## To configure how customer data is pushed from Business Central to your webstore during a customer synchronization

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>Edit</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the <b>Synchronization</b> FastTab, under <b>Push Data to Webstore</b>, in <b>Customers</b>, specify one of the following options:
     - <i>Mapped Only</i> : Synchronize mapped customer records from Business Central to your webstore.
     - <i>None</i> : Do not synchronize customer records from Business Central to your webstore.

## Demo video

<iframe width="350" height="197" loading="lazy" src="media/videos/push-webstore-customers/push-webstore-customers.html" title="Push customer data to the webstore"  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen style="border:1px solid; border-color:#0a0a0a;box-shadow:5px 5px 5px -5px #0a0a0a;border-radius:7px;margin-block-start:1em"></iframe>

## Feedback

To send feedback about this page, select the following link:

[srdjan@synfynal.com](mailto:srdjan@synfynal.com?subject=Documentation%20Feedback%20Product%20Docs:%20push-webstore-customers)
