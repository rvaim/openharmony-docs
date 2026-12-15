---
kits: ["ArkTS Kit"]
description: "Describes how to register a shared Sendable module with napi_shared_module_register so that multiple workers and TaskPool tasks share one exported root object and the native init function runs only once."
keywords: [Node-API, Sendable, shared module, napi_shared_module_register, multiple workers, TaskPool, exported root object, Sendable objects, cross-thread sharing]
doctype: guide
status: active
---

# Sharing a Node-API Module Across Workers and TaskPool Tasks
<!--Kit: ArkTS-->
<!--Subsystem: arkcompiler-->
<!--Owner: @shilei123; @liudachuan3-->
<!--Designer: @shilei123-->
<!--Tester: @kirl75; @zsw_zhushiwei-->
<!--Adviser: @k1ngqaquuu-->
<!-- md-trans-meta sourceCommit=d94acb5801db0a8ea05843a1f4d34efe2a8786c5 translatedAt=2026-12-10T08:11:05.898Z nl=1 -->

## When to Use

When using multiple Workers or TaskPool, each worker thread may need the same native Node-API module, such as a logging, networking, or database module. By default, each Worker VM loads and initializes the module independently. As a result:

- The native init callback runs multiple times, consuming resources and increasing initialization time.
- Each Worker obtains a separate export object. Workers cannot share object identity or native state.

After you register a shared Sendable module with `napi_shared_module_register`:

- The native init callback runs **once per process** and returns a complete Sendable export root object.
- Different Worker VMs obtain **the same** export root object, reducing memory usage.

**When to use a shared module:**

- Multiple Workers need to share native state, such as a global counter or connection pool.
- You need to verify that Workers share the same object identity (`napi_strict_equals` returns `true`).
- You want to reduce the overhead of repeated initialization.

## Constraints

- **Since:** 26.1.0
- **Sendable export root:** The init callback must create and return a Sendable object using `napi_create_sendable_object_with_properties`. Returning a regular `Object`, `Function`, `undefined`, or `nullptr` causes module initialization to fail.
- **Unavailable exports argument:** The second init callback argument, `exports`, is `undefined` for shared modules. You cannot attach properties to it as you would for a regular module.
- **Unrecoverable initialization failure:** If the init callback fails, the module is marked as failed for the lifetime of the process. Subsequent imports from all threads return `undefined` without retrying.
- **Thread safety:** The native callbacks (init and exported methods) must be thread-safe because they may be invoked concurrently on different Worker threads.

## Terminology and API Selection

### Terminology

| Term | Description |
| :----- | :----- |
| Shared module | A Node-API module registered with `napi_shared_module_register`. It differs from HAR/HSP shared packages, which share ArkTS source or bytecode without native initialization. |
| Export root object | The Sendable object returned by the init callback and shared by all Workers. Its properties and methods are visible to all threads. |
| Init callback | The `nm_register_func` field of `napi_module`. The callback runs once when the module is first imported. |

### Comparing Module Registration APIs

| Feature | `napi_module_register` | `napi_shared_module_register` |
| :----- | :----- | :----- |
| Init calls | Once per VM | Once per process |
| Export object | Created separately by each VM | One Sendable object shared by all VMs |
| Export object type | Regular `Object` | Sendable Object |
| Object identity across VMs | Different | Same |
| How the export object is created | Attach properties to the exports argument. | Create and return a Sendable object. |
| When to use | The module does not need to share state across threads. | The module needs to share native state or object identity across Workers. |

## Before You Start

### API Declaration

```ts
// index.d.ts
export const getInitCount: () => number;
```

### Build Configuration

