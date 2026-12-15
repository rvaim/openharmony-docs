---
kits: ["ArkTS Kit"]
description: "Describes how to use JSVM-API to create ArrayBuffer objects, obtain their backing data pointers and lengths, and detach them and check whether they were detached. It also explains how to use SharedArrayBuffer and JSVM_BackingStore handles to share binary data across threads and VMs."
keywords: [OH_JSVM_CreateArraybuffer, OH_JSVM_GetArraybufferInfo, OH_JSVM_DetachArraybuffer, OH_JSVM_IsArraybuffer, OH_JSVM_IsDetachedArraybuffer, OH_JSVM_CreateSharedArrayBuffer, OH_JSVM_IsSharedArrayBuffer, JSVM_BackingStore, ArrayBuffer, SharedArrayBuffer, binary data buffer, TypedArray, DataView]
doctype: guide
status: active
---

# Working with ArrayBuffer Using JSVM-API
<!--Kit: ArkTS-->
<!--Subsystem: arkcompiler-->
<!--Owner: @lijin1039-->
<!--Designer: @lijin1039-->
<!--Tester: @test_lzz-->
<!--Adviser: @k1ngqaquuu-->
<!-- md-trans-meta sourceCommit=a656ba7c144116d8a86f76b87e12745331b5cbc8 translatedAt=2026-12-10T08:11:05.898Z nl=1 -->

## Introduction

**ArrayBuffer** in JavaScript (JS) represents a generic, fixed-length buffer of raw binary data. It provides an efficient way to represent and manipulate raw binary data in JS. **SharedArrayBuffer** is a shareable, fixed-length buffer of raw binary data. Unlike **ArrayBuffer**, its underlying memory can be referenced by several threads or even by multiple JSVM instances in the same process. For example, workers can share data, or native and JS code can share frequently accessed data.

## Basic Concepts

