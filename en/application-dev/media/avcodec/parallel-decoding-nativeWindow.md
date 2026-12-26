---
kits: ["AVCodec Kit / Audio and Video Codec Services"]
description: "Describes using NativeImage to create a temporary Surface and start a video decoder before XComponent or OpenGL post-processing is ready, then redirecting output when the actual consumer is ready to remove decoder creation dependencies."
keywords: [NativeWindow, NativeImage, Surface, video decoder creation, XComponent, OpenGL post-processing]
doctype: faq
status: active
---

# Concurrently Creating a Video Decoder and Initializing NativeWindow

<!--Kit: AVCodec Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @rchdlee-->
<!--Designer: @dpy2650--->
<!--Tester: @cyakee-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=842025c17f8eb853c02cd979228099880e5957ad translatedAt=2026-12-18T10:05:00.115Z nl=1 -->

## When to Use

To ensure that a video decoder can be created and run properly in surface mode, you can create an empty surface before the **XComponent** is created or the OpenGL post-processing (NativeImage) is initialized.


## How to Develop

The following describes how to concurrently create a video decoder and initialize NativeWindow. This approach ensures that the video decoder can be set up and executed properly, even before the surface consumer is ready.

**Linking Dynamic Libraries**

```cmake
target_link_libraries(sample PUBLIC libnative_image.so)
target_link_libraries(sample PUBLIC libnative_window.so)
target_link_libraries(sample PUBLIC libnative_buffer.so)
target_link_libraries(sample PUBLIC libnative_media_vdec.so)
```

> **NOTE**
>
> The word **sample** in the preceding code snippet is only an example. Use the actual project directory name.
>

**Including Header Files**

```c++
#include <iostream>
#include <string>
#include <native_image/native_image.h>
#include <native_window/external_window.h>
#include <native_buffer/native_buffer.h>
#include <multimedia/player_framework/native_avcodec_videodecoder.h>
```

1. Create an OH_NativeImage instance.

   ```c++
   // Create a NativeImage instance as the surface consumer.
   OH_NativeImage* image = OH_ConsumerSurface_Create();
   ```

2. Obtain the NativeWindow instance that functions as the producer.

   ```c++
   // Obtain the producer NativeWindow.
   OHNativeWindow* nativeImageWindow = OH_NativeImage_AcquireNativeWindow(image);
   ```

3. Set the width and height of the NativeWindow instance.

   ```c++
   int code = SET_BUFFER_GEOMETRY;
   int32_t width = 800;
   int32_t height = 600;
   int32_t ret = OH_NativeWindow_NativeWindowHandleOpt(nativeImageWindow, code, width, height);
   if (ret != AV_ERR_OK) {
       // Handle exceptions.
   }
   ```

4. Register a callback function for the NativeImage instance.

   Register an [OH_OnFrameAvailableListener](../../reference/apis-arkgraphics2d/capi-oh-nativeimage-oh-onframeavailablelistener.md) for the OH_NativeImage instance. The listener contains the following members:

   - **context**: user-defined context information.
   - **onFrameAvailable**: callback invoked when a buffer is available.

   ```c++
   // Implement the frame available callback.
   static void OnFrameAvailable(void *context)
   {
       OH_NativeImage *image = static_cast<OH_NativeImage *>(context);
       OHNativeWindowBuffer *buffer = nullptr;
       int fenceFd = -1;
       int32_t ret = OH_NativeImage_AcquireNativeWindowBuffer(image, &buffer, &fenceFd);
       if (ret != AV_ERR_OK) {
           return;
       }
       ret = OH_NativeImage_ReleaseNativeWindowBuffer(image, buffer, fenceFd);
       if (ret != AV_ERR_OK) {
           // Handle exceptions.
       }
   }

   // Set the callback listener.
   OH_OnFrameAvailableListener listener = {image, OnFrameAvailable};
   // Register the frame available callback.
   ret = OH_NativeImage_SetOnFrameAvailableListener(image, listener);
   if (ret != AV_ERR_OK) {
       // Handle exceptions.
   }
   ```

   > **NOTE**
   >
   > In this example, the callback function just retrieves and releases the buffer. You can customize and expand the callback function based on service requirements.

5. Configure the decoder.

   For details, see step 5 in [Video Decoding in Surface Mode](video-decoding.md#surface-mode).

6. Set the surface.

   Before the actual surface consumer is created, you can use the temporarily created consumer to connect to the decoder.

   In the code snippet below, the following variable is used:
   - **videoDec**: pointer to the video decoder instance. For details, see step 2 in [Video Decoding in Surface Mode](video-decoding.md#surface-mode).

   ```c++
   ret = OH_VideoDecoder_SetSurface(videoDec, nativeImageWindow);
   if (ret != AV_ERR_OK) {
       // Handle exceptions.
   }
   ```

7. Start the decoder.

   For details, see step 8 in [Video Decoding in Surface Mode](video-decoding.md#surface-mode).

8. Switch to the application's actual surface.

   After the actual surface consumer is created, call **OH_VideoDecoder_SetSurface** to redirect the decoded output to the new surface.

   You can obtain **nativeWindow** in either of the following ways:
   1. If the decoded output is displayed directly, obtain it from the XComponent. For details, see [XComponent](../../reference/apis-arkui/arkui-ts/ts-basic-components-xcomponent.md).
   2. If OpenGL post-processing is performed after decoding, obtain it from NativeImage. For details, see [NativeImage](../../graphics/native-image-guidelines.md).

   ```c++
   ret = OH_VideoDecoder_SetSurface(videoDec, nativeWindow);
   if (ret != AV_ERR_OK) {
       // Handle exceptions.
   }
   ```

9. Unregister the callback of NativeImage and destroy the **OH_NativeImage** instance.

   After calling **OH_VideoDecoder_Destroy**, call **OH_NativeImage_UnsetOnFrameAvailableListener** to unregister the frame available callback, and then call **OH_NativeImage_Destroy** to destroy the **OH_NativeImage** instance.

   ```c++
   // Unregister the frame available callback.
   ret = OH_NativeImage_UnsetOnFrameAvailableListener(image);
   if (ret != AV_ERR_OK) {
      // Exception handling.
   }

   // Destroy the OH_NativeImage instance.
   OH_NativeImage_Destroy(&image);
   ```