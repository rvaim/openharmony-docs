---
kits: ["ArkGraphics 2D / 方舟2D图形服务"]
description: "基于effectKit的Filter接口对离线图像添加模糊、高亮、灰度和反色等视觉效果，适用于应用层离线图像处理与视觉增强场景。"
keywords: [effectKit, Filter, 模糊效果, 高亮效果, 灰度效果, 反色效果]
doctype: guide
status: active
---

# 添加图像效果 (ArkTS)

<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Multimedia-->
<!--Owner: @hanamaru-->
<!--Designer: @chensiyi_CE-->
<!--Tester: @yhl0101-->
<!--Adviser: @ge-yafang-->

## 场景介绍

在离线处理图像时，可以进行一些图像效果的设置以获取视觉上的不同呈现，比如设置图像模糊程度、调节图像亮度和灰度、设置图像反色等。

主要基于[@ohos.effectKit (图像效果)](../reference/apis-arkgraphics2d/js-apis-effectKit.md)模块的滤镜（Filter）设置不同的图像效果。

## 开发步骤
1. 导入依赖的相关模块。

   ```ts
   import { image } from '@kit.ImageKit';
   import { effectKit } from '@kit.ArkGraphics2D';
   ```

2. 获取待处理的image.PixelMap像素图对象。

   可通过图片解码等方式获得，具体可参考[使用ImageSource完成图片解码](../media/image/image-decoding.md)。使用[image.createImageSource()](../reference/apis-image-kit/arkts-apis-image-f.md#imagecreateimagesource)接口创建图像源，再调用[createPixelMap()](../reference/apis-image-kit/arkts-apis-image-ImageSource.md#createpixelmap7)接口解码获取PixelMap对象。

   ```ts
   // 通过图片解码获取待处理图像的PixelMap，imageBuffer为读取到的图片数据
   let imageSource = image.createImageSource(imageBuffer);
   let pixelMap: image.PixelMap = await imageSource.createPixelMap();
   ```

3. 使用[effectKit.createEffect()](../reference/apis-arkgraphics2d/js-apis-effectKit.md#effectkitcreateeffect)接口，基于待处理的PixelMap创建Filter实例，创建失败时返回null。

   ```ts
   // 创建Filter实例
   let headFilter = effectKit.createEffect(pixelMap);
   if (headFilter == null) {
     console.error('Failed to create the filter.');
     return;
   }
   ```

4. 按需给滤镜添加不同的图像效果，支持通过链式调用组合多种效果。
    - 可使用[blur()](../reference/apis-arkgraphics2d/js-apis-effectKit.md#blur)接口在滤镜中添加模糊效果。

      ```ts
      let radius = 20; // 模糊半径，单位为px
      headFilter.blur(radius);
      ```

    - 可使用[brightness()](../reference/apis-arkgraphics2d/js-apis-effectKit.md#brightness)接口在滤镜中添加高亮效果。

      ```ts
      let bright = 0.5; // 高亮程度(0~1)
      headFilter.brightness(bright);
      ```

    - 可使用[grayscale()](../reference/apis-arkgraphics2d/js-apis-effectKit.md#grayscale)接口在滤镜中添加灰度效果。

      ```ts
      headFilter.grayscale();
      ```

    - 可使用[invert()](../reference/apis-arkgraphics2d/js-apis-effectKit.md#invert12)接口在滤镜中添加反色效果。

      ```ts
      headFilter.invert();
      ```

5. 使用[getEffectPixelMap()](../reference/apis-arkgraphics2d/js-apis-effectKit.md#geteffectpixelmap11)接口获取经过滤镜处理后的image.PixelMap像素图对象，常用于图片处理后需要保存或显示结果的场景。

   ```ts
   // 获取处理后的图像
   headFilter.getEffectPixelMap(false).then((data: image.PixelMap) => {
     console.info('getPixelBytesNumber = ' + data.getPixelBytesNumber());
   });
   ```

6. 从API版本26.1.0开始，支持使用[releaseGpuContext()](../reference/apis-arkgraphics2d/js-apis-effectKit.md#releasegpucontext)接口释放渲染过程中占用的GPU资源，以避免长期占用内存。

   该接口需在本线程短期内不再进行渲染时调用，否则下次渲染将产生额外的资源重新分配开销。

   ```ts
   // 释放本线程使用的与GPU设备相关的内存
   headFilter.releaseGpuContext();
   ```