- **ArrayBuffer**: An **ArrayBuffer** object represents a generic, fixed-length buffer of raw binary data. The **ArrayBuffer** content cannot be directly operated. Instead, you need to use a TypedArray or **DataView** object to interpret the buffer data in specific formats. **ArrayBuffer** is used to process original binary data of a fixed length, such as files and network data packets.
- Lifecycle and memory management: When using **ArrayBuffer** with JSVM-API, pay special attention to lifecycle and memory management, ensuring timely memory release.
- **SharedArrayBuffer versus ArrayBuffer**: Both are binary buffers, but **SharedArrayBuffer** uses shared backing memory and **cannot be detached**. Calling [OH_JSVM_DetachArraybuffer](../reference/common/capi-jsvm-h.md#oh_jsvm_detacharraybuffer) on it returns JSVM_ARRAYBUFFER_EXPECTED. Multiple JSVM instances can reference the same shared memory through their own SharedArrayBuffer objects.
- **JSVM_BackingStore handle**: A **VM-independent** native handle that owns a reference to shared memory. Call `OH_JSVM_ReleaseBackingStore` once for each handle obtained or duplicated through JSVM-API. The handle remains valid after its source SharedArrayBuffer or source VM is destroyed, so it can be used to create a SharedArrayBuffer in another VM.
- **Views**: Like ArrayBuffer, SharedArrayBuffer cannot be read or written by index directly in JS. Use a TypedArray or DataView. Both [OH_JSVM_CreateTypedarray](../reference/common/capi-jsvm-h.md#oh_jsvm_createtypedarray) and [OH_JSVM_CreateDataview](../reference/common/capi-jsvm-h.md#oh_jsvm_createdataview) accept a SharedArrayBuffer as the backing buffer. Native code can read or write directly through the data pointer.
- **Synchronization**: Synchronize concurrent access when multiple threads read and write the same shared memory. For example, use Atomics in JS or locks in native code to prevent data races.

## Available APIs

| API                        | Description                                  |
| ---------------------------- | ------------------------------------------ |
| OH_JSVM_GetArraybufferInfo    | Obtains the underlying data buffer of an **ArrayBuffer** object and its length.|
| OH_JSVM_IsArraybuffer        | Checks whether a JS object is an **ArrayBuffer** object.       |
| OH_JSVM_DetachArraybuffer    | Calls the **Detach()** operation of an **ArrayBuffer** object.           |
| OH_JSVM_IsDetachedArraybuffer | Checks whether an **ArrayBuffer** object has been detached.       |
| OH_JSVM_CreateArraybuffer      | Creates an **ArrayBuffer** object of the specified size.  |
| OH_JSVM_CreateSharedArrayBuffer | Creates a SharedArrayBuffer of the specified size. |
| OH_JSVM_IsSharedArrayBuffer | Checks whether an object is a SharedArrayBuffer. |
| OH_JSVM_GetSharedArrayBufferInfo | Obtains the backing data pointer, byte length, and maximum byte length of a SharedArrayBuffer. |
| OH_JSVM_GetSharedArrayBufferBackingStore | Obtains a JSVM_BackingStore handle to the SharedArrayBuffer's shared memory. |
| OH_JSVM_RetainBackingStore | Duplicates a JSVM_BackingStore handle so that the new handle holds an independent reference. |
| OH_JSVM_ReleaseBackingStore | Releases the reference held by a JSVM_BackingStore handle. |
| OH_JSVM_GetBackingStoreInfo | Obtains the backing data pointer, length, and shared and growable properties of a JSVM_BackingStore handle. |
| OH_JSVM_CreateSharedArrayBufferFromBackingStore | Creates a SharedArrayBuffer in the current environment from an existing JSVM_BackingStore handle. |

### Considerations

1. **Enable the experimental macro**: Use `#define JSVM_EXPERIMENTAL` before `#include "ark_runtime/jsvm.h"` and `#include "ark_runtime/jsvm_types.h"`. Otherwise, the APIs are not exposed.
2. **Release each handle**: Call `OH_JSVM_ReleaseBackingStore` once for every handle returned by `OH_JSVM_GetSharedArrayBufferBackingStore` or `OH_JSVM_RetainBackingStore`. Otherwise, memory leaks. Releasing a handle does not affect any live SharedArrayBuffer objects because they hold their own references.
3. **Pass handles across VMs**: You can pass a JSVM_BackingStore handle across threads and JSVM instances. The handle itself is not thread-safe, so synchronize concurrent access externally.
4. **Do not detach shared buffers**: SharedArrayBuffer cannot be detached. Calling `OH_JSVM_DetachArraybuffer` on it returns JSVM_ARRAYBUFFER_EXPECTED.
5. **Observe view bounds and alignment**: When creating a TypedArray or DataView over a SharedArrayBuffer, an out-of-bounds access or misalignment with the element size also throws RangeError.

## Example

If you are just starting out with JSVM-API, see [JSVM-API Development Process](use-jsvm-process.md). The following demonstrates only the C++ code involved in **ArrayBuffer** development.

### OH_JSVM_GetArraybufferInfo

Use **OH_JSVM_GetArraybufferInfo** to obtain the underlying data buffer of an **ArrayBuffer** object and its length.

CPP code:

<!-- @[oh_jsvm_get_arraybuffer_info](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutArraybuffer/getarraybufferinfo/src/main/cpp/hello.cpp) -->

``` C++
#include "napi/native_api.h"
#include "ark_runtime/jsvm.h"
#include "hilog/log.h"
// ...

// Sample method for OH_JSVM_GetArraybufferInfo
static JSVM_Value GetArraybufferInfo(JSVM_Env env, JSVM_CallbackInfo info)
{
    size_t argc = 1;
    JSVM_Value args[1] = {nullptr};
    // Parse the input parameters.
    OH_JSVM_GetCbInfo(env, info, &argc, args, nullptr, nullptr);
    // Check whether the parameter is an ArrayBuffer object.
    bool isArrayBuffer = false;
    OH_JSVM_IsArraybuffer(env, args[0], &isArrayBuffer);
    if (!isArrayBuffer) {
        OH_LOG_ERROR(LOG_APP, "JSVM GetArraybufferInfo isArrayBuffer:false");
    }
    void *data;
    size_t byteLength = 0;
    // Obtain the underlying data buffer and length of the ArrayBuffer object.
    JSVM_Status status = OH_JSVM_GetArraybufferInfo(env, args[0], &data, &byteLength);
    if (status != JSVM_OK) {
        OH_LOG_ERROR(LOG_APP, "JSVM GetArraybufferInfo: failed");
    } else {
        OH_LOG_INFO(LOG_APP, "JSVM GetArraybufferInfo: success");
    }
    return args[0];
}
// Register the GetArraybufferInfo callback.
static JSVM_CallbackStruct param[] = {
    {.data = nullptr, .callback = GetArraybufferInfo},
};
static JSVM_CallbackStruct *method = param;
// Set a property descriptor named getArraybufferInfo and associate it with a callback. This allows the GetArraybufferInfo callback to be called from JS.
static JSVM_PropertyDescriptor descriptor[] = {
    {"getArraybufferInfo", nullptr, method++, nullptr, nullptr, nullptr, JSVM_DEFAULT},
};
// Sample test JS.
const char *SRC_CALL_NATIVE = R"JS(
getArraybufferInfo(new ArrayBuffer(10));
)JS";
```

Expected result:
```txt
JSVM GetArraybufferInfo: success
```

### OH_JSVM_IsArraybuffer

Use **OH_JSVM_IsArraybuffer** to check whether a JS object is an **ArrayBuffer** object.

CPP code:

<!-- @[oh_jsvm_is_arraybuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutArraybuffer/isarraybuffer/src/main/cpp/hello.cpp) -->

``` C++
#include "napi/native_api.h"
#include "ark_runtime/jsvm.h"
#include "hilog/log.h"
// ...

// Sample method for OH_JSVM_IsArraybuffer
static JSVM_Value IsArrayBuffer(JSVM_Env env, JSVM_CallbackInfo info)
{
    size_t argc = 1;
    JSVM_Value args[1] = {nullptr};
    OH_JSVM_GetCbInfo(env, info, &argc, args, nullptr, nullptr);
    // Call OH_JSVM_IsArraybuffer to check whether the input parameter is an ArrayBuffer object.
    bool isArrayBuffer = false;
    JSVM_Status status = OH_JSVM_IsArraybuffer(env, args[0], &isArrayBuffer);
    if (status != JSVM_OK) {
        OH_LOG_ERROR(LOG_APP, "JSVM IsArrayBuffer: failed");
    } else {
        OH_LOG_INFO(LOG_APP, "JSVM IsArrayBuffer: success");
        OH_LOG_INFO(LOG_APP, "JSVM IsArrayBuffer: %{public}d", isArrayBuffer);
    }
    JSVM_Value boolean = nullptr;
    OH_JSVM_GetBoolean(env, isArrayBuffer, &boolean);
    return boolean;
}
// Register the IsArrayBuffer callback.
static JSVM_CallbackStruct param[] = {
    {.data = nullptr, .callback = IsArrayBuffer},
};
static JSVM_CallbackStruct *method = param;
// Set a property descriptor named isArrayBuffer and associate it with a callback. This allows the IsArrayBuffer callback to be called from JS.
static JSVM_PropertyDescriptor descriptor[] = {
    {"isArrayBuffer", nullptr, method++, nullptr, nullptr, nullptr, JSVM_DEFAULT},
};
// Sample test JS.
const char *SRC_CALL_NATIVE = R"JS(
isArrayBuffer(new ArrayBuffer(8));
)JS";
```

Expected result:
```txt
JSVM IsArrayBuffer: success
JSVM IsArrayBuffer: 1
```

### OH_JSVM_DetachArraybuffer

Use **OH_JSVM_DetachArraybuffer** to call the **Detach()** operation of an **ArrayBuffer** object.

The sample code is combined with that for OH_JSVM_IsDetachedArraybuffer. See the `DetachArraybuffer` method in [OH_JSVM_IsDetachedArraybuffer](#oh_jsvm_isdetachedarraybuffer) below.

### OH_JSVM_IsDetachedArraybuffer

Use **OH_JSVM_IsDetachedArraybuffer** to check whether an **ArrayBuffer** object has been detached.

CPP code:

<!-- @[oh_jsvm_is_detached_arraybuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutArraybuffer/isdetachedarraybuffer/src/main/cpp/hello.cpp) -->

``` C++
#include "napi/native_api.h"
#include "ark_runtime/jsvm.h"
#include "hilog/log.h"
// ...

// Sample method for OH_JSVM_DetachArraybuffer and OH_JSVM_IsDetachedArraybuffer.
static JSVM_Value DetachArraybuffer(JSVM_Env env, JSVM_CallbackInfo info)
{
    size_t argc = 1;
    JSVM_Value args[1] = {nullptr};
    OH_JSVM_GetCbInfo(env, info, &argc, args, nullptr, nullptr);
    JSVM_Value arraybuffer = args[0];
    JSVM_Status status = OH_JSVM_DetachArraybuffer(env, arraybuffer);
    if (status != JSVM_OK) {
        OH_LOG_ERROR(LOG_APP, "JSVM DetachArraybuffer: failed");
    } else {
        OH_LOG_INFO(LOG_APP, "JSVM DetachArraybuffer: success");
    }
    return arraybuffer;
}
static JSVM_Value IsDetachedArraybuffer(JSVM_Env env, JSVM_CallbackInfo info)
{
    size_t argc = 1;
    JSVM_Value args[1] = {nullptr};
    OH_JSVM_GetCbInfo(env, info, &argc, args, nullptr, nullptr);
    JSVM_Value arraybuffer = args[0];
    OH_JSVM_DetachArraybuffer(env, arraybuffer);
    bool result = false;
    JSVM_Status status = OH_JSVM_IsDetachedArraybuffer(env, arraybuffer, &result);
    if (status != JSVM_OK) {
        OH_LOG_ERROR(LOG_APP, "JSVM IsDetachedArraybuffer: failed");
    } else {
        OH_LOG_INFO(LOG_APP, "JSVM IsDetachedArraybuffer: success");
        OH_LOG_INFO(LOG_APP, "JSVM IsDetachedArraybuffer: %{public}d", result);
    }
    JSVM_Value isDetached = nullptr;
    OH_JSVM_GetBoolean(env, result, &isDetached);
    return isDetached;
}
// Register the DetachArraybuffer and IsDetachedArraybuffer callbacks.
static JSVM_CallbackStruct param[] = {
    {.data = nullptr, .callback = DetachArraybuffer},
    {.data = nullptr, .callback = IsDetachedArraybuffer},
};
static JSVM_CallbackStruct *method = param;
// Set property descriptors named DetachArraybuffer and IsDetachedArraybuffer, and associate them with a callback each. This allows the DetachArraybuffer and IsDetachedArraybuffer callbacks to be called from JS.
static JSVM_PropertyDescriptor descriptor[] = {
    {"detachArraybuffer", nullptr, method, nullptr, nullptr, nullptr, JSVM_DEFAULT},
    {"isDetachedArraybuffer", nullptr, method+1, nullptr, nullptr, nullptr, JSVM_DEFAULT},
};
// Sample test JS.
const char *SRC_CALL_NATIVE = R"JS(
let arrayBuffer = new ArrayBuffer(10);
detachArraybuffer(arrayBuffer);
isDetachedArraybuffer(arrayBuffer);
)JS";
```

Expected result:
```txt
JSVM DetachArraybuffer: success
JSVM IsDetachedArraybuffer: success
JSVM IsDetachedArraybuffer: 1
```

### OH_JSVM_CreateArraybuffer

Use **OH_JSVM_CreateArraybuffer** to create an **ArrayBuffer** object of the specified size.

CPP code:

<!-- @[oh_jsvm_create_arraybuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutArraybuffer/createarraybuffer/src/main/cpp/hello.cpp) -->

``` C++
#include "napi/native_api.h"
#include "ark_runtime/jsvm.h"
#include "hilog/log.h"
// ...

// Sample method for OH_JSVM_CreateArraybuffer.
static JSVM_Value CreateArraybuffer(JSVM_Env env, JSVM_CallbackInfo info)
{
    size_t argc = 1;
    JSVM_Value argv[1] = {nullptr};
    JSVM_Value result = nullptr;
    // Parse the input parameters.
    OH_JSVM_GetCbInfo(env, info, &argc, argv, nullptr, nullptr);
    int32_t value = 0;
    size_t length = 0;
    JSVM_CALL(OH_JSVM_GetValueInt32(env, argv[0], &value));
    length = size_t(value);
    void *data;
    // Create an ArrayBuffer object.
    JSVM_Status status = OH_JSVM_CreateArraybuffer(env, length, &data, &result);
    if (status != JSVM_OK) {
        OH_LOG_ERROR(LOG_APP, "JSVM CreateArraybuffer: failed");
        return nullptr;
    } else {
        OH_LOG_INFO(LOG_APP, "JSVM CreateArraybuffer: success");
        OH_LOG_INFO(LOG_APP, "JSVM ArrayBuffer length: %{public}d", length);
    }
    // Return the created ArrayBuffer.
    return result;
}
// Register the CreateArraybuffer callback.
static JSVM_CallbackStruct param[] = {
    {.data = nullptr, .callback = CreateArraybuffer},
};
static JSVM_CallbackStruct *method = param;
// Set a property descriptor named createArraybuffer and associate it with a callback. This allows the CreateArraybuffer callback to be called from JS.
static JSVM_PropertyDescriptor descriptor[] = {
    {"createArraybuffer", nullptr, method++, nullptr, nullptr, nullptr, JSVM_DEFAULT},
};
// Sample test JS.
const char *SRC_CALL_NATIVE = R"JS(
createArraybuffer(8);
)JS";
```

Expected result:
```txt
JSVM CreateArraybuffer: success
JSVM ArrayBuffer length: 8
```

### SharedArrayBuffer
This example combines several SharedArrayBuffer APIs to demonstrate memory sharing.

``` C++
#define JSVM_EXPERIMENTAL  // Must be defined before including jsvm.h; otherwise, experimental APIs cannot be called.
#include "napi/native_api.h"
#include "ark_runtime/jsvm.h"
#include "hilog/log.h"
// ...

// Demonstrates APIs such as OH_JSVM_CreateSharedArrayBuffer.
static JSVM_Value CreateSharedArrayBuffer(JSVM_Env env, JSVM_CallbackInfo info)
{
    constexpr size_t bufferSize = 16;
    void *data = nullptr;
    JSVM_Value sharedArrayBuffer = nullptr;
    // 1. Create a SharedArrayBuffer and obtain the backing data pointer.
    JSVM_Status status = OH_JSVM_CreateSharedArrayBuffer(env, bufferSize, &data, &sharedArrayBuffer);
    if (status != JSVM_OK) {
        OH_LOG_ERROR(LOG_APP, "JSVM CreateSharedArrayBuffer: failed");
        return nullptr;
    }
    // 2. Write data directly from native code.
    uint8_t *bytes = static_cast<uint8_t *>(data);
    for (size_t i = 0; i < bufferSize; i++) {
        bytes[i] = static_cast<uint8_t>(i);
    }
    // 3. Create a Uint8Array view over the SharedArrayBuffer for JS reads and writes.
    JSVM_Value typedArray = nullptr;
    status = OH_JSVM_CreateTypedarray(env, JSVM_UINT8_ARRAY, bufferSize, sharedArrayBuffer, 0, &typedArray);
    if (status != JSVM_OK) {
        OH_LOG_ERROR(LOG_APP, "JSVM CreateTypedarray over SharedArrayBuffer: failed");
        return nullptr;
    }
    OH_LOG_INFO(LOG_APP, "JSVM CreateSharedArrayBuffer: success, byteLength=%{public}zu", bufferSize);
    return typedArray;
}

// Demonstrates how a JSVM_BackingStore handle remains valid across VMs.
static JSVM_Value BackingStoreAcrossVM(JSVM_Env env, JSVM_CallbackInfo info)
{
    constexpr size_t bufferSize = 8;
    constexpr uint8_t marker = 0x5A;
    JSVM_BackingStore backingStore = nullptr;
    void *sourceData = nullptr;

    // 1. Create the source VM and create a SharedArrayBuffer in it.
    JSVM_VM sourceVm = nullptr;
    JSVM_VMScope vmScope = nullptr;
    JSVM_Env sourceEnv = nullptr;
    JSVM_EnvScope envScope = nullptr;
    JSVM_HandleScope handleScope = nullptr;
    OH_JSVM_CreateVM(nullptr, &sourceVm);
    OH_JSVM_OpenVMScope(sourceVm, &vmScope);
    OH_JSVM_CreateEnv(sourceVm, 0, nullptr, &sourceEnv);
    OH_JSVM_OpenEnvScope(sourceEnv, &envScope);
    OH_JSVM_OpenHandleScope(sourceEnv, &handleScope);

    JSVM_Value sourceSab = nullptr;
    if (OH_JSVM_CreateSharedArrayBuffer(sourceEnv, bufferSize, &sourceData, &sourceSab) != JSVM_OK) {
        OH_LOG_ERROR(LOG_APP, "JSVM CreateSharedArrayBuffer in source VM: failed");
        return nullptr;
    }
    static_cast<uint8_t *>(sourceData)[0] = marker;
    // 2. Obtain a backing store handle.
    OH_JSVM_GetSharedArrayBufferBackingStore(sourceEnv, sourceSab, &backingStore);

    // 3. Destroy the source VM. The handle remains valid.
    OH_JSVM_CloseHandleScope(sourceEnv, handleScope);
    OH_JSVM_CloseEnvScope(sourceEnv, envScope);
    OH_JSVM_DestroyEnv(sourceEnv);
    OH_JSVM_CloseVMScope(sourceVm, vmScope);
    OH_JSVM_DestroyVM(sourceVm);

    // 4. Inspect the shared memory through the handle. Destroying the source VM does not erase the data.
    void *survivingData = nullptr;
    size_t survivingLength = 0;
    bool isShared = false;
    OH_JSVM_GetBackingStoreInfo(backingStore, &survivingData, &survivingLength, nullptr, &isShared, nullptr);
    OH_LOG_INFO(LOG_APP, "JSVM BackingStore survives source VM: length=%{public}zu, isShared=%{public}d, "
                "marker=%{public}d", survivingLength, isShared,
                survivingData != nullptr ? static_cast<uint8_t *>(survivingData)[0] : -1);

    // 5. Re-create a SharedArrayBuffer in the current VM using the handle. It uses the same memory as the source.
    JSVM_Value targetSab = nullptr;
    if (OH_JSVM_CreateSharedArrayBufferFromBackingStore(env, backingStore, &targetSab) != JSVM_OK) {
        OH_LOG_ERROR(LOG_APP, "JSVM CreateSharedArrayBufferFromBackingStore: failed");
        OH_JSVM_ReleaseBackingStore(backingStore);
        return nullptr;
    }
    // 6. Release the handle. targetSab retains its own reference and is not affected.
    OH_JSVM_ReleaseBackingStore(backingStore);

    void *targetData = nullptr;
    OH_JSVM_GetSharedArrayBufferInfo(env, targetSab, &targetData, nullptr, nullptr);
    bool isSab = false;
    OH_JSVM_IsSharedArrayBuffer(env, targetSab, &isSab);
    OH_LOG_INFO(LOG_APP, "JSVM rebuild SharedArrayBuffer in another VM: isSharedArrayBuffer=%{public}d, "
                "marker=%{public}d", isSab,
                targetData != nullptr ? static_cast<uint8_t *>(targetData)[0] : -1);
    return targetSab;
}

// Callback registered for CreateSharedArrayBuffer.
static JSVM_CallbackStruct param[] = {
    {.data = nullptr, .callback = CreateSharedArrayBuffer},
    {.data = nullptr, .callback = BackingStoreAcrossVM},
};
static JSVM_CallbackStruct *method = param;
// Alias for the method exposed to JS.
static JSVM_PropertyDescriptor descriptor[] = {
    {"createSharedArrayBuffer", nullptr, method, nullptr, nullptr, nullptr, JSVM_DEFAULT},
    {"backingStoreAcrossVM", nullptr, method + 1, nullptr, nullptr, nullptr, JSVM_DEFAULT},
};
// Sample test JS.
const char *SRC_CALL_NATIVE = R"JS(
let view = createSharedArrayBuffer();
if (view[0] !== 0 || view[15] !== 15) {
    throw new Error('bad Uint8Array over SharedArrayBuffer');
}
view[0] = 100;
backingStoreAcrossVM();
)JS";
```

Expected result:
```txt
JSVM CreateSharedArrayBuffer: success, byteLength=16
JSVM BackingStore survives source VM: length=8, isShared=1, marker=90
JSVM rebuild SharedArrayBuffer in another VM: isSharedArrayBuffer=1, marker=90
```
