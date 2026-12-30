---
kits: ["ArkTS Kit / 方舟编程语言"]
description: "介绍如何为虚拟机设置OOM、致命错误与未捕获Promise拒绝的定制化处理函数，异常触发时执行清理或日志记录，避免程序直接崩溃。"
keywords: [OH_JSVM_SetHandlerForOOMError, OH_JSVM_SetHandlerForFatalError, OH_JSVM_SetHandlerForPromiseReject, OOM Error, Fatal Error, Promise Reject, 异常处理回调, 定制化处理]
doctype: guide
status: active
---

# 使用JSVM-API进行异常的定制化处理

<!--Kit: ArkTS-->
<!--Subsystem: arkcompiler-->
<!--Owner: @lijin1039-->
<!--Designer: @lijin1039-->
<!--Tester: @test_lzz-->
<!--Adviser: @k1ngqaquuu-->

## 简介

从API版本18开始，支持通过[OH_JSVM_SetHandlerForOOMError()](../reference/common/capi-jsvm-h.md#oh_jsvm_sethandlerforoomerror)、[OH_JSVM_SetHandlerForFatalError()](../reference/common/capi-jsvm-h.md#oh_jsvm_sethandlerforfatalerror)、[OH_JSVM_SetHandlerForPromiseReject()](../reference/common/capi-jsvm-h.md#oh_jsvm_sethandlerforpromisereject)为虚拟机设置内存溢出（Out of Memory，OOM）、致命错误与未捕获Promise拒绝的定制化处理函数，帮助开发者管理运行时错误和异常。

## 基本概念

当JS引擎遇到内存不足的问题时，系统会抛出一个OOM Error，如果开发者提前向JS引擎中注册了OOM Error的处理函数，系统就会调用这个设置的处理函数，开发者可以在处理函数中执行一些清理或者日志记录操作。

当JS引擎发生致命错误，例如执行JavaScript代码时出现无法恢复的错误，系统会抛出一个Fatal Error，并调用用户预先设置的处理函数。在该处理函数中，可以输出额外日志或报告错误，避免程序直接崩溃。

当JavaScript中的Promise被拒绝，而这个拒绝又没有被catch处理时，系统就会抛出一个Promise Reject，同时系统会调用用户提前设置的处理Promise Reject的函数。在这个处理函数中，用户可以处理未捕获的Promise拒绝。

## 接口说明

| 接口                       | 功能说明                            |
|----------------------------|-------------------------------------|
| OH_JSVM_SetHandlerForOOMError         | 用于在VM中设置处理OOM Error的函数|
| OH_JSVM_SetHandlerForFatalError   | 用于在VM中设置处理Fatal Error的函数|
| OH_JSVM_SetHandlerForPromiseReject | 用于在VM中设置处理Promise Reject的函数 |

## 使用示例

JSVM-API接口开发流程参考[使用JSVM-API实现JS与C/C++语言交互开发流程](use-jsvm-process.md)，本文仅对接口对应C++相关代码进行展示。

### OH_JSVM_SetHandlerForOOMError()

通过OH_JSVM_SetHandlerForOOMError()，用户可以设置处理OOM Error的函数。当多次调用这个API进行函数设置时，仅最后一次设置会生效。当用户传入的设置函数为NULL时，则表示取消之前设置的处理函数。

**cpp部分代码：**

<!-- @[oh_jsvm_set_handler_for_oom_error](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/UsageInstructionsTwo/oomerror/src/main/cpp/hello.cpp) -->

``` C++
#include <csetjmp>
#include <vector>

static constexpr int OOM_LOOP_COUNT = 1000;
static constexpr size_t LARGE_ARRAY_LEN = 0xffffff;
static jmp_buf g_buf;
static bool g_oomHandlerFinished = false;

static void OnOOMError(const char *location, const char *detail, bool isHeapOOM)
{
    g_oomHandlerFinished = true;
    longjmp(g_buf, 1);
}

static JSVM_Value TriggerOOMError(JSVM_Env env, JSVM_CallbackInfo info)
{
    g_oomHandlerFinished = false;
    JSVM_VM vm;
    JSVM_CALL(OH_JSVM_GetVM(env, &vm));
    JSVM_CALL(OH_JSVM_SetHandlerForOOMError(vm, OnOOMError));
    bool oomed = false;
    setjmp(g_buf);
    if (!oomed) {
        oomed = true;
        std::vector<JSVM_Value> arrayVec;
        for (int i = 0; i < OOM_LOOP_COUNT; i++) {
            JSVM_Value array;
            JSVM_CALL(OH_JSVM_CreateArrayWithLength(env, LARGE_ARRAY_LEN, &array));
            arrayVec.push_back(array);
        }
    }
    if (g_oomHandlerFinished) {
        OH_LOG_INFO(LOG_APP, "JSVM Trigger OOM Error: success");
    } else {
        OH_LOG_ERROR(LOG_APP, "JSVM Trigger OOM Error: failed");
    }
    JSVM_CALL(OH_JSVM_SetHandlerForOOMError(vm, nullptr));
    JSVM_Value checked;
    OH_JSVM_GetBoolean(env, true, &checked);
    return checked;
}

static JSVM_CallbackStruct param[] = {
    {.data = nullptr, .callback = TriggerOOMError},
};
static JSVM_PropertyDescriptor descriptor[] = {
    {"triggerOOMError", nullptr, &param[0], nullptr, nullptr, nullptr, JSVM_DEFAULT},
};
const char *SRC_CALL_NATIVE = R"JS(triggerOOMError();)JS";
```

**样例测试JS**

```cpp
const char *srcCallNative = R"JS(triggerOOMError();)JS";
```

**执行结果：**

在LOG中输出：

```txt
JSVM Trigger OOM Error: success
```

### OH_JSVM_SetHandlerForFatalError()

通过OH_JSVM_SetHandlerForFatalError()，用户可以设置处理Fatal Error的函数。当多次调用这个API进行函数设置时，仅最后一次设置会生效。当用户传入的设置函数为NULL时，则表示取消之前设置的处理函数。

**cpp部分代码：**

<!-- @[oh_jsvm_set_handler_for_fatal_error](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/UsageInstructionsTwo/fatalerror/src/main/cpp/hello.cpp) -->

``` C++
#include <csetjmp>
#include <vector>

static constexpr int FATAL_LOOP_COUNT = 1000;
static constexpr size_t LARGE_ARRAY_LEN = 0xffffff;
static jmp_buf g_buf;
static bool g_fatalHandlerFinished = false;

static void OnFatalError(const char *location, const char *message)
{
    g_fatalHandlerFinished = true;
    OH_LOG_INFO(LOG_APP, "Run in OnFatalError");
    longjmp(g_buf, 1);
}

static JSVM_Value TriggerFatalError(JSVM_Env env, JSVM_CallbackInfo info)
{
    g_fatalHandlerFinished = false;
    JSVM_VM vm;
    JSVM_CALL(OH_JSVM_GetVM(env, &vm));
    JSVM_CALL(OH_JSVM_SetHandlerForFatalError(vm, OnFatalError));
    bool fataled = false;
    setjmp(g_buf);
    if (!fataled) {
        fataled = true;
        std::vector<JSVM_Value> arrayVec;
        for (int i = 0; i < FATAL_LOOP_COUNT; i++) {
            JSVM_Value array;
            JSVM_CALL(OH_JSVM_CreateArrayWithLength(env, LARGE_ARRAY_LEN, &array));
            arrayVec.push_back(array);
        }
    }
    if (g_fatalHandlerFinished) {
        OH_LOG_INFO(LOG_APP, "JSVM Trigger Fatal Error: success");
    } else {
        OH_LOG_ERROR(LOG_APP, "JSVM Trigger Fatal Error: failed");
    }
    JSVM_CALL(OH_JSVM_SetHandlerForFatalError(vm, nullptr));
    JSVM_Value checked;
    OH_JSVM_GetBoolean(env, true, &checked);
    return checked;
}

static JSVM_CallbackStruct param[] = {
    {.data = nullptr, .callback = TriggerFatalError},
};
static JSVM_PropertyDescriptor descriptor[] = {
    {"triggerFatalError", nullptr, &param[0], nullptr, nullptr, nullptr, JSVM_DEFAULT},
};
const char *SRC_CALL_NATIVE = R"JS(triggerFatalError())JS";
```

**样例测试JS**

```cpp
const char* srcCallNative = R"JS(triggerFatalError())JS";
```

**执行结果：**

在LOG中输出：

```txt
JSVM Trigger Fatal Error: success
```

### OH_JSVM_SetHandlerForPromiseReject()

通过OH_JSVM_SetHandlerForPromiseReject()，用户可以设置处理Promise Reject的函数。当多次调用这个API进行函数设置时，仅最后一次设置会生效。当用户传入的设置函数为NULL时，则表示取消之前设置的处理函数。

**cpp部分代码：**

<!-- @[oh_jsvm_set_handler_for_promise_reject](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/UsageInstructionsTwo/promisereject/src/main/cpp/hello.cpp) -->

``` C++
static constexpr double EXPECTED_REJECT_VALUE = 42;
static bool g_promiseRejectHandlerFinished = false;

static void OnPromiseReject(JSVM_Env env, JSVM_PromiseRejectEvent rejectEvent, JSVM_Value rejectInfo)
{
    bool result = false;
    OH_JSVM_IsObject(env, rejectInfo, &result);
    JSVM_Value promise;
    JSVM_Value key1;
    OH_JSVM_CreateStringUtf8(env, "promise", JSVM_AUTO_LENGTH, &key1);
    OH_JSVM_GetProperty(env, rejectInfo, key1, &promise);
    bool isPromise = false;
    OH_JSVM_IsPromise(env, promise, &isPromise);
    JSVM_Value value;
    JSVM_Value key2;
    OH_JSVM_CreateStringUtf8(env, "value", JSVM_AUTO_LENGTH, &key2);
    OH_JSVM_GetProperty(env, rejectInfo, key2, &value);
    JSVM_Value jsNumber;
    OH_JSVM_CoerceToNumber(env, value, &jsNumber);
    double res = 0;
    OH_JSVM_GetValueDouble(env, jsNumber, &res);
    if (res == EXPECTED_REJECT_VALUE && isPromise) {
        g_promiseRejectHandlerFinished = true;
    }
}

static JSVM_Value TriggerPromiseReject(JSVM_Env env, JSVM_CallbackInfo info)
{
    g_promiseRejectHandlerFinished = false;
    JSVM_VM vm;
    JSVM_CALL(OH_JSVM_GetVM(env, &vm));
    JSVM_CALL(OH_JSVM_SetHandlerForPromiseReject(vm, OnPromiseReject));
    JSVM_Value strVal;
    const char *str = "new Promise((resolve, reject) => { reject(42); })";
    OH_JSVM_CreateStringUtf8(env, str, JSVM_AUTO_LENGTH, &strVal);
    JSVM_Script script;
    OH_JSVM_CompileScript(env, strVal, nullptr, 0, false, nullptr, &script);
    JSVM_Value result;
    OH_JSVM_RunScript(env, script, &result);

    if (g_promiseRejectHandlerFinished) {
        OH_LOG_INFO(LOG_APP, "JSVM Trigger Promise Reject: success");
    } else {
        OH_LOG_ERROR(LOG_APP, "JSVM Trigger Promise Reject: failed");
    }
    JSVM_CALL(OH_JSVM_SetHandlerForPromiseReject(vm, nullptr));
    JSVM_Value checked;
    OH_JSVM_GetBoolean(env, true, &checked);
    return checked;
}

static JSVM_CallbackStruct param[] = {
    {.data = nullptr, .callback = TriggerPromiseReject},
};
static JSVM_PropertyDescriptor descriptor[] = {
    {"triggerPromiseReject", nullptr, &param[0], nullptr, nullptr, nullptr, JSVM_DEFAULT},
};
const char *SRC_CALL_NATIVE = R"JS(triggerPromiseReject())JS";
```

**样例测试JS**

```cpp
const char* srcCallNative = R"JS(triggerPromiseReject())JS";
```

**执行结果：**

在LOG中输出：

```txt
JSVM Trigger Promise Reject: success
```
