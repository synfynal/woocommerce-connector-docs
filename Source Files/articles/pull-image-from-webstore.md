---
title: Pull image from webstore
description: Learn how to configure the pull of item and item variant images, including item gallery images, from your webstore to Business Central.
author: Bryon Burke
product: WooCommerce Connector Help
version: 1.0
audience: external
localization differences: No
date: 12/06/2026
---

<!-- markdownlint-disable MD006 MD007 MD009 MD024 MD025 MD033 MD060 -->
<!--// cspell:ignore  markdownlint allowfullscreen keyframes webstore autoplay woocommerce webstores -->

# Pull image from webstore

You can configure the WooCommerce Connector to control how item and item variant image data is pulled from your webstore to Business Central during item synchronization. Depending on the option that you select, the WooCommerce Connector pulls only the product image, or the product image and the gallery images of the product.

## To configure how item and item variant image data is pulled from your webstore to Business Central during item synchronization

1. Select <b>Search</b> (<kbd>Alt</kbd>+<kbd>Q</kbd>) <img src="media/ui-search/search_small.png" alt="Tell me what you want to do">, enter <i>woocommerce connector setup</i>, and then select the related link.

   The <b>WooCommerce Connector Setup</b> page opens.

1. If multiple setups exist, select the setup that you want to configure, and then on the action bar, select <b>Manage</b> > <b>Edit</b>.

   The <b>WooCommerce Connector Setup</b> page opens.

1. On the <b>Advanced Features</b> FastTab, under <b>Image Synchronization</b>, in <b>Pull Image from Webstore</b>, specify one of the following options:
     - <i>None</i>: The WooCommerce Connector does not import item and item variant pictures from your webstore to Business Central.
     - <i>Product Image</i>: The WooCommerce Connector imports the product image from your webstore as the item picture and as the item variant pictures.
     - <i>Product Image and Gallery</i>: The WooCommerce Connector imports the product image as the item picture, and then imports the gallery images of the product to the item. Item variants pull a single picture.

   The option applies to the webstore that you are configuring. If you have multiple webstores, you specify the option for each webstore separately.

   > [!TIP]
   > <b>Tip</b>:<br>To edit the <b>Pull Image from Webstore</b> field, on the <b>Synchronization</b> FastTab, under <b>Pull Data from Webstore</b>, <b>Items</b> must not be equal to <i>None</i>.

## When gallery images are pulled

When <i>Product Image and Gallery</i> is selected, the WooCommerce Connector imports the product image and the gallery images in the following situations:

- During item synchronization.
- When you map an item to a webstore product, which is when the <b>Webstore ID</b> of the item is set.
- When you select <b>Pull Images from Webstore</b> for an item.

## Pull behavior for gallery images

When <i>Product Image and Gallery</i> is selected, the WooCommerce Connector applies the following rules:

- During a scheduled synchronization, the WooCommerce Connector imports a gallery picture only where the picture is missing in Business Central. A gallery picture that already exists in Business Central is never replaced.
- The item picture is updated when the product image in your webstore changes.
- When you delete an image in WooCommerce, the WooCommerce Connector removes the image from Business Central.
- To replace the item picture and the gallery images in Business Central with the images from your webstore, select <b>Pull Images from Webstore</b> for the item.

## Demo video

<iframe width="350" height="197" loading="lazy" src="media/videos/image-synchronization/image-synchronization.html" title="Image synchronization"  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen style="border:1px solid; border-color:#0a0a0a;box-shadow:5px 5px 5px -5px #0a0a0a;border-radius:7px;margin-block-start:1em"></iframe>

## Related information

[Item images](item-images.md)  
[Items](items.md)  

## Feedback

To send feedback about this page, select the following link:

[srdjan@synfynal.com](mailto:srdjan@synfynal.com?subject=Documentation%20Feedback%20Product%20Docs:%20pull-image-from-webstore)
