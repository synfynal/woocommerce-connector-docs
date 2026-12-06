---
title: B2B price list sync
description: Learn how to synchronize Business Central sales price lists and customer groups with your webstore by using the B2B Price List Sync module and the Business Central Connector plugin.
author: Bryon Burke
product: WooCommerce Connector Help
version: 1.0
audience: external
localization differences: No
date: 12/06/2026
---

<!-- markdownlint-disable MD006 MD007 MD009 MD024 MD025 MD033 MD060 -->
<!--// cspell:ignore  markdownlint allowfullscreen keyframes woocommerce webstore webstores ELEX Polylang -->

# B2B price list sync

The WooCommerce Connector provides the capability to keep the sales price lists and customer groups of Business Central in sync with your webstore. The business-to-business (B2B) Price List Sync module sends the prices that you maintain in Business Central to your webstore, and the Business Central Connector plugin applies the prices to each customer in the webstore.

> [!NOTE]
> <b>Note</b>:<br>The B2B Price List Sync feature is only available as a separately purchased module. Learn more in [Additional paid features](additional-paid-features.md).

## Select a pricing module

The WooCommerce Connector provides two separate paid options for customer-specific prices.

Select the option that fits your webstore:

- Customer specific pricing: Synchronize item prices between Business Central and your webstore by using the <b>ELEX WooCommerce Role Based Pricing</b> plugin. Learn more in [Customer specific pricing](customer-specific-pricing.md).

- B2B price list sync: Synchronize Business Central sales price lists and customer groups with your webstore by using the Business Central Connector plugin.

You can turn on both modules for the same webstore. However, this configuration is not advised because both modules serve a similar purpose.

## Key benefits

The following list describes the key benefits of this feature:

- One source of prices: Maintain your sales price lists in Business Central and synchronize the lists with your webstore.
- Customer-specific prices: Each customer sees the price that applies to that customer after signing in, on the product page, in the cart, and at checkout.
- Price lists as you keep them in Business Central: A price list can be assigned to all customers, one customer, a customer price group, or a customer discount group. Quantity breaks, line discounts, and starting and ending dates carry over to the webstore.
- Customer groups that follow: The customer price group and the customer discount group of each customer synchronize from Business Central.
- Orders that keep their prices: A placed order keeps the price that the customer was charged. Refunds use the amounts of the order.

## Requirements

B2B price list sync requires the following:

- The B2B Price List Sync paid feature is turned on.
- The new sales pricing experience is turned on in Business Central.
- The Business Central Connector plugin, version 2.0.0 or later, is installed and active in your webstore. Learn more in [Install the Business Central Connector plugin](install-business-central-connector-plugin.md).
- The pricing module of the plugin is turned on in your webstore. Learn more in [Install the Business Central Connector plugin](install-business-central-connector-plugin.md).
- Your webstore uses WooCommerce 8.0 or later. Learn more in [Compatibility and supported versions](system-compatibility-supported-versions.md).

## How synchronization works

When the <b>Price Lists</b> field under <b>Push Data to Webstore</b> is set to <i>Mapped Only</i>, the WooCommerce Connector pushes the price lists that you select on the <b>Webstore Price List Mapping</b> page.

Before the WooCommerce Connector pushes a price list, the WooCommerce Connector pushes the following records in the same synchronization:

1. The item discount groups, the customer price groups, and the customer discount groups.
1. The customer price group and the customer discount group of each customer that is mapped to the webstore.

The webstore rejects a price list that refers to an unknown group, so the groups are prerequisites for price lists.

When the <b>Price Lists</b> field under <b>Pull Data from Webstore</b> is set to <i>All</i>, the WooCommerce Connector pulls the price lists that are created in the webstore.

For each price list that Business Central does not yet have, the WooCommerce Connector performs the following actions:

- Creates a sales price list. The code of the price list comes from the number series that is specified in <b>Price List Nos.</b> on the <b>Sales & Receivables Setup</b> page.
- Creates the lines of the price list.
- Creates an item discount group, a customer price group, or a customer discount group for each group code that Business Central does not yet have. The name of the group in the webstore becomes the description of the group in Business Central.
- Skips a line when the item, the item variant, or the customer of the line is not mapped to Business Central. The reason appears in <b>Last Sync. Error</b> on the <b>Webstore Price List Mapping</b> page.

