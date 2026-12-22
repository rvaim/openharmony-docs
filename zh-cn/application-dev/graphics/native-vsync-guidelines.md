---
kits: ["ArkGraphics 2D / 方舟2D图形服务"]
description: "介绍如何获取系统VSync信号"
keywords: [VSync, NativeVsync, 系统VSync信号, VSync线程, VSync回调函数]
doctype: guide
status: active
---

# NativeVSync开发指导 (C/C++)
<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Graphics-->
<!--Owner: @opasser; @zlGiteelz-->
<!--Designer: @conan13234-->
<!--Tester: @nobuggers-->
<!--Adviser: @ge-yafang-->
## 场景介绍

NativeVSync模块用于获取系统VSync信号，提供OH_NativeVSync实例的创建、销毁及设置VSync回调函数的功能。NativeVSync模块的优势包括：直接获取系统底层VSync信号，使渲染节奏与屏幕刷新对齐，减少画面撕裂；提供Native C/C++接口，性能开销低，适合对帧率敏感的图形渲染场景。该模块适用于需要与系统显示刷新率同步的场景，例如自定义动画渲染、游戏画面同步、UI帧率调度等，开发者可基于VSync信号实现精准的帧调度。

## 开发步骤

以下步骤描述如何使用NativeVSync提供的Native API接口创建和销毁OH_NativeVSync实例，以及如何设置VSync回调函数。详细的接口说明请参考[NativeVsync](../reference/apis-arkgraphics2d/capi-nativevsync.md)。

**添加动态链接库**

CMakeLists.txt中添加以下库文件。
```txt
libnative_vsync.so
```

**引入头文件**
```c++
#include <native_vsync/native_vsync.h>
```

1. **定义VSync回调函数**。

    通过[OH_NativeVSync_FrameCallback()](../reference/apis-arkgraphics2d/capi-native-vsync-h.md#oh_nativevsync_framecallback)定义回调函数，其中timestamp表示VSync信号的时间戳，data为回调函数入参。回调在vsync线程中执行，回调函数中访问共享数据时需注意线程安全，否则可能导致数据竞争。示例代码如下所示：
    <!-- @[vsync_callback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkGraphics2D/NdkNativeImage/entry/src/main/cpp/render/render_engine.cpp) -->
    
    ``` C++
    void RenderEngine::OnVsync(long long timestamp, void *data)
    {
        OH_LOG_Print(LOG_APP, LOG_DEBUG, LOG_PRINT_DOMAIN, "RenderEngine", "OnVsync %{public}lld.", timestamp);
        auto renderEngine = reinterpret_cast<RenderEngine *>(data);
        if (renderEngine == nullptr) {
            return;
        }
    
        renderEngine->vSyncCnt_++;
        renderEngine->wakeUpCond_.notify_one();
    }
    ```

2. **创建OH_NativeVSync实例**。

    调用[OH_NativeVSync_Create()](../reference/apis-arkgraphics2d/capi-native-vsync-h.md#oh_nativevsync_create)接口创建OH_NativeVSync实例，每次调用都会产生一个新的实例并创建一个独立的vsync线程接收处理回调。本接口需要与[OH_NativeVSync_Destroy()](../reference/apis-arkgraphics2d/capi-native-vsync-h.md#oh_nativevsync_destroy)接口配合使用，否则会存在内存泄漏。示例代码如下所示：
    <!-- @[create_vsync](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkGraphics2D/NdkNativeImage/entry/src/main/cpp/render/render_engine.cpp) -->
    
    ``` C++
    const char* demoName = "NativeImageSample";
    nativeVsync_ = OH_NativeVSync_Create(demoName, strlen(demoName));
    ```

3. **设置期望帧率范围**。

    从API版本20开始，支持使用[OH_NativeVSync_SetExpectedFrameRateRange()](../reference/apis-arkgraphics2d/capi-native-vsync-h.md#oh_nativevsync_setexpectedframeraterange)设置期望帧率范围。实际帧率可能因系统功耗、性能和硬件规格等限制而与设置的期望值不一致。示例代码如下所示：
    <!-- @[set_expected_frame_rate_range](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkGraphics2D/NdkNativeImage/entry/src/main/cpp/render/render_engine.cpp) -->  
    
    ``` C++
    constexpr int32_t MIN_FRAME_RATE = 60;  // 最低帧率60fps
    constexpr int32_t MAX_FRAME_RATE = 120;  // 最高帧率120fps
    constexpr int32_t EXPECTED_FRAME_RATE = 90;  // 期望帧率90fps
    // ...
    OH_NativeVSync_ExpectedRateRange range;
    range.min = MIN_FRAME_RATE;
    range.max = MAX_FRAME_RATE;
    range.expected = EXPECTED_FRAME_RATE;
    int32_t ret = OH_NativeVSync_SetExpectedFrameRateRange(nativeVsync_, &range);
    if (ret != 0) {
        OH_LOG_Print(LOG_APP, LOG_ERROR, LOG_PRINT_DOMAIN, "RenderEngine",
                     "OH_NativeVSync_SetExpectedFrameRateRange failed, ret: %{public}d", ret);
    }
    ```

4. **请求下一次VSync信号并设置回调函数**。

    调用[OH_NativeVSync_RequestFrame()](../reference/apis-arkgraphics2d/capi-native-vsync-h.md#oh_nativevsync_requestframe)接口请求下一次VSync信号，当信号到来时，调用回调函数callback。该接口为一次性请求，如需持续接收需再次请求。可通过[OH_NativeVSync_GetPeriod()](../reference/apis-arkgraphics2d/capi-native-vsync-h.md#oh_nativevsync_getperiod)接口获取当前VSync信号周期。示例代码如下所示：
    <!-- @[request_vsync](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkGraphics2D/NdkNativeImage/entry/src/main/cpp/render/render_engine.cpp) -->
    
    ``` C++
    wakeUpCond_.wait(lock, [this]() { return wakeUp_ || vSyncCnt_ > 0; });
    wakeUp_ = false;
    if (vSyncCnt_ > 0) {
        vSyncCnt_--;
        (void)OH_NativeVSync_RequestFrame(nativeVsync_, &RenderEngine::OnVsync, this);
        OH_NativeVSync_GetPeriod(nativeVsync_, &period);
    }
    ```


5. **销毁OH_NativeVSync实例**。

   调用[OH_NativeVSync_Destroy()](../reference/apis-arkgraphics2d/capi-native-vsync-h.md#oh_nativevsync_destroy)接口销毁OH_NativeVSync实例。调用此接口销毁实例后，该实例将不可再用，后续对该实例的任何操作都将导致野指针或未定义行为，请确保在销毁前已完成所有必要的VSync请求处理，且销毁后不要再使用该实例。示例代码如下所示：
    <!-- @[destroy_vsync](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkGraphics2D/NdkNativeImage/entry/src/main/cpp/render/render_engine.cpp) -->
    
    ``` C++
    OH_NativeVSync_Destroy(nativeVsync_);
    nativeVsync_ = nullptr;
    ```

## 相关实例

针对NativeVSync的开发，有以下相关实例可供参考：

- [基于NdkNativeImage的平滑渐变动画效果（API12）](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkGraphics2D/NdkNativeImage)