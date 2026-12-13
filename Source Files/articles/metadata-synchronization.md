---
title: Metadata synchronization
description: Learn how to map metadata between Business Central and your webstore, and how to specify which metadata each webstore pushes and pulls.
author: Bryon Burke
product: WooCommerce Connector Help
version: 1.0
audience: external
localization differences: No
date: 12/13/2026
---

<!-- markdownlint-disable MD006 MD007 MD009 MD024 MD025 MD033 MD060 -->
<!--// cspell:ignore  markdownlint allowfullscreen keyframes woocommerce webstore biginteger autoplay nip -->

# Metadata synchronization

The WooCommerce Connector provides the capability to synchronize selected metadata values between Business Central and your webstore. The WooCommerce Connector pulls a metadata value from a response from WooCommerce into a specific field in Business Central, and the WooCommerce Connector pushes the values of the mapped fields to your webstore. The feature requires you to identify a metadata key so that the WooCommerce Connector can determine which values are to be synchronized between Business Central and your webstore.

For each webstore, you can specify which metadata the WooCommerce Connector pushes to your webstore and whether metadata from your webstore changes fields in Business Central.

> [!NOTE]
> <b>Note</b>:<br>The metadata synchronization feature is only available as a separately purchased module. Learn more in [Additional paid features](additional-paid-features.md).

## Enable the metadata synchronization feature on the WooCommerce Connector Feature Management page

To use the metadata synchronization feature, you must enable the feature on the <b>WooCommerce Connector Feature Management</b> page.

### To enable the metadata synchronization feature on the WooCommerce Connector Feature Management page

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector feature management</i>, and then select the related link.

   The <b>WooCommerce Connector Feature Management</b> page opens.

1. On the <i>Metadata Synchronization</i> record, select the <b>Try it out</b> link.

   A dialog box appears that displays the following text:

   <i>Would you like to temporarily enable this feature in this Sandbox environment for free?</i>

1. To enable the feature, select <b>Yes</b>.

   The feature is enabled.

## To configure metadata mapping

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>View</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the action bar, select <b>Data</b> > <b>Metadata Mapping Setup</b>.

   The <b>Metadata Mapping Setup</b> page opens.

1. For each metadata mapping record that you want to configure, perform the following steps:
   <ol type="a">
    <li><p>On the action bar, select <b>New</b>.</p>
     <p>A new row appears.</p></li>
    <li><p>In <b>Record Type</b>, specify the type of record for which you want to map metadata.</p></li>
    <li><p>In <b>Field Name</b>, specify the field for which you want the WooCommerce Connector to synchronize the value from the response.</p>
      <p>You can only specify a field once per record type.</p></li>
    <li><p>In <b>Metadata Key</b>, specify the metadata key that identifies the exact metadata value from the response that the WooCommerce Connector is to use to populate the specified field.</p></li>
    <li><p>In <b>Default Value</b>, specify the default value to use when the WooCommerce Connector cannot find the metadata with the specified metadata key.</p>
     <p><b>Warning</b>: The value may be validated in Business Central. To ensure successful synchronization, provide all prerequisites for validating the specified field.</p></li>
    <li><p>To enable this record for use, select the <b>Enable</b> checkbox.</p></li>
   </ol>

## Metadata that each webstore pushes and pulls

Each webstore has its own <b>Metadata</b> field under <b>Push Data to Webstore</b> and its own <b>Metadata</b> field under <b>Pull Data from Webstore</b> on the <b>Synchronization</b> FastTab of the <b>WooCommerce Connector Setup</b> page. These fields appear only when the <i>Metadata Synchronization</i> feature has a <b>Status</b> of <i>Enabled</i> on the <b>WooCommerce Connector Feature Management</b> page.

A new webstore starts with both <b>Metadata</b> fields set to <i>Mapped Only</i>.

### Push metadata to the webstore

The <b>Metadata</b> field under <b>Push Data to Webstore</b> specifies which metadata the WooCommerce Connector sends to your webstore when a record is pushed. This field applies to items, item variants, customers, coupons, item categories, item attributes and attribute values, sales orders, and sales order lines.

