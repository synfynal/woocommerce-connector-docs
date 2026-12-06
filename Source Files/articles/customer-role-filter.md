---
title: Customer role filter
description: Learn how to specify the webstore role of the customers that the WooCommerce Connector retrieves from your webstore.
author: Bryon Burke
product: WooCommerce Connector Help
version: 1.0
audience: external
localization differences: No
date: 12/06/2026
---

<!-- markdownlint-disable MD006 MD007 MD009 MD024 MD025 MD033 MD060 -->
<!--// cspell:ignore  markdownlint allowfullscreen keyframes webstore woocommerce -->

# Customer role filter

The WooCommerce Connector provides the capability to specify the role of the customers that the WooCommerce Connector retrieves from your webstore. The WooCommerce Connector applies the filter when it pulls customers from your webstore to Business Central. Learn more in [Pull customer data from the webstore](pull-webstore-customers.md).

By default, <b>Customer Role Filter</b> is set to <i>customer</i>. The WooCommerce Connector then retrieves only the webstore users that have the <i>customer</i> role.

You can specify one of the default roles: <i>administrator</i>, <i>author</i>, <i>contributor</i>, <i>customer</i>, <i>editor</i>, <i>shop_manager</i>, or <i>subscriber</i>. To retrieve customers that have a default role and customers that have a custom role, specify <i>all</i>.

## To configure the customer role filter

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>Edit</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the <b>Customers</b> FastTab, in <b>Customer Role Filter</b>, specify the role of the customers that you want the WooCommerce Connector to retrieve from your webstore.

## Related information

[Customers](customers.md)

## Feedback

To send feedback about this page, select the following link:

[srdjan@synfynal.com](mailto:srdjan@synfynal.com?subject=Documentation%20Feedback%20Product%20Docs:%20customer-role-filter)
