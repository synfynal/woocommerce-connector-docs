---
title: Synchronize images
description: Learn about item and product images, including item gallery images, and how the WooCommerce Connector synchronizes them.
author: Bryon Burke
product: WooCommerce Connector Help
version: 1.0
audience: external
localization differences: No
date: 12/06/2026
---

<!-- markdownlint-disable MD006 MD007 MD009 MD024 MD025 MD033 MD060 -->
<!--// cspell:ignore  markdownlint allowfullscreen keyframes webstore autoplay webstores -->

# Synchronize images

The WooCommerce Connector includes an image synchronization feature that provides the capability to seamlessly synchronize product images between Business Central and WooCommerce in both directions for items and item variants. The feature uploads images from Business Central to WooCommerce products, including product gallery images, and downloads images from WooCommerce into item and variant records in Business Central. Synchronization can run manually or automatically, handles image metadata, avoids duplicates, and logs all actions for traceability. This functionality ensures consistent and up-to-date product visuals across both platforms.

> [!NOTE]
> <b>Note</b>:<br>The image synchronization feature is only available as a separately purchased module. To learn more, go to [Additional paid features](additional-paid-features.md).

## Feature details

- Supports both push operations from Business Central to WooCommerce and pull operations from WooCommerce to Business Central for image data.

- Maintains consistent and current images for items and item variants.

- Synchronizes the product image and the product gallery images of items. Item variants synchronize a single picture.

- Protects the gallery images that you add directly in WooCommerce.

- Eliminates manual image handling to reduce errors and save time, especially when managing large product catalogs.

- Delivers a consistent visual experience across platforms while streamlining internal image management workflows.

- Scales to support growing catalogs, from small shops to large retailers with thousands of items.

## Perform an image synchronization

Before performing an image synchronization, you must complete some configuration. To learn more about item image configuration, go to [Item images](item-images.md).

Image synchronization occurs when you synchronize items. To learn more about synchronizing items, go to [Synchronize items](synchronize-items.md).

## Gallery image synchronization

The options in <b>Push Image to Webstore</b> and <b>Pull Image from Webstore</b> determine which images the WooCommerce Connector synchronizes. When you select <i>Product Image and Gallery</i>, the WooCommerce Connector synchronizes the gallery images of an item in addition to the item picture. You set the options for each webstore.

You manage the gallery images of an item on the <b>Item Gallery Images</b> page. Each line on the page is one gallery image. The WooCommerce Connector sends the gallery images to WooCommerce after the item picture, in line order.

### Protection of WooCommerce galleries

While the image synchronization feature is turned on, the WooCommerce Connector records the WooCommerce IDs of the gallery images of each product. The WooCommerce Connector records the IDs regardless of the options that are selected in <b>Push Image to Webstore</b> and <b>Pull Image from Webstore</b>.

Because of this protection, a push does not delete the gallery images that you add directly in WooCommerce. These images appear on the <b>Item Gallery Images</b> page with the <i>In webstore only</i> value in the <b>Picture</b> column. The WooCommerce Connector does not copy the picture of an image with this value to Business Central.

### Existing webstores

After you turn on the image synchronization feature, the WooCommerce Connector performs a one-time pass for each webstore in the background. The WooCommerce Connector records the gallery image IDs of every item that is already synchronized to the webstore. The WooCommerce Connector also imports the pictures that are missing in Business Central, according to the option that is selected in <b>Pull Image from Webstore</b>. The pass runs one time for each webstore.

### Multiple webstores

Each item has one gallery that all webstores share. When you remove an image from one webstore, the image stays in Business Central while another webstore still uses the image.

### Limitations

- Item variants synchronize a single picture. Item variants do not have galleries.
- The WooCommerce Connector does not automatically convert the existing pictures in Business Central to gallery images. You fill a gallery by adding images, or by pulling the images from your webstore.

## Demo video

<iframe width="350" height="197" loading="lazy" src="media/videos/image-synchronization/image-synchronization.html" title="Image synchronization"  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen style="border:1px solid; border-color:#0a0a0a;box-shadow:5px 5px 5px -5px #0a0a0a;border-radius:7px;margin-block-start:1em"></iframe>

## Related information

[Item images](item-images.md)  
[Items](items.md)  

## Feedback

To send feedback about this page, select the following link:

[srdjan@synfynal.com](mailto:srdjan@synfynal.com?subject=Documentation%20Feedback%20Product%20Docs:%20image-synchronization)
