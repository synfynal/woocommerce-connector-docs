---
title: Configure an item and item variant images
description: Learn how to configure item and item variant images, add item gallery images, and pull images from your webstore.
author: Bryon Burke
product: WooCommerce Connector Help
version: 1.0
audience: external
localization differences: No
date: 12/06/2026
---

<!-- markdownlint-disable MD006 MD007 MD009 MD024 MD025 MD033 MD060 -->
<!--// cspell:ignore  markdownlint allowfullscreen keyframes webstore autoplay woocommerce -->

# Configure an item and item variant images

The WooCommerce Connector provides the capability to configure item and item variant images. After you have configured item and item variant images, you can use the image synchronization feature to synchronize the images between Business Central and your WooCommerce products. For items, you can also add gallery images that appear in the WooCommerce product gallery.

## To configure an item image

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>View</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the action bar, select <b>Data</b> > <b>Webstore Item Mapping</b>.

   The <b>Webstore Item Mapping</b> page opens.

1. Select the item for which you want to configure an image, and then on the action bar, select <b>Item</b> > <b>Item</b>.

   The <b>Item Card</b> page opens.

1. In the <b>Details</b> FactBox pane, select the arrow next to <b>Picture</b>, and then select <b>Import</b>.

   If the item already has a picture, a message asks you to confirm that you want to replace the picture. To replace the picture, select <b>Yes</b>.

   The <b>Select a picture to upload</b> dialog box opens.

1. To upload an image, drag a file into the dialog box or select the link to browse to the file.

   The image is uploaded.

## To configure an item variant image

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>View</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the action bar, select <b>Data</b> > <b>Webstore Item Mapping</b>.

   The <b>Webstore Item Mapping</b> page opens.

1. Select the item for which you want to configure an image, and then on the action bar, select <b>Item</b> > <b>Variants</b>.

   The <b>Webstore Item Variant Mapping</b> page opens.

1. Select the item variant for which you want to configure an image, and then in the <b>Picture</b> FactBox, select the arrow next to <b>Picture</b>, and then select <b>Import</b>.

   The <b>Select a picture to upload</b> dialog box opens.

1. To upload an image, drag a file into the dialog box or select the link to browse to the file.

   The image is uploaded.

## Item gallery images

In addition to the item picture, you can add gallery images to an item. The gallery images appear in the WooCommerce product gallery, after the product image. To synchronize the gallery images, in <b>Push Image to Webstore</b> and <b>Pull Image from Webstore</b>, select <i>Product Image and Gallery</i>.

Item variants do not have gallery images. Each item variant has a single picture.

The <b>Gallery</b> and <b>Pull Images from Webstore</b> actions are visible only after you turn on the image synchronization feature. Learn more in [Enable the image synchronization feature](enable-image-synchronization-feature.md).

### Add item gallery images

You manage the gallery images of an item on the <b>Item Gallery Images</b> page. Each line on the page is one gallery image. You enter a description for the line, and then you upload the picture in the <b>Image Preview</b> FactBox.

The WooCommerce Connector assigns the line number automatically. The WooCommerce Connector sends the description to WooCommerce as the alt text of the image. If <b>Description</b> is blank, the WooCommerce Connector uses the description of the item and the position of the image.

The gallery follows the order of the lines on the page, after the item picture. You cannot change the line numbers, and the page has no action to reorder lines, so the lines keep the order in which you add them. Add the images in the order in which you want the images to appear in the gallery.

The item must have a picture before you can add gallery images. If the item does not have a picture, the line is not saved, and you receive the following message:

<i>You must add the main item picture before adding gallery images for item 1001.</i>

#### To add item gallery images

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>View</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the action bar, select <b>Data</b> > <b>Webstore Item Mapping</b>.

   The <b>Webstore Item Mapping</b> page opens.

1. Select the item to which you want to add gallery images, and then in the <b>Picture</b> FactBox, select the arrow next to <b>Picture</b>, and then select <b>Gallery</b>.

   The <b>Item Gallery Images</b> page opens.

1. For each gallery image that you want to add, perform the following steps:
   <ol type="a">
    <li><p>In the empty row, in <b>Description</b>, enter a description of the image.</p>
      <p>The line is added to the page.</p></li>
    <li><p>In the <b>Image Preview</b> FactBox, select the arrow next to <b>Image Preview</b>, and then select <b>Import</b>.</p>
      <p>The <b>Upload: Image Files</b> dialog box opens.</p></li>
    <li><p>To upload an image, drag a file into the dialog box or select the link to browse to the file. The dialog box accepts files that have the <i>.bmp</i>, <i>.gif</i>, <i>.jpg</i>, <i>.jpeg</i>, <i>.png</i>, or <i>.tiff</i> extension.</p>
      <p>The picture is uploaded, and the <b>Picture</b> column shows <i>Imported</i>.</p></li>
   </ol>