When you specify a pull synchronization start date for price lists, the WooCommerce Connector pulls the price lists that changed in the webstore from that date. The WooCommerce Connector uses the start date until the first successful pull of price lists.

The following behavior also applies:

- Price lists synchronize together with items, in the same job that synchronizes items. No additional job queue entry is required.
- A price list that is assigned to a customer, and the group membership of a customer, depend on the customer synchronization. When the customer is not yet mapped to the webstore, the WooCommerce Connector skips the price list, shows the reason in <b>Last Sync. Error</b>, and tries again in the next synchronization.
- When a price list did not change in Business Central, the WooCommerce Connector does not send the price list again. A change that the WooCommerce Connector pulled from the webstore is not pushed back.
- A price list that Business Central sent is mastered in Business Central. The next synchronization overwrites the changes that you make to the price list in the webstore, including the price rules that you add to the price list in the webstore.
- The <b>Defines</b> field of a price list line determines what the WooCommerce Connector sends for the line: a price, a discount, or both when <b>Defines</b> is <i>Price & Discount</i>.
- The <b>Allow Line Disc.</b> field of a price list and of a price list line synchronizes to the webstore.
- When you clear the customer price group or the customer discount group of a customer in Business Central, the WooCommerce Connector clears the group of the customer in the webstore.
- When you use product variations as items, each product variation is a separate item in Business Central, and a line for that item applies to the product variation in the webstore. Learn more in [Product variations as items](product-variations-as-items.md).
- A price list can be used in several webstores. Each webstore keeps its own <b>Webstore ID</b> for the price list.
- When you clear the <b>Use in Webstore</b> checkbox, the price list stays in the webstore. The WooCommerce Connector keeps the <b>Webstore ID</b>, so that selecting the checkbox again resumes the synchronization instead of creating a second price list.
- When a push fails repeatedly, the WooCommerce Connector puts the price list on hold, the same as for items and coupons. Learn more in [Manage failed push attempts](manage-failed-push-attempts.md).

## Price lists that you can use in a webstore

The price list must meet the following conditions:

- The price list is a sales price list.
- The price list is assigned to all customers, to a customer, to a customer price group, or to a customer discount group. Price lists that are assigned to a campaign or to a contact are not supported.
- <b>Allow Updating Defaults</b> is turned off.
- <b>Allow Invoice Disc.</b> is turned off.
- <b>Currency Code</b> is blank.
- <b>Price Includes VAT</b> is turned off, and <b>VAT Bus. Posting Gr. (Price)</b> is blank.

Each line of the price list must meet the following conditions:

- The assignment of the line matches the assignment of the price list.
- <b>Product Type</b> is <i>Item</i> or <i>Item Discount Group</i>.
- <b>Unit of Measure Code</b> is blank, and the item uses the same unit of measure for sales and for the base unit. When the units differ, the quantity tiers of the price list shift.
- <b>Cost Factor</b> is <i>0</i>, and <b>Work Type Code</b> and <b>Currency Code</b> are blank.
- <b>Price Includes VAT</b> is turned off.
- <b>Product No.</b> is blank only when the price list defines a discount.
- <b>Product Type</b> is <i>Item Discount Group</i> only when the price list defines a discount.
- <b>Minimum Quantity</b> and <b>Line Discount %</b> have four decimal places or fewer.
- A group code contains only letters, numbers, hyphens, and underscores, and has 20 characters or fewer.

The customers and items of the price list must exist in the webstore:

- When the price list is assigned to a customer, the customer is mapped to the webstore.
- Each item or item variant on a line is mapped to the webstore. When an item is not yet in the webstore, the WooCommerce Connector sends the line after the item exists in the webstore.

The WooCommerce Connector never creates an item or a customer in the webstore for a price list.

When you select <b>Use in Webstore</b> for a price list that does not meet a condition, Business Central displays an error that names the condition. Business Central applies the same conditions when you change a price list, or a line of a price list, that is used in a webstore. A value that does not meet a condition cannot be saved.