```cmake
# the minimum version of CMake.
cmake_minimum_required(VERSION 3.5.0)
project(shared_module_demo)

set(NATIVERENDER_ROOT_PATH ${CMAKE_CURRENT_SOURCE_DIR})

if(DEFINED PACKAGE_FIND_FILE)
    include(${PACKAGE_FIND_FILE})
endif()

include_directories(${NATIVERENDER_ROOT_PATH}
                    ${NATIVERENDER_ROOT_PATH}/include)

add_definitions("-DLOG_DOMAIN=0x0000")
add_definitions("-DLOG_TAG=\"testTag\"")

add_library(entry SHARED napi_init.cpp)
target_link_libraries(entry PUBLIC libace_napi.z.so libhilog_ndk.z.so)
```

Configure `nativeLibPath` in `build-profile.json5` so that ArkTS can resolve `libentry.so` when it is imported.

## How to Develop

### Registering a Shared Module

Register the module with `napi_shared_module_register` instead of `napi_module_register`. The API signature is as follows:

```cpp
void napi_shared_module_register(napi_module* mod);
```

| Parameter | Description |
| :----- | :----- |
| mod | Pointer to the `napi_module` structure that describes the module. |

Unlike `napi_module_register`, the module's `nm_register_func` callback runs once, when any thread (the main thread or a Worker) first imports the module. The returned Sendable export root object is cached and shared with all Workers.

```cpp
// napi_init.cpp
#include "napi/native_api.h"
#include "hilog/log.h"
#include <atomic>

// Track how many times the init callback runs.
static std::atomic<int> g_initCount{0};

static napi_value GetInitCount(napi_env env, napi_callback_info info)
{
    napi_value result = nullptr;
    napi_create_int32(env, g_initCount.load(), &result);
    return result;
}

// Init callback: Return a Sendable object as the export root.
static napi_value Init(napi_env env, napi_value /* unused */)
{
    g_initCount.fetch_add(1);
    OH_LOG_INFO(LOG_APP, "shared module init, count: %{public}d", g_initCount.load());
    napi_property_descriptor desc[] = {
        {"getInitCount", nullptr, GetInitCount, nullptr, nullptr, nullptr, napi_default, nullptr},
    };
    napi_value exports = nullptr;
    napi_status status = napi_create_sendable_object_with_properties(
        env, sizeof(desc) / sizeof(desc[0]), desc, &exports);
    if (status != napi_ok) {
        return nullptr;
    }
    return exports;
}

// Use napi_shared_module_register instead of napi_module_register.
static napi_module module = {
    .nm_version = 1,
    .nm_flags = 0,
    .nm_filename = __FILE__,
    .nm_register_func = Init,
    .nm_modname = "entry",
    .nm_priv = nullptr,
    .reserved = {0},
};

extern "C" __attribute__((constructor)) void RegisterModule()
{
    napi_shared_module_register(&module);
}
```

### Designing the Export Root

Create a Sendable object with `napi_create_sendable_object_with_properties` in the init callback and return it. The second callback argument, `exports`, is `undefined`, so you cannot attach properties to it as you would for a regular module.

```cpp
// Correct: Return a Sendable object.
static napi_value Init(napi_env env, napi_value /* unused */)
{
    napi_property_descriptor desc[] = {
        {"foo", nullptr, Foo, nullptr, nullptr, nullptr, napi_default, nullptr},
    };
    napi_value exports = nullptr;
    napi_status status = napi_create_sendable_object_with_properties(
        env, sizeof(desc) / sizeof(desc[0]), desc, &exports);
    if (status != napi_ok) {
        return nullptr;
    }
    return exports;
}
```

```cpp
// Incorrect: Return a regular Object.
static napi_value InitBad(napi_env env, napi_value /* unused */)
{
    napi_value obj = nullptr;
    napi_create_object(env, &obj);  // A regular, non-Sendable Object.
    return obj;  // Initialization fails.
}
```

### Using the Module in ArkTS

The first import on the main thread runs init. When a Worker imports the same module, init does not run again, and the Worker obtains the same export root object. A TaskPool function decorated with `@Concurrent` that imports the module also shares that object.

