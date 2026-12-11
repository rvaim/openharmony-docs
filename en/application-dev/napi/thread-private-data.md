---
kits: ["ArkTS Kit"]
description: "Describes how native C++ modules use thread_local to manage thread-specific data with a fixed purpose and reduce the number of explicitly allocated pthread keys. It covers migration criteria, benefits and costs, implementation, verification, and rollback."
keywords: [pthread key, pthread_key_create, thread_local, thread-specific data, TSD, thread-local storage, TLS, PTHREAD_KEYS_MAX]
doctype: guide
status: active
---

# Using thread_local to Manage Thread-Specific Data

<!--Kit: ArkTS-->
<!--Subsystem: arkcompiler-->
<!--Owner: @da_wei_li11-->
<!--Designer: @liyiming13-->
<!--Tester: @zsw_zhushiwei-->
<!--Adviser: @k1ngqaquuu-->
<!-- md-trans-meta sourceCommit=a6bd39db01a026c595712fa76234163c7a4fc63f translatedAt=2026-12-10T08:11:05.898Z nl=1 -->

## When to Use

Native C++ modules can use a pthread key (of type `pthread_key_t`) to store a separate counter, cache, or context for each thread. Apps, runtimes, and third-party libraries share the key quota within a process. Multiple threads can use the same key, but each thread reads and writes its own associated value.

Creating multiple keys for the same purpose consumes additional quota. When the quota is exhausted, `pthread_key_create()` returns `EAGAIN`. If you manage objects with pthread keys, your code must also handle initialization, access, and cleanup.

For per-thread state with a fixed purpose that the module manages itself, consider using C++ `thread_local` to reduce the number of keys your code explicitly creates. Use the following table to decide whether to migrate, and preserve the existing access and cleanup behavior during migration.

| Scenario | Migration Guidance |
| --- | --- |
| Per-thread counters, caches, or contexts with a fixed purpose, managed by a C++ module | Consider migrating. Use a single accessor to obtain the instance for the current thread. |
| Objects that own memory, files, or other resources | Use a type with explicit destructor logic or a smart pointer. Preserve existing ownership and cleanup responsibilities. |
| A variable number of keys created at runtime, or keys passed by an external caller | Keep the existing interface or redesign context management. A fixed `thread_local` variable cannot directly represent caller-supplied keys or a key count determined at runtime. |
| Keys that store borrowed pointers to objects owned and freed elsewhere | If you can maintain the object lifetime, preserve the borrowing relationship, the interfaces for setting and clearing the pointer, and the saving and restoration of the previous pointer in nested calls. |
| Thread pool tasks, coroutines, or task contexts that may be scheduled across threads | Determine whether the data belongs to the executing thread or the task. `thread_local` is tied to the executing thread. Store state that moves with a task in the task context. |

## Basic Concepts

| Term | Description |
| --- | --- |
| pthread key | A process-wide key of type `pthread_key_t`. Multiple threads can use the same key to set or get their own associated values. |
| Thread-specific data (TSD) | A mechanism for accessing per-thread data through a pthread key. Create a key with `pthread_key_create()`. Use `pthread_setspecific()` and `pthread_getspecific()` to set and get the value for the current thread. |
| Thread-local storage (TLS) | A storage mechanism that gives each thread its own data. |
| `thread_local` | A keyword introduced in C++11 that declares a variable with thread storage duration. Each thread has a separate instance. Constructed objects are destroyed when the thread exits. |
| Resource acquisition is initialization (RAII) | A technique that ties resource ownership to an object's lifetime so that its destructor releases the resource. |
| musl libc | The C standard library implementation used by OpenHarmony. It provides POSIX threading APIs such as `pthread_key_create()`. |

## Constraints