The field has the following options:

- <i>None</i>: The WooCommerce Connector sends no metadata from metadata synchronization.
- <i>Mapped Only</i>: The WooCommerce Connector sends the values of the fields that are set up on the <b>Metadata Mapping Setup</b> page.
- <i>Mapped and Stored Metadata</i>: The WooCommerce Connector sends the values of the mapped fields and also sends the webstore metadata that is stored on the record and that has the <b>Use In Webstore</b> checkbox selected.

Business Central stores the metadata of a record on the <b>Webstore Metadata</b> page. 

The following paths open the page for a record:

- Item: On the <b>Item Card</b> page, select <b>Related</b> > <b>Webstore</b> > <b>Webstore Metadata</b>.
- Customer: On the <b>Customer Card</b> page, select <b>Related</b> > <b>Webstore</b> > <b>Webstore Metadata</b>.
- Coupon: On the <b>Coupon Card</b> page, select <b>Related</b> > <b>Webstore</b> > <b>Webstore Metadata</b>.
- Item variant: On the <b>Item Card</b> page, select <b>Related</b> > <b>Item</b> > <b>Variants</b>. On the <b>Item Variants</b> page, select the variant, and then select <b>Related</b> > <b>Variant</b> > <b>Webstore Metadata</b>.
- Item category: On the <b>Item Category Card</b> page, select <b>Actions</b> > <b>Webstore</b> > <b>Webstore Metadata</b>. To open the <b>Item Category Card</b> page, select the item category on the <b>Item Categories</b> page, and then select <b>Edit</b> or <b>View</b> on the row menu.
- Item attribute: On the <b>Item Attribute</b> page, select <b>Actions</b> > <b>Webstore</b> > <b>Webstore Metadata</b>. To open the <b>Item Attribute</b> page, select the item attribute on the <b>Item Attributes</b> page, and then select <b>Edit</b> or <b>View</b> on the row menu.
- Item attribute value: On the <b>Item Attribute Values</b> page, select the value, and then select <b>Actions</b> > <b>Webstore</b> > <b>Webstore Metadata</b>.
- Sales order: On the <b>Sales Order</b> page, select <b>Related</b> > <b>Order</b> > <b>Webstore Metadata</b>.
- Sales order line: On the <b>Sales Order</b> page, select the line. In the <b>Lines</b> section, select <b>Line</b> > <b>Related Information</b> > <b>Webstore Metadata</b>.

The <b>Use In Webstore</b> checkbox matters only when <b>Metadata</b> under <b>Push Data to Webstore</b> is set to <i>Mapped and Stored Metadata</i>. When a mapped field and a stored entry have the same metadata key, the value of the mapped field overrides the stored value.

With <i>Mapped Only</i>, a mapped value updates the existing custom field in WooCommerce instead of adding a second custom field. The WooCommerce Connector does not send a long value that was shortened when the value came into Business Central, so WooCommerce keeps the full text.

Metadata that other features write, such as customer specific prices and customer roles, is always sent, including when <b>Metadata</b> is set to <i>None</i>.

### Pull metadata from the webstore

The <b>Metadata</b> field under <b>Pull Data from Webstore</b> specifies whether metadata from WooCommerce changes fields in Business Central.

The field has the following options:

- <i>None</i>: Metadata from WooCommerce changes no field in Business Central, and no <b>Default Value</b> is applied.
- <i>Mapped Only</i>: Each mapping that has the <b>Enable</b> checkbox selected writes the value from your webstore to its field. When the webstore does not have the metadata key of a mapping, the WooCommerce Connector sets the field to the <b>Default Value</b> of the mapping, or clears the field when <b>Default Value</b> is empty.

This field also applies to the response that WooCommerce returns after the WooCommerce Connector pushes a record. The response to a pushed sales order is the exception, because the response only stores the metadata.

### Stored metadata

Business Central stores the webstore metadata of each record every time that the record is synchronized, whatever the two <b>Metadata</b> fields are set to. The stored metadata is ready for a webstore that you later set to <i>Mapped and Stored Metadata</i>.

### Effects of changing the Metadata fields

