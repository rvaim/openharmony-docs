---
kits: ["ArkGraphics 2D"]
description: "Use the Filter API of effectKit to apply blur, brightness, grayscale, and color inversion effects to images offline in ArkTS applications."
keywords: [effectKit, Filter, blur, brightness, grayscale, color inversion]
doctype: guide
status: active
---

# Adding Image Effects (ArkTS)

<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Multimedia-->
<!--Owner: @hanamaru-->
<!--Designer: @chensiyi_CE-->
<!--Tester: @yhl0101-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=80a6543eff0cbfbbe95d4e3265fef556d642dfb1 translatedAt=2026-12-29T01:55:29.429Z nl=1 -->

## When to Use

When processing images offline, you can adjust the blur, brightness, and grayscale levels or invert the colors to achieve different visual effects.

Use the **Filter** class in the [@ohos.effectKit (Image Effects)](../reference/apis-arkgraphics2d/js-apis-effectKit.md) module to apply these effects.

## How to Develop
1. Import the required modules.

   ```ts
   import { image } from '@kit.ImageKit';
   import { effectKit } from '@kit.ArkGraphics2D';
   ```

2. Obtain an **image.PixelMap** object for the image to process.

   You can obtain a **PixelMap** by decoding an image. For details, see [Using ImageSource to Decode Images](../media/image/image-decoding.md). Call [image.createImageSource()](../reference/apis-image-kit/arkts-apis-image-f.md#imagecreateimagesource) to create an image source, and then call [createPixelMap()](../reference/apis-image-kit/arkts-apis-image-ImageSource.md#createpixelmap7) to decode the image into a **PixelMap**.

   ```ts
   // Decode the image data in imageBuffer to obtain the PixelMap to process.
   let imageSource = image.createImageSource(imageBuffer);
   let pixelMap: image.PixelMap = await imageSource.createPixelMap();
   ```

3. Call [effectKit.createEffect()](../reference/apis-arkgraphics2d/js-apis-effectKit.md#effectkitcreateeffect) to create a **Filter** instance from the **PixelMap**. The function returns **null** if it fails to create the instance.

   ```ts
   // Create a Filter instance.
   let headFilter = effectKit.createEffect(pixelMap);
   if (headFilter == null) {
     console.error('Failed to create the filter.');
     return;
   }
   ```

4. Add the desired effects to the filter. You can chain method calls to combine multiple effects.
    - Call [blur()](../reference/apis-arkgraphics2d/js-apis-effectKit.md#blur) to blur the image.

      ```ts
      let radius = 20; // Blur radius in px.
      headFilter.blur(radius);
      ```

    - Call [brightness()](../reference/apis-arkgraphics2d/js-apis-effectKit.md#brightness) to adjust the image brightness.

      ```ts
      let bright = 0.5; // Brightness level (0 to 1).
      headFilter.brightness(bright);
      ```

    - Call [grayscale()](../reference/apis-arkgraphics2d/js-apis-effectKit.md#grayscale) to apply a grayscale effect.

      ```ts
      headFilter.grayscale();
      ```

    - Call [invert()](../reference/apis-arkgraphics2d/js-apis-effectKit.md#invert12) to invert the image colors.

      ```ts
      headFilter.invert();
      ```

5. Call [getEffectPixelMap()](../reference/apis-arkgraphics2d/js-apis-effectKit.md#geteffectpixelmap11) to obtain the filtered **image.PixelMap**. You can then save or display the processed image.

   ```ts
   // Obtain the processed image.
   headFilter.getEffectPixelMap(false).then((data: image.PixelMap) => {
     console.info('getPixelBytesNumber = ' + data.getPixelBytesNumber());
   });
   ```

6. Starting from API version 26.1.0, you can call **releaseGpuContext()** to free GPU resources after rendering and avoid holding memory for an extended period.

   Call this method only if the current thread will not render again soon. Otherwise, the system must reallocate resources the next time the thread renders, which incurs additional overhead.

   ```ts
   // Release the GPU memory used by this thread.
   headFilter.releaseGpuContext();
   ```