### Gallery image states

The <b>Picture</b> column on the <b>Item Gallery Images</b> page shows one of the following values for each gallery image:

| Value | Description |
|---|---|
| <i>Imported</i> | The picture is stored in Business Central. |
| <i>In webstore only</i> | The WooCommerce Connector knows the image by the WooCommerce ID of the image, but does not copy the picture to Business Central. |
| <i>No picture</i> | The line does not have a picture. |

### Export a gallery image

You can export the picture of a gallery image to a file. The <b>Export</b> action is in the <b>Image Preview</b> FactBox on the <b>Item Gallery Images</b> page. The gallery line must have a picture, which means that the <b>Picture</b> column shows <i>Imported</i>.

#### To export a gallery image

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>View</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the action bar, select <b>Data</b> > <b>Webstore Item Mapping</b>.

   The <b>Webstore Item Mapping</b> page opens.

1. Select the item that has the gallery image, and then in the <b>Picture</b> FactBox, select the arrow next to <b>Picture</b>, and then select <b>Gallery</b>.

   The <b>Item Gallery Images</b> page opens.

1. Select the line that has the picture that you want to export, and then in the <b>Image Preview</b> FactBox, select the arrow next to <b>Image Preview</b>, and then select <b>Export</b>.

   The picture is exported to your browser downloads folder.

### Pull images from your webstore

You can pull the images of an item from your webstore at any time. The WooCommerce Connector replaces the images of the item in Business Central with the images of the corresponding WooCommerce product, according to the option that is selected in <b>Pull Image from Webstore</b>:

- <i>Product Image and Gallery</i>: The WooCommerce Connector replaces the item picture and the gallery images with the images from your webstore.
- <i>Product Image</i>: The WooCommerce Connector replaces only the item picture.
- <i>None</i>: The WooCommerce Connector records the image IDs, but does not import any pictures.

The item must have a <b>Webstore ID</b> before you can pull images. Learn more in [Map items](map-items.md). If the item does not have a <b>Webstore ID</b>, you receive the following message:<br><i>Item 1896-S is not mapped to a webstore product. Set the Webstore ID before pulling images.</i>

> [!TIP]
> <b>Tip</b>:<br>Run <b>Pull Images from Webstore</b> before you push the images of an item for the first time, so that the gallery that already exists in your webstore is kept.

#### To pull images from your webstore

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>View</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the action bar, select <b>Data</b> > <b>Webstore Item Mapping</b>.

   The <b>Webstore Item Mapping</b> page opens.

1. Select the item for which you want to pull images, and then in the <b>Picture</b> FactBox, select the arrow next to <b>Picture</b>, and then select <b>Pull Images from Webstore</b>.

   A message asks you to confirm that you want to replace the images of the item with the images from your webstore.

1. To replace the images, select <b>Yes</b>.

   The WooCommerce Connector replaces the images of the item.

### Delete a gallery image

When a gallery image is no longer required, you can delete the image from the <b>Item Gallery Images</b> page. When <b>Push Image to Webstore</b> is set to <i>Product Image and Gallery</i>, the WooCommerce Connector removes the image from the WooCommerce gallery during the next item synchronization.

You can also delete a gallery image in the <b>Image Preview</b> FactBox. Select the arrow next to <b>Image Preview</b>, select <b>Delete</b>, and then select <b>Yes</b>. This action deletes the whole gallery line, not only the picture.

#### To delete a gallery image

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>View</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the action bar, select <b>Data</b> > <b>Webstore Item Mapping</b>.

   The <b>Webstore Item Mapping</b> page opens.

1. Select the item that has the gallery image, and then in the <b>Picture</b> FactBox, select the arrow next to <b>Picture</b>, and then select <b>Gallery</b>.

   The <b>Item Gallery Images</b> page opens.

1. Select the line that you want to delete, and then on the action bar, select <b>Delete</b>.

   A message asks you to confirm that you want to delete the line.

1. To delete the line, select <b>Yes</b>.

   The line is deleted.

## Demo video

<iframe width="350" height="197" loading="lazy" src="media/videos/image-synchronization/image-synchronization.html" title="Image synchronization"  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen style="border:1px solid; border-color:#0a0a0a;box-shadow:5px 5px 5px -5px #0a0a0a;border-radius:7px;margin-block-start:1em"></iframe>

## Related information

[Item images](item-images.md)  
[Items](items.md)  
<a href="https://learn.microsoft.com/en-us/dynamics365/business-central/inventory-how-import-item-pictures" target="_blank">Import Multiple Item Pictures</a>  

## Feedback

To send feedback about this page, select the following link:

[srdjan@synfynal.com](mailto:srdjan@synfynal.com?subject=Documentation%20Feedback%20Product%20Docs:%20configure-item-item-variant-images)