For example, the default price list of Business Central has <b>Allow Updating Defaults</b> turned on. When you select <b>Use in Webstore</b> for the default price list, the following message appears:

<i>Allow Updating Defaults must be equal to 'No' in Price List: Code=S-PLS00001. Current value is 'Yes'.</i>

Create a dedicated price list for the prices that you send to your webstore.

## Webstore Price List Mapping page

On the <b>Webstore Price List Mapping</b> page, you select the price lists that you want to synchronize with a webstore.

The page is available from the role center. On the role center menu, select <b>WooCommerce</b> > <b>Price Lists</b>.

The page shows the following columns for each price list:

- <b>Code</b>, <b>Description</b>, <b>Assign-to Type</b>, <b>Assign-to No.</b>, <b>Defines</b>, <b>Status</b>, <b>Starting Date</b>, and <b>Ending Date</b>: The values of the price list in Business Central.
- <b>Use in Webstore</b>: Specifies whether the price list is synchronized with the webstore.
- <b>Webstore ID</b>: The ID of the price list in the webstore.
- <b>Last Synced</b> and <b>Last Sync. Error</b>: The result of the latest synchronization.

A price list that has the <i>Draft</i>, <i>Active</i>, or <i>Inactive</i> status in Business Central has the same status in the webstore.

## B2B price list information in FactBoxes

The following FactBoxes show information about B2B price lists:

- <b>Price List Lines</b> on the <b>Webstore Price List Mapping</b> page: The FactBox shows the lines of the selected price list.
- <b>Webstore Item - Details</b> on the <b>Webstore Item Mapping</b> page: In the <b>Price</b> section, <b>Item Disc. Group</b> shows the item discount group of the item. <b>B2B Price Lists</b> shows the sales price lists that are used in the webstore and have a line for the item. Select <b>Show</b> to open the price lists. When no price list used in the webstore has a line for the item, a message states that no price list has a line for the item.
- <b>Webstore Customer - Details</b> on the <b>Webstore Customer Mapping</b> page: In the <b>Pricing</b> section, <b>Customer Price Group</b> and <b>Customer Disc. Group</b> show the customer groups of the customer.

## Set up B2B price list sync

The <b>Synchronize Price Lists</b> toggle on the <b>WooCommerce Connector Setup</b> page controls whether a webstore uses price lists. When <b>Synchronize Price Lists</b> is turned on, the <b>Price Lists</b> fields and the <b>Webstore Price List Mapping</b> action are available. When <b>Synchronize Price Lists</b> is turned off, the <b>Price Lists</b> fields and the <b>Webstore Price List Mapping</b> action are not available.

To set up B2B price list sync, perform the following tasks:

1. Turn on the B2B Price List Sync feature.
1. Install the Business Central Connector plugin and turn on the pricing module in your webstore. Learn more in [Install the Business Central Connector plugin](install-business-central-connector-plugin.md).
1. Turn on the synchronization of price lists.
1. Set the synchronization of price lists.
1. Select the price lists for the webstore.
1. Synchronize the price lists.

### To turn on the B2B Price List Sync feature

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector feature management</i>, and then select the related link.

   The <b>WooCommerce Connector Feature Management</b> page opens.

1. On the <i>B2B Price List Sync</i> record, select <b>Try it out</b>.

   A dialog box appears with the following message:

   <i>Would you like to temporarily enable this feature in this Sandbox environment for free?</i>

1. Select <b>Yes</b>.

   The <b>Status</b> of the <i>B2B Price List Sync</i> record changes to <i>Enabled</i>.

### To turn on the synchronization of price lists

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>Edit</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the <b>Advanced Features</b> FastTab, under <b>B2B Price Lists</b>, turn on the <b>Synchronize Price Lists</b> toggle.

### To set the synchronization of price lists

1. On the <b>WooCommerce Connector Setup</b> page, on the <b>Synchronization</b> FastTab, in <b>Price Lists</b> under <b>Push Data to Webstore</b>, specify one of the following options:

     - <i>Mapped Only</i>: The WooCommerce Connector pushes the price lists that you select on the <b>Webstore Price List Mapping</b> page.

     - <i>None</i>: The WooCommerce Connector does not push price lists.

