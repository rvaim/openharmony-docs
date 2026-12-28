---
kits: ["ArkTS Kit / 方舟编程语言"]
description: "介绍如何通过OH_JSVM_AddHandlerForGC()在垃圾回收前后的Prologue与Epilogue阶段注册自定义回调，感知GC行为以执行性能监控与调优。"
keywords: [OH_JSVM_AddHandlerForGC, OH_JSVM_RemoveHandlerForGC, 垃圾回收, GC回调, 回调注册, Prologue, Epilogue, JSVM_CB_TRIGGER_BEFORE_GC, 性能监控]
doctype: guide
status: active
---

# 使用JSVM-API感知JSVM引擎生命周期管理
<!--Kit: ArkTS-->
<!--Subsystem: arkcompiler-->
<!--Owner: @lijin1039-->
<!--Designer: @lijin1039-->
<!--Tester: @test_lzz-->
<!--Adviser: @k1ngqaquuu-->

## 简介

JSVM-API提供了注册回调函数的能力，用于监测JavaScript虚拟机的内存GC。开发者可以在垃圾回收前后添加自定义逻辑，从而在垃圾回收时执行优化、调试或性能监控操作。

从API版本18开始，支持通过[OH_JSVM_AddHandlerForGC()](../reference/common/capi-jsvm-h.md#oh_jsvm_addhandlerforgc)与[OH_JSVM_RemoveHandlerForGC()](../reference/common/capi-jsvm-h.md#oh_jsvm_removehandlerforgc)注册和移除在垃圾回收前后触发的自定义回调。

## 基本概念

在JavaScript中，内存的垃圾回收是自动进行的，用户并不直接感知JavaScript虚拟机的GC行为。每次GC执行之前，JS引擎会先进入一个"Prologue"阶段。每次GC执行之后，JS引擎会进入一个"Epilogue"阶段。"Prologue"阶段是GC的初始阶段，主要目标是做一些准备工作，以确保垃圾回收能够顺利进行。"Epilogue"阶段则是垃圾回收的最终清理和整理，确保内存恢复到一个正常的状态，并为下一次分配做好准备。在这两个阶段，JS引擎会分别调用用户提前注册的函数。用户可以在"Prologue"阶段所执行的注册函数中暂停某些任务、记录内存使用情况、执行性能调优等。在"Epilogue"阶段所执行的注册函数中，也可以去记录GC后的内存状态、启动后续的任务等等。

JSVM-API提供了OH_JSVM_AddHandlerForGC()接口，可以在VM中注册回调函数。通过传入JSVM_CB_TRIGGER_BEFORE_GC来控制回调函数在"Prologue"阶段执行；通过传入JSVM_CB_TRIGGER_AFTER_GC来控制回调函数在"Epilogue"阶段执行。通过OH_JSVM_RemoveHandlerForGC()，可以从VM中移除注册过的回调函数。

## 接口说明

| 接口                       | 功能说明                            |
|----------------------------|-------------------------------------|
| OH_JSVM_AddHandlerForGC         | 用于向VM中注册回调函数|
| OH_JSVM_RemoveHandlerForGC   | 用于从VM中移除注册过的回调函数|

## 使用示例

JSVM-API接口开发流程参考[使用JSVM-API实现JS与C/C++语言交互开发流程](use-jsvm-process.md)，本文仅对接口对应C++相关代码进行展示。

### OH_JSVM_AddHandlerForGC() & OH_JSVM_RemoveHandlerForGC()

可以多次调用OH_JSVM_AddHandlerForGC()向VM注册回调函数，所有注册的回调函数都会生效。注册时，以回调函数指针和native-data作为键。如果多次注册存在相同的键，则视为无效注册，并返回JSVM_INVALID_ARG错误码。在相同触发条件下，回调函数的回调顺序与注册顺序不严格一致。

通过OH_JSVM_RemoveHandlerForGC()可以从VM中移除注册过的回调函数。重复移除具有相同key的回调函数，则会判定为无效移除，并返回JSVM_INVALID_ARG错误码。

**cpp部分代码**

<!-- @[oh_jsvm_trigger_gc](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/UsageInstructionsTwo/triggergc/src/main/cpp/hello.cpp) -->

``` C++
#include <iostream>

static constexpr int EXPECTED_GC_DATA = 2024;
static bool g_beforeFlag1 = false;
static bool g_beforeFlag2 = false;
static bool g_afterFlag1 = false;
static bool g_afterFlag2 = false;
static bool g_afterFlag3 = false;

static void OnBeforeGC(JSVM_VM vm, JSVM_GCType gcType, JSVM_GCCallbackFlags flags, void *data)
{
    OH_LOG_INFO(LOG_APP, "== before GC ==");
    OH_LOG_INFO(LOG_APP, "gc type: %{public}d", gcType);
    OH_LOG_INFO(LOG_APP, "gc flag: %{public}d", flags);
    g_beforeFlag1 = true;
}

static void OnBeforeGC2(JSVM_VM vm, JSVM_GCType gcType, JSVM_GCCallbackFlags flags, void *data)
{
    OH_LOG_INFO(LOG_APP, "== before GC2 ==");
    OH_LOG_INFO(LOG_APP, "gc type: %{public}d", gcType);
    OH_LOG_INFO(LOG_APP, "gc flag: %{public}d", flags);
    int val = *static_cast<int *>(data);
    OH_LOG_INFO(LOG_APP, "data: %{public}d", val);
    if (val == EXPECTED_GC_DATA) {
        g_beforeFlag2 = true;
    }
}

static void OnAfterGC(JSVM_VM vm, JSVM_GCType gcType, JSVM_GCCallbackFlags flags, void *data)
{
    g_afterFlag1 = true;
}

static void OnAfterGC2(JSVM_VM vm, JSVM_GCType gcType, JSVM_GCCallbackFlags flags, void *data)
{
    g_afterFlag2 = true;
}

// 仅用于测试移除未注册回调场景，预期不会被触发
static void OnAfterGC3(JSVM_VM vm, JSVM_GCType gcType, JSVM_GCCallbackFlags flags, void *data)
{
    g_afterFlag3 = true;
}

static JSVM_Value TriggerGC(JSVM_Env env, JSVM_CallbackInfo info)
{
    bool removeRepeated = false;
    bool removeNotAdded = false;
    bool addRepeated = false;
    g_beforeFlag1 = false;
    g_beforeFlag2 = false;
    g_afterFlag1 = false;
    g_afterFlag2 = false;
    g_afterFlag3 = false;
    JSVM_VM vm;
    OH_JSVM_GetVM(env, &vm);
    int data = EXPECTED_GC_DATA;
    JSVM_CALL(OH_JSVM_AddHandlerForGC(vm, JSVM_CB_TRIGGER_BEFORE_GC, OnBeforeGC, JSVM_GC_TYPE_ALL, nullptr));
    JSVM_CALL(OH_JSVM_AddHandlerForGC(vm, JSVM_CB_TRIGGER_BEFORE_GC, OnBeforeGC2, JSVM_GC_TYPE_ALL, &data));
    JSVM_CALL(OH_JSVM_AddHandlerForGC(vm, JSVM_CB_TRIGGER_AFTER_GC, OnAfterGC, JSVM_GC_TYPE_ALL, nullptr));
    JSVM_CALL(OH_JSVM_AddHandlerForGC(vm, JSVM_CB_TRIGGER_AFTER_GC, OnAfterGC2, JSVM_GC_TYPE_ALL, nullptr));
    if (OH_JSVM_AddHandlerForGC(vm, JSVM_CB_TRIGGER_AFTER_GC, OnAfterGC2, JSVM_GC_TYPE_ALL, nullptr) ==
        JSVM_INVALID_ARG) {
        addRepeated = true;
    }
    JSVM_CALL(OH_JSVM_RemoveHandlerForGC(vm, JSVM_CB_TRIGGER_AFTER_GC, OnAfterGC2, nullptr));
    if (OH_JSVM_RemoveHandlerForGC(vm, JSVM_CB_TRIGGER_AFTER_GC, OnAfterGC2, nullptr) == JSVM_INVALID_ARG) {
        removeRepeated = true;
    }
    if (OH_JSVM_RemoveHandlerForGC(vm, JSVM_CB_TRIGGER_AFTER_GC, OnAfterGC3, nullptr) == JSVM_INVALID_ARG) {
        removeNotAdded = true;
    }
    JSVM_CALL(OH_JSVM_MemoryPressureNotification(env, JSVM_MEMORY_PRESSURE_LEVEL_CRITICAL));
    if (g_beforeFlag1 && g_beforeFlag2 && g_afterFlag1 && !g_afterFlag2 && !g_afterFlag3 &&
        removeRepeated && removeNotAdded && addRepeated) {
        OH_LOG_INFO(LOG_APP, "JSVM Trigger GC: success");
    } else {
        OH_LOG_ERROR(LOG_APP, "JSVM Trigger GC: failed");
    }
    JSVM_Value checked;
    OH_JSVM_GetBoolean(env, true, &checked);
    return checked;
}

static JSVM_CallbackStruct param[] = {
    {.data = nullptr, .callback = TriggerGC},
};
static JSVM_PropertyDescriptor descriptor[] = {
    {"triggerGC", nullptr, &param[0], nullptr, nullptr, nullptr, JSVM_DEFAULT},
};
const char *SRC_CALL_NATIVE = R"JS(triggerGC();)JS";
```
**样例测试JS**
```cpp
const char *srcCallNative = R"JS(triggerGC();)JS";
```
**执行结果**

在LOG中输出下面结果：
```txt
== before GC ==
gc type: 4
gc flag: 4
== before GC2 ==
gc type: 4
gc flag: 4
data: 2024
JSVM Trigger GC: success
```