- **Language and runtime support:** The examples use C++11 or later. For C-only modules, consider C11 `_Thread_local` or a C++ wrapper. If you store thread state with C11 `_Thread_local` or the compiler's `__thread` extension, design separate cleanup logic for the work previously handled by a destructor callback.
- **Key quota:** In the current OpenHarmony musl source, [`PTHREAD_KEYS_MAX`](https://gitcode.com/openharmony/third_party_musl/blob/master/include/limits.h) is 128. It limits how many keys can be allocated at once in a process. Check the source version and build configuration for the target product. When the quota is exhausted, `pthread_key_create()` returns `EAGAIN`. When porting to another platform, check that platform's actual limit. [`_POSIX_THREAD_KEYS_MAX`](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/limits.h.html) specifies the minimum number an implementation must support.
- **Initialization and destruction:** Dynamic initialization and destructor registration can allocate memory. Avoid constructing or destroying complex objects in code paths that involve signal handling or allocator reentrancy.
- **Module lifetime:** `thread_local` does not provide an API to invalidate instances in all threads. If instances must be reclaimed early, have each thread cooperate or adjust the module lifetime. If `dlopen()`, `dlclose()`, TLS destructors, and worker threads coexist, verify the target runtime's unload policy so that objects and their destructor code remain valid while in use.
- **Abnormal termination:** Do not rely on normal thread destruction to release resources if the process crashes, is forcibly terminated, or calls `_exit()`. Migration does not change the async-signal-safety restrictions between `fork()` and `execve()` in a multithreaded process.

## Assessing Migration Benefits and Costs

Compare the implementations before and after migration on the same target architecture and with the same toolchain, build options, thread count, and workload. Use measurements from the target product.

| Metric | How to Compare |
| --- | --- |
| Explicitly created keys | For the same code path, count the keys that the module successfully allocates with `pthread_key_create()` and has not yet deleted. All threads in the counter example share one key allocated by the module. After migration, that count drops from one to zero, regardless of the number of threads. Account for keys used internally by the runtime separately. |
| Memory | Run the same scenario with the same number of threads and compare memory usage before and after migration. Consider the TLS object size, the number of threads that access it, and the allocations for the object and its resources. |
| Binary size | Compare executable or shared library sizes using the same linking, optimization, and stripping settings. |
| Performance | Measure first-access and subsequent-access costs separately. If the workload frequently creates and stops threads, also compare thread-exit cleanup costs under the same workload. |
| Migration effort and compatibility risk | Identify changes to call sites, explicit reset paths, and cleanup responsibilities. If the accessor is used across shared libraries, verify compatibility with the public interface and existing callers. |

If the same key is created more than once for the same purpose, first create it once and reuse it. Then assess the additional benefits of migration.

## Environment Setup

- Use the OpenHarmony SDK matching the target product and an existing NDK project. Set the C++ standard to C++11 or later. For build instructions, see [Building NDK Projects with Command-Line CMake](build-with-ndk-cmake.md).
- Make sure the target architecture, compiler, and runtime support the required TLS initialization and destruction behavior. Prepare relevant test cases if you use thread pools or load and unload shared libraries.
- Record the current access and cleanup behavior and the number of keys allocated by your code for comparison after migration. For calls across shared libraries, identify the public interfaces and ABI conventions that must be preserved.

This example uses a `ThreadContext` that stores only a counter and owns no other resources. Build the before- and after-migration examples separately as alternative implementations. The resource cleanup example shows how to allocate on demand and reset explicitly.

## Development Process

| Stage | What to Do | Expected Result |
| --- | --- | --- |
| Review key usage | Identify creation, read, write, deletion, and destructor callbacks. Check the purpose and ownership. | You know which state and cleanup behavior to preserve. |
| Migrate thread state | Use `thread_local` in a single accessor. | Calls on the same thread reuse one instance. Different threads have separate instances. |
| Preserve resource cleanup | Choose an object, a smart pointer, or a borrowed pointer based on ownership. | Cleanup responsibility is clear for thread exit and explicit resets. |
| Migrate call sites | Update reads, writes, clearing operations, and context switches. | All call sites use the new accessor and handle errors as intended. |
| Remove old code | Remove obsolete keys and their management code. | Old objects are cleaned up without being freed twice. |

After migration, follow [Debugging and Verification](#debugging-and-verification) to check the example output and application behavior.

## How to Develop

1. Review how existing keys are used and who owns the associated objects.

   Locate `pthread_key_create()`, `pthread_getspecific()`, `pthread_setspecific()`, `pthread_key_delete()`, and destructor callbacks for the same key. Confirm that the key represents per-thread state with a fixed purpose, and record who creates and releases the object and when it is replaced or cleared.

   Before migration, the module uses `pthread_once()` to create a single key. The first access on each thread allocates an object, and the registered destructor releases it when that thread exits.

   ```cpp
   #include <cerrno>
   #include <new>
   #include <pthread.h>

   struct ThreadContext {
       unsigned int requestCount = 0;
   };

   // The module shares one key. pthread_once ensures that it is created only once.
   static pthread_once_t g_once = PTHREAD_ONCE_INIT;
   static pthread_key_t g_contextKey;
   static int g_keyError;

   // Called at thread exit to release the instance associated with that thread.
   static void DestroyContext(void *value)
   {
       delete static_cast<ThreadContext *>(value);
   }

   static void CreateContextKey()
   {
       g_keyError = pthread_key_create(&g_contextKey, DestroyContext);
   }

   int GetThreadContext(ThreadContext **out)
   {
       if (out == nullptr) {
           return EINVAL;
       }
       *out = nullptr;
       int ret = pthread_once(&g_once, CreateContextKey);
       if (ret != 0 || g_keyError != 0) {
           return ret != 0 ? ret : g_keyError;
       }
       auto* context = static_cast<ThreadContext *>(pthread_getspecific(g_contextKey));
       if (context == nullptr) {
           // Create the instance on the current thread's first access.
           context = new (std::nothrow) ThreadContext{};
           if (context == nullptr) {
               return ENOMEM;
           }
           ret = pthread_setspecific(g_contextKey, context);
           if (ret != 0) {
               // Roll back if registration fails to avoid a leak.
               delete context;
               return ret;
           }
       }
       *out = context;
       return 0;
   }
   ```

   The example uses `new` and `delete` to manage objects. Verify that the allocation and release methods in your code match. If separate instances previously used separate keys, do not merge their state into one TLS variable.

2. Use `thread_local` for thread state with a fixed purpose.

   Define `GetThreadContext()` once in a `.cpp` file. Replace the key lookup and first-access allocation with a function-local `thread_local` object. Callers continue to use the function to obtain the instance for the current thread.

   This complete example uses a main thread and two worker threads to verify state access. Save it as `thread_local_after.cpp` and build it as a standalone native executable. When migrating a module, put the accessor and context definition in its implementation file and the verification `main()` in a separate test program.

   ```cpp
   #include <cerrno>
   #include <iostream>
   #include <thread>

   struct ThreadContext {
       unsigned int requestCount = 0;
   };

   int GetThreadContext(ThreadContext **out)
   {
       if (out == nullptr) {
           return EINVAL;
       }
       static thread_local ThreadContext context{};
       *out = &context;
       return 0;
   }

   static unsigned int CountRequests()
   {
       ThreadContext *ctx = nullptr;
       if (GetThreadContext(&ctx) != 0) {
           return 0;
       }
       ctx->requestCount++;
       // Another call on the same thread returns the same instance and increments the counter. This example path cannot fail, so it does not check the return value.
       GetThreadContext(&ctx);
       ctx->requestCount++;
       return ctx->requestCount;
   }

   int main()
   {
       unsigned int countMain = CountRequests();
       unsigned int count1 = 0;
       unsigned int count2 = 0;
       std::thread t1([&count1] { count1 = CountRequests(); });
       std::thread t2([&count2] { count2 = CountRequests(); });
       t1.join();
       t2.join();

       std::cout << "main: count=" << countMain << std::endl;
       std::cout << "thread-1: count=" << count1 << std::endl;
       std::cout << "thread-2: count=" << count2 << std::endl;
       return 0;
   }
   ```

   Do not copy an accessor with `static` internal linkage into multiple source files or a public header. If several shared libraries need to access the same state, put the accessor and `thread_local` variable in one shared library and have every caller use the accessor from the same loaded instance. Compiling the implementation into several shared libraries, including by linking a static library into them, can give the same thread separate instances. Follow the cross-library check in [Debugging and Verification](#debugging-and-verification) to confirm that the libraries share one instance.

   The context in this example contains only a counter. With the new implementation, error paths for key exhaustion and heap allocation failure change. For types with complex constructors, still review initialization failures and exception handling.

3. Implement destructor and explicit cleanup behavior based on resource ownership.

   If the context owns memory, files, or other resources, use an object or wrapper that releases them in its destructor. If you replace the previous implementation with only a raw pointer declaration like the following (a declaration, not a standalone compilable example), the thread does not automatically `delete` the pointed-to object on exit:

   ```cpp
   static thread_local ThreadContext *context;
   ```

   To allocate on demand and release early, use a smart pointer. The following resource management example is independent. Adapt the `ThreadContext` definition to your needs:

   ```cpp
   #include <memory>
   #include <new>

   struct ThreadContext {
       unsigned int requestCount = 0;
   };

   static std::unique_ptr<ThreadContext>& CurrentContext()
   {
       // Each thread creates its own instance on demand and releases it automatically at exit.
       static thread_local std::unique_ptr<ThreadContext> context;
       return context;
   }

   ThreadContext *GetOrCreateContext()
   {
       auto& context = CurrentContext();
       if (!context) {
           // Create the instance on the first call. Return a null pointer on allocation failure, and have the caller check it.
           context.reset(new (std::nothrow) ThreadContext);
       }
       return context.get();
   }

   void ResetCurrentContext()
   {
       // Release only the calling thread's instance. Pointers held elsewhere become invalid immediately.
       CurrentContext().reset();
   }
   ```

   Check whether `GetOrCreateContext()` returns a null pointer. `new (std::nothrow)` returns a null pointer if it cannot allocate storage for the object. If the constructor can throw, follow the project's exception handling policy as well.

   > **NOTE**
   >
   > `ResetCurrentContext()` only releases the calling thread's object. Pointers held elsewhere become invalid immediately. Thread pool threads may remain alive for a long time. Reset state when a request ends or a context switch occurs to clear sensitive data and release resources promptly.

   If the original key stores an externally owned pointer, keep it borrowed. Preserve the interfaces for setting and clearing it and the saving and restoration of the previous pointer in nested calls. Do not transfer resource ownership to a borrowed pointer.

4. Migrate reads, replacements, and clearing operations.

   Switch all call sites to the single accessor. Use the following table to verify behavior, especially cleanup of previous values and error handling at call sites.

   | Previous Operation | After Migration |
   | --- | --- |
   | Read the current thread's state with `pthread_getspecific()` | Use the single accessor to obtain the current thread's object. |
   | Set or replace the associated value with `pthread_setspecific()` | Assign the object, reset a smart pointer, or set a borrowed pointer, depending on ownership. Verify who releases the previous value. |
   | Clear the associated value with `pthread_setspecific(key, nullptr)` | Call the corresponding clear or reset function and check whether the previous object must be released. |
   | Release resources in a destructor callback | Perform equivalent cleanup in the object's destructor or in the wrapper that owns the resources. |

   `pthread_setspecific(key, nullptr)` clears only the associated value. It does not release the previous object. A smart pointer's `reset()` releases the object. Update callers to avoid freeing it twice. If existing callers use return values to handle key exhaustion or heap allocation failure, check them against the new implementation.

5. Remove unused key management code.

   > **NOTE**
   >
   > `pthread_key_delete()` only deletes the key shared by the process's threads. It does not invoke destructor callbacks or release associated objects. Before deleting the key, arrange for all threads to stop using and clean up their old objects.

   After migrating all call sites and verifying that the new implementation covers cleanup, remove obsolete keys, `pthread_once_t` control objects, old destructor callbacks, and their release code.

   When a thread exits, pthread TSD clears the thread's value for a key before calling the registered destructor. If the callback sets a non-null value for that key again, a subsequent cleanup pass may invoke the callback again. The current OpenHarmony musl implementation allows up to four TSD cleanup passes (`PTHREAD_DESTRUCTOR_ITERATIONS`).

   C++ `thread_local` destructors do not use TSD's repeated callbacks. Constructed objects are destroyed once each, in reverse order of construction. Before migration, check whether the previous callback depended on repeated invocation or on other objects' cleanup order, and implement any required cleanup steps explicitly.

## Debugging and Verification

1. Build the migrated code using the SDK for the target product.

   Use `thread_local_after.cpp` as the source file for a standalone native executable and enable C++11 or later. For build instructions, see [Building NDK Projects with Command-Line CMake](build-with-ndk-cmake.md). Choose how to link the C++ standard library based on your deployment needs:

   - `OHOS_STL=c++_static`: Links the C++ standard library statically. You do not need to deploy `libc++_shared.so` separately. The program still depends on the target device's libc and dynamic loader.
   - `OHOS_STL=c++_shared`: The default. The executable needs `libc++_shared.so` at runtime. Deploy it with the executable. The library is in the subdirectory for the target architecture under the SDK's native/llvm/lib directory. The exact path depends on your SDK version.

   The before-migration implementation and the resource management example do not have `main()`. Add each to its own module or test entry point before compiling.

2. Run the full migrated example on the target device and check the output.

   Use hdc to send the executable to the device and run it. Make sure its target architecture matches the device. Replace `thread_local_after` in the commands with the actual executable name. For details, see [hdc](../dfx/hdc.md).

   For a `c++_static` build, run the following commands:

   ```bash
   hdc file send thread_local_after /data/local/tmp/thread_local_after
   hdc shell "chmod +x /data/local/tmp/thread_local_after"
   hdc shell /data/local/tmp/thread_local_after
   ```

   For a `c++_shared` build, also send the `libc++_shared.so` that matches the target architecture from the same SDK, and specify the runtime library search path. The commands below assume the host's current directory contains the executable and the shared library:

   ```bash
   hdc file send thread_local_after /data/local/tmp/thread_local_after
   hdc file send libc++_shared.so /data/local/tmp/libc++_shared.so
   hdc shell "chmod +x /data/local/tmp/thread_local_after"
   hdc shell "LD_LIBRARY_PATH=/data/local/tmp /data/local/tmp/thread_local_after"
   ```

   The expected output is as follows:

   ```text
   main: count=2
   thread-1: count=2
   thread-2: count=2
   ```

   Two calls to `GetThreadContext()` on the same thread return the same instance and increment its counter to 2. Counters on different threads remain independent. The worker threads store their counts in ordinary local variables for the main thread to print after `join()`. This avoids accessing TLS objects after their threads have exited.

3. Verify the migrated behavior in your actual workloads.

   | Check | Procedure and Expected Result |
   | --- | --- |
   | State persistence on the same thread | Obtain the context repeatedly from one thread. Verify that it returns the same instance and retains the existing state. |
   | Isolation across threads | Have multiple threads access and change their contexts concurrently. Verify that changes on one thread do not affect another. |
   | Cleanup at thread exit | Log creation and release for objects that own resources. Verify that each resource is released only once when its thread exits. |
   | Explicit reset | After calling `ResetCurrentContext()`, verify that the old resources have been released, the next access returns an initialized context, and no caller reuses the old pointer. |
   | Thread pool reuse | Run different requests or tasks in succession. Verify that state is reset as required and does not carry over to the next task. |
   | Failure handling | Test allocation failure, construction failure, and error handling for the actual type. Verify that no resources are leaked or freed twice. |
   | Module lifetime | For modules that are loaded and unloaded, verify that worker threads, objects, and destructor code have compatible lifetimes and that no invalid callbacks or objects are used. |
   | Key usage | Use the method in [Assessing Migration Benefits and Costs](#assessing-migration-benefits-and-costs) to compare the number of keys allocated by your code for the same workload before and after migration. |
   | Access across shared libraries | On the same thread, call the accessor from different shared libraries. Verify that the object addresses match and that another module can read a value written by the first. |

## Coexistence and Rollback

- **Migrate in batches:** Migrate by module or by purpose. pthread keys and `thread_local` can coexist for different purposes. In a single deployed version, use one accessor and one implementation for the same state so that all call sites read and write the same data. If you need to retire the pthread key implementation within a running process, follow step 5 in [How to Develop](#how-to-develop) to clean up old objects and delete the key.
- **Roll back:** If verification fails or the target runtime does not meet the requirements, follow your release process to restore the verified previous binaries and dependencies, and restart the affected processes. After rollback, verify access, cleanup, and error handling in the same scenarios to make sure the previous implementation works again.

## FAQs

### Migration Does Not Reduce the Number of Explicitly Created Keys

**Symptom**

For the same workload, the number of keys explicitly created by your code does not drop after migration.

**Possible Causes**

The previous key creation path is still running, or keys used internally by the runtime or by other modules are included in this module's count.

**Solution**

Check how the migrated state is initialized and inspect all call sites to make sure the old implementation no longer allocates a key for that state. Recount using the method in [Assessing Migration Benefits and Costs](#assessing-migration-benefits-and-costs). The example originally uses one key for all threads, so migration should reduce the number of allocated keys by one.

### The Same Code Uses Multiple Independent Context Instances

**Symptom**

After migration, different source files or modules get separate instances of a context with the same name. Changes to one instance are not visible to the others.

**Possible Causes**

An accessor with `static` internal linkage was copied into multiple source files, or different shared libraries each define a TLS variable with the same name.

**Solution**

Define a single accessor in one `.cpp` file and use it at every call site. Use the same accessor for calls across shared libraries. A shared variable name does not mean the libraries share one TLS definition.

## References

The links below point to the master branch of the OpenHarmony musl repository. The key limit, TLS destructor behavior, and runtime overhead depend on the source version and build configuration used by the target product.

- [Key creation and deletion and TSD destruction](https://gitcode.com/openharmony/third_party_musl/blob/master/src/thread/pthread_key_create.c)
- [C++ TLS destructor registration](https://gitcode.com/openharmony/third_party_musl/blob/master/src/exit/cxa_thread_atexit_impl.c): The implementation has `CXA_THREAD_USE_TSD` and `CXA_THREAD_USE_TLS` paths. The TSD path uses a single internal key to manage C++ TLS destruction and does not create one key per `thread_local` object.
- [OpenHarmony Linux thread exit](https://gitcode.com/openharmony/third_party_musl/blob/master/src/thread/linux/pthread_create.c)
- [Current key limit definition](https://gitcode.com/openharmony/third_party_musl/blob/master/include/limits.h)