```ts
// Main thread Index.ets
import { taskpool, MessageEvents, worker } from '@kit.ArkTS';
import testNapi from 'libentry.so';

// The first import on the main thread runs init, so initCount is 1.
console.info(`Main getInitCount: ${testNapi.getInitCount()}`); // Main getInitCount: 1

// Create a Worker and import the same module in it.
const w = new worker.ThreadWorker('entry/ets/workers/Worker.ets');

w.onmessage = (e: MessageEvents): void => { console.info('Received worker message: ' + e.data); };
w.postMessage("work");

// Run an @Concurrent function with TaskPool. It shares the same export root object.
@Concurrent
function getSharedInitCount(): number {
    return testNapi.getInitCount();
}

taskpool.execute(getSharedInitCount).then((val: Object) => {
    console.info('TaskPool getInitCount: ' + val); // TaskPool getInitCount: 1
});
```

```ts
// Worker.ets
import testNapi from 'libentry.so';
import { MessageEvents, worker } from '@kit.ArkTS';

const workerPort = worker.workerPort;
workerPort.onmessage = (e: MessageEvents): void => {
    // Shared module init runs once, so the Worker still sees an initCount of 1.
    // A regular module (napi_module_register) would return 2 here.
    const count = testNapi.getInitCount();
    try {
        workerPort.postMessage(count.toString());
    } catch (error) {
        console.error(`Worker postMessage failed. Code: ${error.code}, message: ${error.message}`);
    }
};
```

## Thread Safety and Lifecycle

- **Thread safety:** Methods on the export root may run concurrently on different Worker threads. Protect access to shared state in native code with locks or atomic variables. Do not cache `napi_env` or `napi_value` for use across threads. Each callback must use the `env` passed in by the runtime.
- **Lifecycle:** The export root object remains alive for the lifetime of the process. Worker exit or recreation does not invalidate it. Do not release the export root manually when a Worker exits. The runtime manages the lifetime of `SendableGlobal`.
- **Initialization failure:** If the init callback fails, the module is marked as failed for the lifetime of the process. Search the hilog output for "shared module init failed" to diagnose the cause.

Common errors:

| Symptom | Cause | Solution |
| :----- | :----- | :----- |
| An import in a Worker returns `undefined`. | The init callback returned a non-Sendable object. | Return an object created with `napi_create_sendable_object_with_properties`. |
| The init callback runs multiple times. | The module uses `napi_module_register` instead of `napi_shared_module_register`. | Use `napi_shared_module_register`. |
| Calling a method across threads causes a crash. | A cached `napi_env` is used across threads. | Use the `env` passed to each callback and do not cache it. |

## Debugging and Verification

Use `getInitCount` to verify that init runs once. After the main thread imports the module, initCount is 1. It remains 1 after a Worker imports the module. If you use a regular module (`napi_module_register`), initCount becomes 2 after the Worker import.

| Check | Expected for a Shared Module | Expected for a Regular Module |
| :----- | :----- | :----- |
| Main thread initCount | 1 | 1 |
| Worker initCount | 1 | 2 |
| TaskPool initCount | 1 | 2 |
| Object identity across Workers | Same | Different |

## Security, Performance, and Compatibility

- **Security:** All Workers can access the shared module's export root. Do not expose sensitive data, such as keys or personal information, on the export object. Validate external input in native callbacks.
- **Performance:** Shared modules reduce initialization overhead and memory usage. They are useful for modules that take time to initialize or use substantial memory. Lightweight modules may see little benefit.
- **Compatibility:** Shared and regular modules can coexist in the same process. When migrating from `napi_module_register` to `napi_shared_module_register`, make sure the init callback returns a Sendable object. Devices with an API version earlier than 26.1.0 do not support this API.

## Related Documents

- [Wrapping a Native Object in a Sendable ArkTS Object](use-sendable-napi.md)
- [Creating a Sendable Strong Reference to an ArkTS Object Using Node-API Extension APIs](use-napi-about-sendable-reference.md)
- [Sendable](../arkts-utils/arkts-sendable.md)
- [Comparison Between TaskPool and Worker](../arkts-utils/taskpool-vs-worker.md)