The following behavior applies when you change a <b>Metadata</b> field:

- Changing a field sends nothing by itself. The change applies from the next synchronization of each record.
- A custom field that the WooCommerce Connector does not send keeps its value in WooCommerce.

> [!WARNING]
> <b>Warning</b>:<br>When <b>Metadata</b> under <b>Push Data to Webstore</b> is set to <i>None</i> and <b>Metadata</b> under <b>Pull Data from Webstore</b> is set to <i>Mapped Only</i>, the response from WooCommerce to a push writes the values from your webstore, or the <b>Default Value</b>, into the mapped fields. A value that you enter in a mapped field in Business Central is therefore replaced or cleared at the next push. For example, <b>VAT Registration No.</b> is mapped to <i>billing_nip</i> and <b>Default Value</b> is empty. For a customer whose webstore record has no <i>billing_nip</i> key, the next push clears <b>VAT Registration No.</b> To edit a mapped field in Business Central, set <b>Metadata</b> under <b>Push Data to Webstore</b> to <i>Mapped Only</i>, or clear the <b>Enable</b> checkbox of the mapping.

### To configure the metadata that a webstore pushes and pulls

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>Edit</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the <b>Synchronization</b> FastTab, under <b>Push Data to Webstore</b>, in <b>Metadata</b>, specify one of the following options:
     - <i>None</i>: The WooCommerce Connector sends no metadata from metadata synchronization.
     - <i>Mapped Only</i>: The WooCommerce Connector sends the values of the fields that are set up on the <b>Metadata Mapping Setup</b> page.
     - <i>Mapped and Stored Metadata</i>: The WooCommerce Connector sends the values of the mapped fields and the stored webstore metadata that has the <b>Use In Webstore</b> checkbox selected.

1. On the <b>Synchronization</b> FastTab, under <b>Pull Data from Webstore</b>, in <b>Metadata</b>, specify one of the following options:
     - <i>None</i>: Metadata from WooCommerce changes no field in Business Central.
     - <i>Mapped Only</i>: Each mapping that has the <b>Enable</b> checkbox selected writes the value from your webstore to its field.

## Metadata synchronization supported field types

For a successful synchronization, ensure that the response from WooCommerce matches the examples in the following table.

| Data Type | Webstore Example | Response Example |
|---|---|---|
| Big Integer | 18446744073709551 | {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"id": 105288,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"key": "biginteger_value",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value": "18446744073709551"<br>} |
| Boolean | true/false | {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"id": 105272,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"key": "boolean_value",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value": "true"<br>} |
| Code | code value | {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"id": 105274,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"key": "code_value",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value": "code value"<br>} |
| Date | 2025-10-10 | {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"id": 105267,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"key": "date_value",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value": "2025-10-10"<br>} |
| DateTime | 2025-10-10T15:24:13 | {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"id": 105268,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"key": "datetime_value",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value": "2025-10-10T15:24:13"<br>} |
| Decimal | 4562.55 | {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"id": 105270,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"key": "decimal_value",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value": "4562.55"<br>} |
| Integer | 1998 | {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"id": 105269,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"key": "integer_value",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value": "1998"<br>} |
| Text | text value | {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"id": 105271,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"key": "text_value",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"value":"text_value"<br>} |
| Enum/Option | any text | any text |

> [!NOTE]
> <b>Note</b>:<br>For the <b>Data Type</b> of <i>Enum/Option</i>, ensure that the value in the response matches the enum/option caption in Business Central.

## Demo video

<iframe width="350" height="197" loading="lazy" src="media/videos/metadata-synchronization/metadata-synchronization.html" title="Metadata synchronization"  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen style="border:1px solid; border-color:#0a0a0a;box-shadow:5px 5px 5px -5px #0a0a0a;border-radius:7px;margin-block-start:1em"></iframe>

## Related information

[Additional paid features](additional-paid-features.md)

## Feedback

To send feedback about this page, select the following link:

[srdjan@synfynal.com](mailto:srdjan@synfynal.com?subject=Documentation%20Feedback%20Product%20Docs:%20metadata-synchronization)
