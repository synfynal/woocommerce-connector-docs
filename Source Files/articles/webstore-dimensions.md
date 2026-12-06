---
title: Webstore dimensions
description: Learn how to set the dimensions of a webstore and how the WooCommerce Connector applies the dimensions to orders, return orders, and purchase documents.
author: Bryon Burke
product: WooCommerce Connector Help
version: 1.0
audience: external
localization differences: No
date: 12/06/2026
---

<!-- markdownlint-disable MD006 MD007 MD009 MD024 MD025 MD033 MD060 -->
<!--// cspell:ignore  markdownlint allowfullscreen keyframes webstore webstores woocommerce -->

# Webstore dimensions

The WooCommerce Connector provides the capability to assign dimensions to a webstore. When order synchronization imports an order or a return order, the WooCommerce Connector assigns the dimensions of the webstore to the document. Use webstore dimensions to analyze sales, returns, and purchases for each webstore in your reports.

## Set the dimensions of a webstore

You set the dimensions of a webstore on the <b>Default Dimensions</b> page. You can specify any number of dimensions for a webstore. The <b>Dimensions</b> action is available on the <b>WooCommerce Connector Setup</b> page and on the list of setups.

### To set the dimensions of a webstore

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>View</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the action bar, select <b>Related</b> > <b>Dimensions</b> (<kbd>Alt</kbd>+<kbd>D</kbd>).

   The <b>Default Dimensions</b> page opens.

1. For each dimension that you want to set for the webstore, perform the following steps:
   <ol type="a">
    <li><p>On the action bar, select <b>New</b>.</p>
     <p>A new row appears.</p></li>
    <li><p>In <b>Dimension Code</b>, specify the dimension.</p></li>
    <li><p>In <b>Dimension Value Code</b>, specify the dimension value that the WooCommerce Connector assigns to the documents of the webstore.</p></li>
    <li><p>(Optional) In <b>Value Posting</b>, specify the rule that Business Central applies to the dimension when you post a document.</p></li>
   </ol>

## Dimensions on documents

The dimensions of a webstore apply to sales documents and to purchase documents.

### Sales orders and return orders

When order synchronization imports an order or a return order, the WooCommerce Connector assigns the dimensions of the webstore to the document and to every line of the document. Every line includes item lines, shipping lines, tax lines, and fee lines. The dimensions apply to new customers, existing customers, guest customers, and the regional or global default customers. The dimension values carry through to posted documents and to ledger entries.

Business Central verifies the <b>Value Posting</b> rules of the dimensions, which are <i>Code Mandatory</i>, <i>Same Code</i>, and <i>No Code</i>, when you post sales documents and purchase documents.

### Purchase documents

The <b>Purchase Order</b> and <b>Purchase Invoice</b> pages contain a <b>Webstore Code</b> field on the <b>General</b> FastTab. 

The WooCommerce Connector fills in the <b>Webstore Code</b> automatically, and only when the field is blank, in the following situations:

- You create a purchase order from a sales order, with or without drop shipment.
- You create a purchase invoice from a sales order.
- You create purchase documents by using Order Planning or the requisition worksheet.
- You use <b>Get Sales Order</b> to retrieve sales orders for drop shipments and special orders.

When the default dimension priorities do not apply to the webstore, the dimension values of the purchase document, which are separate from the dimension values of the lines, depend on how you create the document. The dimension values of the purchase document appear in the shortcut dimension fields on the <b>Invoice Details</b> FastTab. 

The following table shows the dimension values of the purchase document.

| How you create the purchase document | Dimension values of the purchase document |
|---|---|
| Get Sales Order, or create a purchase invoice from a sales order | The dimension values of the webstore |
| Create a purchase order from a sales order, Order Planning, or the requisition worksheet | The dimension values of the vendor |

The lines that come from a sales line, which are drop shipment lines, special order lines, and planning lines, keep the dimensions of the sales line.

When a purchase order contains lines from several webstores, the purchase order keeps the first webstore, and each line keeps the dimension values of its own webstore.

When <b>Get Sales Order</b> sets the webstore on a purchase order that already has lines, Business Central asks whether to update the lines.

## Default dimension priorities

When more than one source, such as the customer, the salesperson, or the location, specifies a value for the same dimension, the default dimension priorities determine which value Business Central uses. A lower number has a higher priority. The <i>WooCommerce Connector Setup</i> table is available on the <b>Default Dimension Priorities</b> page. When you do not set priorities for the table, Business Central uses its own sources first.

The following table shows examples for a webstore that has the <i>CER</i> value for a dimension.

| Default dimension priorities | Customer value for the dimension | Dimension value on the order |
|---|---|---|
| None | (Blank) | <i>CER</i> |
| None | <i>MM</i> | <i>MM</i> |
| <i>WooCommerce Connector Setup</i> is 1 and <i>Customer</i> is 2 | <i>MM</i> | <i>CER</i> |
| <i>Customer</i> is 1 and no priority for <i>WooCommerce Connector Setup</i> | <i>MM</i> | <i>MM</i> |

To ensure that the dimension values of the webstore apply to your orders, rank <i>WooCommerce Connector Setup</i> first for the <i>SALES</i> source code. If other sources also set the same dimension on purchase documents, rank <i>WooCommerce Connector Setup</i> first for the <i>PURCHASES</i> source code as well. Learn more in <a href="https://learn.microsoft.com/en-us/dynamics365/business-central/finance-dimensions" target="_blank">Work with dimensions</a>.

### To rank the webstore dimensions first

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>default dimension priorities</i>, and then select the related link.

   The <b>Default Dimension Priorities</b> page opens.

1. For each source code that you want to configure, perform the following steps:
   <ol type="a">
    <li><p>In <b>Source Code</b>, specify <i>SALES</i> to rank the webstore dimensions first for sales documents, or specify <i>PURCHASES</i> to rank the webstore dimensions first for purchase documents.</p></li>
    <li><p>On an empty line, in <b>Table ID</b>, select the lookup, select the <i>WooCommerce Connector Setup</i> row, and then select <b>OK</b>.</p>
     <p>The <b>Table Caption</b> is populated.</p></li>
    <li><p>In <b>Priority</b>, enter <i>1</i>.</p>
     <p>Ensure that no other table has the same number or a lower number.</p></li>
   </ol>

## Renaming and deleting a webstore setup

When you rename a webstore setup, the dimensions of the webstore stay with the new code. When you delete a webstore setup, the WooCommerce Connector deletes the dimensions of the webstore.

## Limitations

- Business Central does not update documents that already exist when you change the dimensions of a webstore.
- The WooCommerce Connector does not send the dimensions to WooCommerce.

## Related information

[Orders](orders.md)  
[Multiple webstores](multiple-webstores.md)  
[Return orders](return-orders.md)  
<a href="https://learn.microsoft.com/en-us/dynamics365/business-central/finance-dimensions" target="_blank">Work with dimensions</a>

## Feedback

To send feedback about this page, select the following link:

[srdjan@synfynal.com](mailto:srdjan@synfynal.com?subject=Documentation%20Feedback%20Product%20Docs:%20webstore-dimensions)
