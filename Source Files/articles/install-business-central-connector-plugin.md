---
title: Install the Business Central Connector plugin
description: Learn how to install or update the Business Central Connector plugin in your WordPress webstore, and which WooCommerce Connector features need the plugin.
author: Bryon Burke
product: WooCommerce Connector Help
version: 1.0
audience: external
localization differences: No
date: 12/06/2026
---

<!-- markdownlint-disable MD006 MD007 MD009 MD024 MD025 MD033 MD060 -->
<!--// cspell:ignore  markdownlint allowfullscreen keyframes woocommerce webstore webstores ELEX Polylang Synfynal -->

# Install the Business Central Connector plugin

The Business Central Connector plugin is the webstore side of the WooCommerce Connector. The plugin adds capabilities to your WooCommerce webstore that the WooCommerce application programming interface (API) does not provide. The plugin is free of charge. The WooCommerce Connector features that use the plugin are available as separately purchased modules. Learn more in [Additional paid features](additional-paid-features.md).

> [!NOTE]
> <b>Note</b>:<br>The WordPress plugin directory lists the plugin as <i>Synfynal Connector for Business Central</i>. Business Central and the WooCommerce Connector Help refer to the plugin as the Business Central Connector plugin.

## What the plugin adds to your webstore

The plugin provides the following capabilities:

- Business-to-business (B2B) price lists: The plugin applies the price lists from Business Central to each customer in your webstore. Learn more in [B2B price list sync](b2b-price-list-sync.md).
- Customer groups from Business Central: The plugin stores the customer price group and the customer discount group of each customer.
- Webstore roles for customer specific pricing: Business Central retrieves the available webstore user roles, validates the roles that you enter, and identifies the customers that are eligible for role-based pricing. Learn more in [Customer specific pricing](customer-specific-pricing.md).
- Product translations: When your webstore uses the Polylang plugin and the Multilingual Support module is turned on, the plugin copies product updates from Business Central to the translations of the product.
- Plugin verification: The plugin tells Business Central which features your webstore supports, so that Business Central names a missing plugin or a missing update before an error occurs.

## Features that need the plugin

The following table shows the plugins that each WooCommerce Connector feature needs.

| WooCommerce Connector feature | Plugins that your webstore needs |
|---|---|
| Customer specific pricing (ELEX) | The Business Central Connector plugin and the <b>ELEX WooCommerce Role Based Pricing</b> plugin |
| B2B Price List Sync | The Business Central Connector plugin |
| Multilingual Support (Polylang) | The Business Central Connector plugin and the Polylang for WooCommerce plugin |

Some features require a minimum version of the Business Central Connector plugin. Learn more in [Compatibility and supported versions](system-compatibility-supported-versions.md).

## Update from an earlier version

When your webstore has an earlier version of the plugin, update the plugin instead of deleting the plugin and installing the plugin again. Deleting version 1 removes the customer role data that Business Central relies on.

## Install and update the plugin

The following procedures describe how to install the plugin, open the plugin page from Business Central, update the plugin, and turn on the pricing module in your webstore.

### To install the plugin

1. Verify that your webstore meets the minimum versions of WordPress, PHP, and WooCommerce. Learn more in [Compatibility and supported versions](system-compatibility-supported-versions.md).

1. In WordPress, sign in as an administrator.

1. On the WordPress menu, select <b>Plugins</b> > <b>Add New Plugin</b>.

1. In the search box, enter <i>Synfynal Connector for Business Central</i>.

1. On the plugin from Synfynal, select <b>Install Now</b>, and then select <b>Activate</b>.

1. In Business Central, ensure that <b>Webstore URL</b> is specified on the <b>WooCommerce Connector Setup</b> page. Learn more in [Webstore URL](webstore-url.md).

### To open the plugin page from Business Central

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector feature management</i>, and then select the related link.

   The <b>WooCommerce Connector Feature Management</b> page opens.

1. On the record of the feature that needs the plugin, in <b>Dependency</b>, select <i>Yes</i>.

   The <b>Feature Plugin Links</b> page opens. The page shows the plugin and the minimum version of the plugin.

1. Select the plugin, and then on the action bar, select <b>Open Link</b>.

   The page of the plugin opens on WordPress.org.

### To update the plugin

1. In WordPress, sign in as an administrator.

1. On the WordPress menu, select <b>Plugins</b> > <b>Installed Plugins</b>.

1. On the row of the Business Central Connector plugin, select <b>update now</b>.

### To turn on the pricing module in the webstore

1. In WordPress, on the WordPress menu, select <b>WooCommerce</b> > <b>Settings</b> > <b>Pricing</b>.

1. Select the <b>Enable Pricing module</b> checkbox, and then select <b>Save changes</b>.

## Related information

[Getting started](getting-started.md)  
[B2B price list sync](b2b-price-list-sync.md)  
[Customer specific pricing](customer-specific-pricing.md)  
[Webstore URL](webstore-url.md)  
[Compatibility and supported versions](system-compatibility-supported-versions.md)  

## Feedback

To send feedback about this page, select the following link:

[srdjan@synfynal.com](mailto:srdjan@synfynal.com?subject=Documentation%20Feedback%20Product%20Docs:%20install-business-central-connector-plugin)
