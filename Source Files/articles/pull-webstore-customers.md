---
title: Pull customer data from the webstore
description: Learn how to configure the pull of customer data from your webstore to Business Central.
author: Bryon Burke
product: WooCommerce Connector Help
version: 1.0
audience: external
localization differences: No
date: 12/06/2026
---

<!-- markdownlint-disable MD006 MD007 MD009 MD024 MD025 MD033 MD060 -->
<!--// cspell:ignore  markdownlint allowfullscreen keyframes webstore woocommerce autoplay -->

# Pull customer data from the webstore

You can configure the WooCommerce Connector to control how customer data is pulled from your webstore into Business Central during a customer synchronization. To control which customers the WooCommerce Connector retrieves based on their webstore role, learn more in [Customer role filter](customer-role-filter.md).

## To configure how customer data is pulled from your webstore to Business Central during a customer synchronization

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>Edit</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the <b>Synchronization</b> FastTab, under <b>Pull Data From Webstore</b>, in <b>Customers</b>, specify one of the following options:
     - <i>All</i> : Synchronize all customer records from your webstore to Business Central.
     - <i>Mapped Only</i> : Synchronize customer records from your webstore to Business Central where the customer has the <b>Webstore Customer</b> checkbox selected in Business Central.
     - <i>None</i> : Do not synchronize customer records from your webstore to Business Central.

## Demo video

<iframe width="350" height="197" loading="lazy" src="media/videos/pull-webstore-customers/pull-webstore-customers.html" title="Pull customer data from the webstore"  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen style="border:1px solid; border-color:#0a0a0a;box-shadow:5px 5px 5px -5px #0a0a0a;border-radius:7px;margin-block-start:1em"></iframe>

## Related information

[Customers](customers.md)

## Feedback

To send feedback about this page, select the following link:

[srdjan@synfynal.com](mailto:srdjan@synfynal.com?subject=Documentation%20Feedback%20Product%20Docs:%20pull-webstore-customers)
