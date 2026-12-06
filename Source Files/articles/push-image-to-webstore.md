---
title: Push image to webstore
description: Learn how to configure the push of item and item variant image data, including item gallery images, from Business Central to your webstore.
author: Bryon Burke
product: WooCommerce Connector Help
version: 1.0
audience: external
localization differences: No
date: 12/06/2026
---

<!-- markdownlint-disable MD006 MD007 MD009 MD024 MD025 MD033 MD060 -->
<!--// cspell:ignore  markdownlint allowfullscreen keyframes webstore autoplay woocommerce webstores -->

# Push image to webstore

You can configure the WooCommerce Connector to control how item and item variant image data is pushed from Business Central to your webstore during item synchronization. Depending on the option that you select, the WooCommerce Connector pushes only the item picture, or the item picture and the gallery images of the item.

## To configure how item and item variant image data is pushed from Business Central to your webstore during item synchronization

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>Edit</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the <b>Advanced Features</b> FastTab, under <b>Image Synchronization</b>, in <b>Push Image to Webstore</b>, specify one of the following options:
     - <i>None</i>: The WooCommerce Connector does not push item and item variant image data from Business Central to your webstore.
     - <i>Product Image</i>: The WooCommerce Connector pushes the item picture and the item variant pictures from Business Central to your webstore as product images.
     - <i>Product Image and Gallery</i>: The WooCommerce Connector pushes the item picture as the product image, and then pushes the gallery images of the item. Item variants push a single picture.

   The option applies to the webstore that you are configuring. If you have multiple webstores, you specify the option for each webstore separately.

   > [!TIP]
   > <b>Tip</b>:<br>To edit the <b>Push Image to Webstore</b> field, on the <b>Synchronization</b> FastTab, under <b>Push Data to Webstore</b>, <b>Items</b> must not be equal to <i>None</i>.

## Push behavior for gallery images

When <i>Product Image and Gallery</i> is selected, the WooCommerce Connector applies the following rules during item synchronization:

- The item picture is sent as the product image.
- The gallery images are sent after the item picture, in the order of the lines on the <b>Item Gallery Images</b> page.
- Only new and changed pictures are uploaded. Pictures that have not changed are not uploaded again.
- When you delete a gallery line in Business Central, the WooCommerce Connector removes the image from the WooCommerce gallery during the next item synchronization.

While the image synchronization feature is turned on, a push does not delete gallery images that you add directly in WooCommerce. This protection applies to every option in <b>Push Image to Webstore</b>, including <i>Product Image</i> and <i>None</i>.

## Demo video

<iframe width="350" height="197" loading="lazy" src="media/videos/image-synchronization/image-synchronization.html" title="Image synchronization"  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen style="border:1px solid; border-color:#0a0a0a;box-shadow:5px 5px 5px -5px #0a0a0a;border-radius:7px;margin-block-start:1em"></iframe>

## Related information

[Item images](item-images.md)  
[Items](items.md)  

## Feedback

To send feedback about this page, select the following link:

[srdjan@synfynal.com](mailto:srdjan@synfynal.com?subject=Documentation%20Feedback%20Product%20Docs:%20push-image-to-webstore)