1. In <b>Price Lists</b> under <b>Pull Data from Webstore</b>, specify one of the following options:

     - <i>All</i>: The WooCommerce Connector pulls the price lists that are created in the webstore.

     - <i>None</i>: The WooCommerce Connector does not pull price lists.

1. Optional. In <b>Price List</b> under <b>Pull Synchronization Start Date</b>, enter the date from which you want the WooCommerce Connector to pull the price lists that changed in the webstore.

### To select the price lists for a webstore

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>View</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the action bar, select <b>Data</b> > <b>Webstore Price List Mapping</b>.

   The <b>Webstore Price List Mapping</b> page opens.

1. For each price list that you want to synchronize with the webstore, select the <b>Use in Webstore</b> checkbox.

### To link a price list to an existing price list in the webstore

1. Open the <b>Webstore Price List Mapping</b> page.

1. For each price list that exists in Business Central and in your webstore, in <b>Webstore ID</b>, select the lookup button, and then select the price list in the webstore.

### To synchronize selected price lists

1. Open the <b>Webstore Price List Mapping</b> page.

1. Select the price lists that you want to synchronize, and then on the action bar, select <b>Synchronization</b> > <b>Synchronize Selected</b>.

   The WooCommerce Connector synchronizes the selected price lists. The <b>Last Synced</b> field shows the time of the synchronization, and the <b>Webstore ID</b> field is populated for each price list that the WooCommerce Connector created in the webstore.

   To review the result of a synchronization, select <b>Synchronization</b> > <b>Webstore Activity Log</b>.

## Plugin verification

Before price lists synchronize, the WooCommerce Connector verifies the Business Central Connector plugin in the webstore.

The verification displays a separate message for each of the following situations:

- The plugin is not installed. The message says to install the Business Central Connector plugin. Learn more in [To install the plugin](install-business-central-connector-plugin.md#to-install-the-plugin).
- The plugin is installed, but the version is earlier than 2.0.0. The message says to update the plugin to version 2.0.0 or later. Learn more in [To update the plugin](install-business-central-connector-plugin.md#to-update-the-plugin).
- The plugin is installed, but the pricing module of the plugin is turned off. The message says to turn on pricing. Learn more in [To turn on the pricing module in the webstore](install-business-central-connector-plugin.md#to-turn-on-the-pricing-module-in-the-webstore).

When the message says that the plugin is not installed, but the plugin is installed, ensure that the plugin is active in WordPress and that <b>Webstore URL</b> is correct in Business Central. Learn more in [Webstore URL](webstore-url.md).

When the synchronization runs from a job queue entry, the WooCommerce Connector adds one failure entry to the activity log for each run and does not display a message.

When you have multiple webstores, the WooCommerce Connector verifies each webstore separately. For example, price lists synchronize for a webstore that has the required plugin version, and the WooCommerce Connector reports that the plugin is too old for a webstore that has an earlier version.

When the webstore returns a permission error, the WooCommerce Connector shows a setup error. Ensure that the user of the API consumer key has the permission to manage WooCommerce. Learn more in [API consumer key and consumer secret](api-consumer-key-consumer-secret.md).

## Limitations

The following limitations apply to B2B price list sync:

- Prices that include VAT are not supported.
- Price lists that use a currency are not supported.
- Price lists that are assigned to a campaign or to a contact, and price lists that have a different assignment on each line, are not supported.
- Lines for resources, resource groups, service costs, and general ledger accounts are not supported.
- Order-level invoice discounts are not supported.
- When you delete an item discount group in Business Central, the item discount group is not deleted from the webstore. The webstore refuses to delete a discount group while a price rule uses the discount group, and the WooCommerce Connector reports an error.

## Related information

[Additional paid features](additional-paid-features.md)  
[Customer specific pricing](customer-specific-pricing.md)  
[Item prices](item-prices.md)  
[Install the Business Central Connector plugin](install-business-central-connector-plugin.md)  

## Feedback

To send feedback about this page, select the following link:

[srdjan@synfynal.com](mailto:srdjan@synfynal.com?subject=Documentation%20Feedback%20Product%20Docs:%20b2b-price-list-sync)
