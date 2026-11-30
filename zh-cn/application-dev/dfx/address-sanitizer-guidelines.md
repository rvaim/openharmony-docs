# AddrSanitizer（地址越界）检测
<!--Kit: Performance Analysis Kit-->
<!--Subsystem: HiviewDFX-->
<!--Owner: @mlkgeek-->
<!--Designer: @StevenLai1994-->
<!--Tester: @gcw_KuLfPSbe-->
<!--Adviser: @jinqiuheng-->

## 简介

地址越界问题是指访问了不合法的地址，导致程序运行出现异常，通常表现为应用崩溃（Crash），其故障原因为释放后使用（use after free）、重复释放（double-free）、栈溢出（stack-overflow）、堆溢出（heap-overflow）等。由于应用崩溃日志信息有限且非崩溃第一现场，地址越界问题定位较为困难，一般依赖ASan、HWASan、GWP-ASan等检测工具以获取更多内存操作信息。从API版本13开始推荐[使用HWASan检测工具](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-hwasan-detection)进行地址越界问题的分析。

## 常见越界类型与影响

常见地址越界类型和影响可参看[地址越界经典问题类型](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-address-sanitizer-catagory)。

## 地址越界检测原理

检测原理和使用方法可参看[地址越界类问题检测](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-ram-detection)。

## 日志获取方式

地址越界日志和进程崩溃日志一致，都是由Faultlogger模块进行管理，可通过以下方式获取：

**方式一：通过DevEco Studio获取日志**

DevEco Studio会收集设备/data/log/faultlog/faultlogger/路径下的进程崩溃故障日志到FaultLog下，根据进程名、故障类型和时间分类显示。获取日志的方法参见：[DevEco Studio使用指南-FaultLog](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-fault-log)。

**方式二：通过HiAppEvent接口订阅**

HiAppEvent给开发者提供了故障订阅接口，详见[HiAppEvent介绍](hiappevent-intro.md)。参考[订阅地址越界事件（ArkTS）](hiappevent-watcher-address-sanitizer-events-arkts.md)或[订阅地址越界事件（C/C++）](hiappevent-watcher-address-sanitizer-events-ndk.md)完成地址越界事件订阅，并通过事件的[external_log](hiappevent-watcher-address-sanitizer-events.md#params字段说明)字段读取故障日志文件内容。

**方式三：通过hdc获取日志，需打开开发者选项**

在运行态，日志默认都落盘至 /data/log/faultlog/faultlogger 下。在开发者选项打开的情况下，开发者可以通过hdc file recv /data/log/faultlog/faultlogger D:\命令导出故障日志到本地，故障日志文件名格式为[检测器类型]-[bundleName]-[uid]-[happenedTime].log。

## 日志规格

日志规格分为两大部分：一般故障场景日志规格与异步线程栈跟踪故障场景日志规格。前者介绍各类检测工具在常规场景下的日志形态，后者介绍越界访问发生在异步任务执行线程上时，日志额外输出的任务提交者调用栈。

- [一般故障场景日志规格](#一般故障场景日志规格)

- [异步线程栈跟踪故障场景日志规格](#异步线程栈跟踪故障场景日志规格)

### 一般故障场景日志规格

本节依次介绍 ASan、HWASan、MemDebug、GWP-ASan 四种日志的规格。

#### ASan日志规格

ASan日志规格如下，标题头会展示设备信息，故障发生时间，故障进程和故障原因等。日志详细描述了越界访问的地址（0x007fffd59768）、访问大小（WRITE of size 4）、发生的线程和进程信息。通过调用栈，展现了导致此次越界的函数调用路径，列出各个调用层的地址及对应的模块和偏移，帮助开发者快速定位代码位置。日志还提供影子内存（Shadow bytes）跟踪内存状态，帮助确认访问是否合法。同时，日志列出了进程的内存空间映射，帮助分析越界地址所处的具体内存区域。

以下为具体示例：

```text
Device info:XXX <- 设备信息
Build info:XXX-XXXX x.x.x.xx(xxxxxxx) <- 版本信息
Fingerprint:77cdc69cef714391a08c7cb1ceec8b8f9b02900fc6588e4231c2f8750b2bf330 <- 特征信息
Timestamp:xxxx-xx-xx xx:xx:xx.xxx <- 时间戳
Module name:com.example.sampleapplication <- 模块名
Version:1.0.0 <- 版本号
Pid:62642 <- 进程号
Uid:20020185 <- 用户ID
Reason:stack-buffer-overflow <- 触发原因

==appspawn==11766==AddressSanitizer: WARNING: unexpected format specifier in printf interceptor: %{ (reported once per process)
=================================================================
==appspawn==11766==ERROR: AddressSanitizer: stack-buffer-overflow on address 0x007fffd59768 at pc 0x007c7e718f54 bp 0x007fffd59710 sp 0x007fffd59708 <- 问题概述
WRITE of size 4 at 0x007fffd59768 thread T0 (e.myapplication) <- 越界大小
    #0 0x7c7e718f50  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x58f50) (BuildId: 5e1d4fe4b589921373e51615051105e455462c5f) <- 调用栈信息
    #1 0x7b5710235c  (/system/lib64/platformsdk/libace_napi.z.so+0x4235c) (BuildId: e6ee1d59b23d2b0d1e746549da572967)
    #2 0x7b74ee79a4  (/system/lib64/module/arkcompiler/stub.an+0x4f89a4)
    #3 0x7b749fa8c0  (/system/lib64/module/arkcompiler/stub.an+0xb8c0)

Address 0x007fffd59768 is located in stack of thread T0 (e.myapplication) at offset 72 in frame
    #0 0x7c7e718de4  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x58de4) (BuildId: 5e1d4fe4b589921373e51615051105e455462c5f)

  This frame has 1 object(s):
    [32, 72) 'a' (line 66) <== Memory access at offset 72 overflows this variable
HINT: this may be a false positive if your program uses some custom stack unwind mechanism, swapcontext or vfork
      (longjmp and C++ exceptions *are* supported)
SUMMARY: AddressSanitizer: stack-buffer-overflow (/data/storage/el1/bundle/libs/arm64/libentry.so+0x58f50) (BuildId: 5e1d4fe4b589921373e51615051105e455462c5f) 

Shadow bytes around the buggy address:  <-影子内存信息
  0x001ffffab290: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x001ffffab2a0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x001ffffab2b0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x001ffffab2c0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x001ffffab2d0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
=>0x001ffffab2e0: 00 00 00 00 f1 f1 f1 f1 00 00 00 00 00[f3]f3 f3
  0x001ffffab2f0: f3 f3 f3 f3 00 00 00 00 00 00 00 00 00 00 00 00
  0x001ffffab300: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x001ffffab310: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x001ffffab320: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0x001ffffab330: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Shadow byte legend (one shadow byte represents 8 application bytes):
  Addressable:           00
  Partially addressable: 01 02 03 04 05 06 07 
  Heap left redzone:       fa
  Freed heap region:       fd
  Stack left redzone:      f1
  Stack mid redzone:       f2
  Stack right redzone:     f3
  Stack after return:      f5
  Stack use after scope:   f8
  Global redzone:          f9
  Global init order:       f6
  Poisoned by user:        f7
  Container overflow:      fc
  Array cookie:            ac
  Intra object redzone:    bb
  ASan internal:           fe
  Left alloca redzone:     ca
  Right alloca redzone:    cb
==appspawn==11766==ABORTING

==appspawn==11766==Process memory map follows: <- 故障时进程的内存空间
 0x000ffffff000-0x001200000000 [anon:low shadow]
 0x001200000000-0x001400000000 [anon:shadow gap]
 0x001400000000-0x001f6ccb1000 [anon:high shadow]
 0x001f6ccb1000-0x001f6cd28000 
 0x001f6cd28000-0x001f6e87c000 [anon:high shadow]
 0x001f6e87c000-0x001f6e89c000 
 0x001f6e89c000-0x001f6e89d000 [anon:high shadow]
```

#### HWASan日志规格

HWASan日志在格式上与ASan相近，也会在标题中展示设备信息、故障发生时间、故障进程及触发原因等关键信息。日志会详细记录越界访问的地址（如0x0002013c0100）和访问大小（如WRITE of size 4）。同时会记录发生时的线程和进程信息。完整的调用栈会展示触发越界的函数执行路径，列出各层地址、所属模块及偏移，便于开发者快速定位代码位置。不同于ASan的是，HWASan还会输出指针与内存块的标签（tags），并通过对比标签来辅助判断是否存在非法访问。

```text
Device info:XXX <- 设备信息
Build info:XXX-XXXX x.x.x.xx(xxxxxxx) <- 版本信息
Fingerprint:77cdc69cef714391a08c7cb1ceec8b8f9b02900fc6588e4231c2f8750b2bf330 <- 特征信息
Timestamp:xxxx-xx-xx xx:xx:xx.xxx <- 时间戳
Module name:com.example.sampleapplication <- 模块名
Version:1.0.0 <- 版本号
Pid:62642 <- 进程号
Uid:20020185 <- 用户ID
Reason:use-after-free <- 触发原因

==appspawn==62642==ERROR: HWAddressSanitizer: tag-mismatch on address 0x0002013c0100 at pc 0x00651a5c0fa0 <- 问题概述
WRITE of size 4 at 0x0002013c0100 tags: d2/11 (ptr/mem) in thread T240 <-越界大小
    #0 0x651a5c0fa0  (/data/storage/el1/bundle/libs/arm64/libijk.so+0x2c0fa0) (BuildId: 84383086df874d94fa191ddbbc25091cc14992c5) <-调用栈信息
    #1 0x651a49bfb0  (/data/storage/el1/bundle/libs/arm64/libijk.so+0x19bfb0) (BuildId: 84383086df874d94fa191ddbbc25091cc14992c5)
    #2 0x651a49beb8  (/data/storage/el1/bundle/libs/arm64/libijk.so+0x19beb8) (BuildId: 84383086df874d94fa191ddbbc25091cc14992c5)
    #3 0x651a5c100c  (/data/storage/el1/bundle/libs/arm64/libijk.so+0x2c100c) (BuildId: 84383086df874d94fa191ddbbc25091cc14992c5)
    #4 0x651a4eeb60  (/data/storage/el1/bundle/libs/arm64/libijk.so+0x1eeb60) (BuildId: 84383086df874d94fa191ddbbc25091cc14992c5)
    #5 0x651a4ed864  (/data/storage/el1/bundle/libs/arm64/libijk.so+0x1ed864) (BuildId: 84383086df874d94fa191ddbbc25091cc14992c5)
    #6 0x651a5c81f8  (/data/storage/el1/bundle/libs/arm64/libijk.so+0x2c81f8) (BuildId: 84383086df874d94fa191ddbbc25091cc14992c5)
    #7 0x651a5cc450  (/data/storage/el1/bundle/libs/arm64/libijk.so+0x2cc450) (BuildId: 84383086df874d94fa191ddbbc25091cc14992c5)
    #8 0x651a5c4708  (/data/storage/el1/bundle/libs/arm64/libijk.so+0x2c4708) (BuildId: 84383086df874d94fa191ddbbc25091cc14992c5)
    #9 0x651a5c48e8  (/data/storage/el1/bundle/libs/arm64/libijk.so+0x2c48e8) (BuildId: 84383086df874d94fa191ddbbc25091cc14992c5)
    #10 0x5a3e8d0d98  (/lib/ld-musl-aarch64-asan.so.1+0x10ed98) (BuildId: bac03842ac83e537d217a027e9584250)

[0x0002013c0100,0x0002013c0140) is a small allocated heap chunk; size: 64 offset: 0 <-被踩内存信息

Potential Cause: use-after-free <-可能的越界原因1
0x0002013c0100 (old ptr tags: 5d) is located 0 bytes inside of 48-byte region [0x0002013c0100,0x0002013c0130)
freed by thread T0 here: <-释放的栈
    #0 0x5a3f868f98  (/system/asan/lib64/libclang_rt.hwasan.so+0x28f98) (BuildId: a6c55e97d9dbc519020b7732890fe5143f80d175) <- 调用栈信息
    #1 0x650009d6b4  (/system/asan/lib64/module/file/libfileuri.z.so+0x1d6b4) (BuildId: 7f492df25ba1291065c3cf49b731c56a)
    #2 0x65000a09ec  (/system/asan/lib64/module/file/libfileuri.z.so+0x209ec) (BuildId: 7f492df25ba1291065c3cf49b731c56a)
    #3 0x5a3e855790  (/lib/ld-musl-aarch64-asan.so.1+0x93790) (BuildId: bac03842ac83e537d217a027e9584250)
    #4 0x5a3e85801c  (/lib/ld-musl-aarch64-asan.so.1+0x9601c) (BuildId: bac03842ac83e537d217a027e9584250)
    #5 0x5ad738d43c  (/system/asan/lib64/platformsdk/libace_napi.z.so+0x4d43c) (BuildId: 90a9e7b85b14f6c805a699672bf8db4a)
    #6 0x5ad738c2d0  (/system/asan/lib64/platformsdk/libace_napi.z.so+0x4c2d0) (BuildId: 90a9e7b85b14f6c805a699672bf8db4a)
    #7 0x5ad738b9c0  (/system/asan/lib64/platformsdk/libace_napi.z.so+0x4b9c0) (BuildId: 90a9e7b85b14f6c805a699672bf8db4a)
    #8 0x5ad73a3b30  (/system/asan/lib64/platformsdk/libace_napi.z.so+0x63b30) (BuildId: 90a9e7b85b14f6c805a699672bf8db4a)
    #9 0x5ad6e75f1c  (/system/asan/lib64/platformsdk/libark_jsruntime.so+0x8b5f1c) (BuildId: a2f4a88f26244f527994da0cefbab138)
    #10 0x5af39b2130  (/system/lib64/module/arkcompiler/stub.an+0x332130)
    #11 0x5af36897d0  (/system/lib64/module/arkcompiler/stub.an+0x97d0)
    #12 0x212092dc04  ([anon:ArkTS Heap5576local space]+0x2dc04)

previously allocated here: <-申请的栈
    #0 0x5a3f868ce8  (/system/asan/lib64/libclang_rt.hwasan.so+0x28ce8) (BuildId: a6c55e97d9dbc519020b7732890fe5143f80d175)
    #1 0x650009a840  (/system/asan/lib64/module/file/libfileuri.z.so+0x1a840) (BuildId: 7f492df25ba1291065c3cf49b731c56a)
    #2 0x65000a09ec  (/system/asan/lib64/module/file/libfileuri.z.so+0x209ec) (BuildId: 7f492df25ba1291065c3cf49b731c56a)
    #3 0x5a3e855790  (/lib/ld-musl-aarch64-asan.so.1+0x93790) (BuildId: bac03842ac83e537d217a027e9584250)
    #4 0x5a3e85801c  (/lib/ld-musl-aarch64-asan.so.1+0x9601c) (BuildId: bac03842ac83e537d217a027e9584250)
    #5 0x5ad738d43c  (/system/asan/lib64/platformsdk/libace_napi.z.so+0x4d43c) (BuildId: 90a9e7b85b14f6c805a699672bf8db4a)
    #6 0x5ad738c2d0  (/system/asan/lib64/platformsdk/libace_napi.z.so+0x4c2d0) (BuildId: 90a9e7b85b14f6c805a699672bf8db4a)
    #7 0x5ad738b9c0  (/system/asan/lib64/platformsdk/libace_napi.z.so+0x4b9c0) (BuildId: 90a9e7b85b14f6c805a699672bf8db4a)
    #8 0x5ad73a3b30  (/system/asan/lib64/platformsdk/libace_napi.z.so+0x63b30) (BuildId: 90a9e7b85b14f6c805a699672bf8db4a)
    #9 0x5ad6e75f1c  (/system/asan/lib64/platformsdk/libark_jsruntime.so+0x8b5f1c) (BuildId: a2f4a88f26244f527994da0cefbab138)
    #10 0x5af39b2130  (/system/lib64/module/arkcompiler/stub.an+0x332130)
    #11 0x5af36897d0  (/system/lib64/module/arkcompiler/stub.an+0x97d0)
    #12 0x212092dc04  ([anon:ArkTS Heap5576local space]+0x2dc04)

Cause: heap-buffer-overflow <-可能的越界原因2
0x0002013c0100 is located 3352 bytes to the right of 40-byte region [0x0002013bf3c0,0x0002013bf3e8)
allocated here:
    #0 0x5a3f868ce8  (/system/asan/lib64/libclang_rt.hwasan.so+0x28ce8) (BuildId: a6c55e97d9dbc519020b7732890fe5143f80d175)
    #1 0x65000a85b8  (/system/asan/lib64/module/file/libfileuri.z.so+0x285b8) (BuildId: 7f492df25ba1291065c3cf49b731c56a)
    #2 0x65000a09b4  (/system/asan/lib64/module/file/libfileuri.z.so+0x209b4) (BuildId: 7f492df25ba1291065c3cf49b731c56a)
    #3 0x5a3e855790  (/lib/ld-musl-aarch64-asan.so.1+0x93790) (BuildId: bac03842ac83e537d217a027e9584250)
    #4 0x5a3e85801c  (/lib/ld-musl-aarch64-asan.so.1+0x9601c) (BuildId: bac03842ac83e537d217a027e9584250)
    #5 0x5ad738d43c  (/system/asan/lib64/platformsdk/libace_napi.z.so+0x4d43c) (BuildId: 90a9e7b85b14f6c805a699672bf8db4a)
    #6 0x5ad738c2d0  (/system/asan/lib64/platformsdk/libace_napi.z.so+0x4c2d0) (BuildId: 90a9e7b85b14f6c805a699672bf8db4a)
    #7 0x5ad738b9c0  (/system/asan/lib64/platformsdk/libace_napi.z.so+0x4b9c0) (BuildId: 90a9e7b85b14f6c805a699672bf8db4a)
    #8 0x5ad73a3b30  (/system/asan/lib64/platformsdk/libace_napi.z.so+0x63b30) (BuildId: 90a9e7b85b14f6c805a699672bf8db4a)
    #9 0x5ad6e75f1c  (/system/asan/lib64/platformsdk/libark_jsruntime.so+0x8b5f1c) (BuildId: a2f4a88f26244f527994da0cefbab138)
    #10 0x5af39b2130  (/system/lib64/module/arkcompiler/stub.an+0x332130)
    #11 0x5af36897d0  (/system/lib64/module/arkcompiler/stub.an+0x97d0)
    #12 0x212092dc04  ([anon:ArkTS Heap5576local space]+0x2dc04)

Memory tags around the buggy address (one tag corresponds to 16 bytes): <-shadow memory中储存tag信息，用于和指针的tag做判断
  0x005c2013bf90: b6  b6  08  00  1f  1f  08  00  5a  5a  08  00  45  45  08  00 
  0x005c2013bfa0: bc  bc  08  00  3b  3b  08  00  35  35  08  00  9c  9c  08  00 
  0x005c2013bfb0: 9e  9e  08  00  d4  d4  08  00  14  14  08  00  ff  ff  08  00 
  0x005c2013bfc0: fe  fe  08  00  ec  ec  08  00  67  67  08  00  26  26  08  00 
  0x005c2013bfd0: 3e  3e  08  00  5f  5f  08  00  fe  fe  08  00  8b  8b  08  00 
  0x005c2013bfe0: 98  98  08  00  c3  c3  08  00  37  37  08  00  87  87  08  00 
  0x005c2013bff0: 3f  3f  08  00  02  02  08  00  b3  b3  08  00  fb  fb  08  00 
  0x005c2013c000: 56  56  08  00  ad  ad  08  00  02  02  08  00  94  94  08  00 
=>0x005c2013c010:[11] 11  08  00  a5  a5  08  00  13  13  08  00  2e  2e  08  00 
  0x005c2013c020: 09  09  08  00  68  68  08  00  df  df  08  00  17  17  08  00 
  0x005c2013c030: 24  24  08  00  5f  5f  08  00  f9  f9  08  00  05  05  08  00 
  0x005c2013c040: 02  02  08  00  78  78  08  00  50  50  08  00  33  33  08  00 
  0x005c2013c050: 57  57  08  63  4a  4a  08  4b  a8  a8  08  00  cd  cd  08  00 
  0x005c2013c060: e6  e6  08  00  0d  0d  08  00  3c  3c  3c  08  83  83  83  08 
  0x005c2013c070: 62  62  62  08  08  08  08  08  35  35  35  08  b5  b5  b5  08 
  0x005c2013c080: 87  87  87  08  4d  4d  4d  08  46  46  46  08  0e  0e  0e  08 
  0x005c2013c090: 6d  6d  6d  08  7a  7a  7a  08  11  11  11  08  af  af  af  08 
Tags for short granules around the buggy address (one tag corresponds to 16 bytes):
  0x005c2013c000: ..  ..  56  ..  ..  ..  ad  ..  97  00  02  ..  ..  ..  94  .. 
=>0x005c2013c010:[..] ..  11  ..  ..  ..  a5  ..  ..  ..  13  ..  ..  ..  2e  .. 
  0x005c2013c020: 13  00  09  ..  ..  ..  68  ..  ..  ..  df  ..  ..  ..  17  .. 
See https://clang.llvm.org/docs/HardwareAssistedAddressSanitizerDesign.html#short-granules for a description of short granule tags
Registers where the failure occurred (pc 0x00651a5c0fa0):
    x0  ec00000201e4ee88  x1  3c000004004c6b38  x2  0000000000000000  x3  0000000000000000
    x4  6e0000652737ff79  x5  e600000201f631b9  x6  3e000002016b0d10  x7  0000056d1a495b07
    x8  0200005bffffffff  x9  0000006527380ff0  x10 0000006527380f18  x11 0000000000000000
    x12 073e000002016b0d  x13 000000056d1a495b  x14 000000000000006e  x15 0000000000000000
    x16 0000005a3f867ef0  x17 000000651a5c0f64  x18 0000000000000005  x19 d2000002013c0100
    x20 0200005c00000000  x21 3c000004004c6b38  x22 ec00000201e4ee80  x23 0000000000000000
    x24 b800000000000000  x25 c8000065273804b0  x26 3e000002016b0d08  x27 b8000065273803a0
    x28 1700000400263f80  x29 000000652737ffa0  x30 000000651a5c0fa4   sp 000000652737ffa0

SUMMARY: HWAddressSanitizer: tag-mismatch (/data/storage/el1/bundle/libs/arm64/libijk.so+0x2c0fa0) (BuildId: 84383086df874d94fa191ddbbc25091cc14992c5) 

Memory near registers: <-寄存器周边内存
x0([anon:native_heap:jemalloc]):
    0000005a2be445f0 0000000000000000
    0000005a2be445f8 0000000000000000
    0000005a2be44600 000000599a8d0208
    0000005a2be44608 0000005a2be44600
    0000005a2be44610 0000005a2beee520
    0000005a2be44618 0000000000000021
    0000005a2be44620 0000005a2be51800
    0000005a2be44628 0000005a2be48080
    0000005a2be44630 00004c94000000fc
    0000005a2be44638 ffffffffffffffff
    0000005a2be44640 ffffffffffffffff
    0000005a2be44648 ffffffffffffffff
    0000005a2be44650 0000ffffffffffff
    0000005a2be44658 0000005a2be33600

Process memory map follows: <- 故障时进程的内存空间
 0x000000010000-0x000100020000 rw-p 00000000 [anon:SizeClassAllocator]
 0x000100020000-0x000101490000 rw-p 00000000 [anon:SizeClassAllocator: region data]
 0x000101490000-0x0001df870000 rw-p 00000000 [anon:SizeClassAllocator]
 0x0001df870000-0x0001e0020000 rw-p 00000000 [anon:SizeClassAllocator: region metadata]
 0x0001e0020000-0x0001e0140000 rw-p 00000000 [anon:SizeClassAllocator: freearray]
 0x0001e0140000-0x000200020000 rw-p 00000000 [anon:SizeClassAllocator]
 0x000200020000-0x000201fd0000 rw-p 00000000 [anon:SizeClassAllocator: region data]
 0x000201fd0000-0x0002dfa20000 rw-p 00000000 [anon:SizeClassAllocator]
 0x0002dfa20000-0x0002e0020000 rw-p 00000000 [anon:SizeClassAllocator: region metadata]
 0x0002e0020000-0x0002e0040000 rw-p 00000000 [anon:SizeClassAllocator: freearray]
```

#### MemDebug日志规格

MemDebug采用隔离区加投毒填充的机制，并复用HWASan的Tag校验的检测工具，对于Double Free类问题，其日志规格和HWASan一致。

```text
Device info:XXX <- 设备信息
Build info:XXX-XXXX x.x.x.xx(xxxxxxx) <- 版本信息
Fingerprint:77cdc69cef714391a08c7cb1ceec8b8f9b02900fc6588e4231c2f8750b2bf330 <- 特征信息
Timestamp:xxxx-xx-xx xx:xx:xx.xxx <- 时间戳
Module name:com.example.sampleapplication <- 模块名
Version:1.0.0 <- 版本号
Pid:62642 <- 进程号
Uid:20020185 <- 用户ID
Reason:use-after-free <- 触发原因

==appspawn==62642==ERROR: HWAddressSanitizer: invalid-free on address 0x000100945e20 at pc 0x005a16a634fc on thread 62642 <- 问题概述
tags: 57/e9 (ptr/mem) 
    #0 0x5a16a634fc  (/system/lib64/xxxxxxxxx.so+0xxxxxxxx) (BuildId: xxxxxxxxxxxxxxxxxxxxxxxxx) <- 调用栈信息
    #1 0x5ac1f47c94  (/data/storage/xxxxxxx.so+0xxxxx) (BuildId: xxxxxxxxxxxxxxxxxxxxxxxxxxxx)
    ...

[0x000100945e20,0x000100945e40) is a small unallocated heap chunk; size: 32 offset: 0, Allocated By 62642 <- 内存块信息概述

Potential Cause: use-after-free <- 可能的触发原因1
0x000100945e20 (rb[50] tags:57) is located 0 bytes inside of 16-byte region [0x000100945e20,0x000100945e30) 
freed by thread 62642 here: <- 调用栈信息
    #0 0x5a16a6b070  (/system/lib64/xxxxxx.so+0xxxxxxx) (BuildId: xxxxxxxxxxxxxxxxxxxxxxx)
    #1 0x5ac2fce684  (/system/lib64/xxxxxxxx.so+0xxxxx) (BuildId: xxxxxxxxxxxxxxxxxxxxxxx)
    ...

previously allocated by thread 62642 here:
    #0 0x5a16a6b070  (/system/lib64/xxxxxx.so+0xxxxxxx) (BuildId: xxxxxxxxxxxxxxxxxxxxxxx)
    #1 0x5ac2fce684  (/system/lib64/xxxxxxxx.so+0xxxxx) (BuildId: xxxxxxxxxxxxxxxxxxxxxxx)
    ...

hwasan_dev_note_heap_rb_distance: 51 1023000
Thread: T0 0x005b00002000 stack: [0x007fb3025000,0x007fb3824000) sz: 8384512 tls: [0x005a16107a98,0x005a16108279) rb:(1023000/1023000) records(1301994/o:0) tid: 62642
Searched 1028682 records, find 1 with same addr 0x000100945e20


Cause: heap-buffer-overflow <- 可能的触发原因2
0x000100945e20 is located 2400 bytes to the left of 24-byte region [0x000100946780,0x000100946798)
allocated here:
    #0 0x5a16a6b070  (/system/lib64/xxxxxx.so+0xxxxxxx) (BuildId: xxxxxxxxxxxxxxxxxxxxxxx)
    #1 0x5ac2fce684  (/system/lib64/xxxxxxxx.so+0xxxxx) (BuildId: xxxxxxxxxxxxxxxxxxxxxxx)
    ...

每个线程ringbuffer信息
Thread: T0 0x005b00002000 stack: [0x007fb3025000,0x007fb3824000) sz: 8384512 tls: [0x005a16107a98,0x005a16108279) rb:(1023000/1023000) records(1301994/o:0) tid: 62642
Thread: T6 0x005b0000a000 stack: [0x005ab7b64000,0x005ab7c64978) sz: 1051000 tls: [0x005ab7c64978,0x005ab7c64bc2) rb:(2/1023) records(2/o:0) tid: 62702
Thread: T7 0x005b00016000 stack: [0x005abf7b4000,0x005abf8b4978) sz: 1051000 tls: [0x005abf8b4978,0x005abf8b4bc2) rb:(1023/1023) records(1133/o:0) tid: 62703
Thread: T8 0x005b0000e000 stack: [0x005abf8b7000,0x005abf9b7978) sz: 1051000 tls: [0x005abf9b7978,0x005abf9b7bc2) rb:(123/1023) records(123/o:0) tid: 62704
...

tag信息
Memory tags around the buggy address (one tag corresponds to 16 bytes):
  ...
  0x005c100945d0: ea  08  fa  fa  ab  ab  cb  08  32  c6  64  08  f7  f7  68  68
=>0x005c100945e0: 96  08 [e9] e7  c9  c9  36  36  18  08  ef  d9  80  08  8e  08
  0x005c100945f0: ba  08  98  98  b6  1b  63  63  08  00  bb  52  74  08  84  08
  ...
Tags for short granules around the buggy address (one tag corresponds to 16 bytes):
  0x005c100945d0: ..  ea  ..  ..  ..  ..  ..  cb  ..  ..  ..  64  ..  ..  ..  ..
=>0x005c100945e0: ..  96 [..] ..  ..  ..  ..  ..  ..  18  ..  ..  ..  80  ..  8e
  0x005c100945f0: ..  ba  ..  ..  ..  ..  ..  ..  64  ..  ..  ..  ..  74  ..  84
See https://clang.llvm.org/docs/HardwareAssistedAddressSanitizerDesign.html#short-granules for a description of short granule tags
SUMMARY: HWAddressSanitizer: invalid-free (/system/lib64/xxxxxx.xxxxx.so+0xxxxxx) (BuildId: xxxxxxxxxxxxxxxxxxxxxxxxxxx)

进程maps信息
==appspawn==62642==Process memory map follows:
        0x000000010000-0x000100020000
        0x000100020000-0x000100030000   [anon:SizeClassAllocator: region data]
        0x000100030000-0x000100040000   [anon:SizeClassAllocator: region data]
        ...
```

对于Use-After-Free（Write）类问题，日志在问题概述部分会有所不同。示例输出如下：

```text
ptrBeg was re-written after free 0x000100946540[1], 0x000100946548 5555555500000009:5555555555555555
```

其中，0x000100946540问题内存块起始地址，[1]为检测出问题的内存基于起始地址的8字节偏移数，0x000100946548为实际被修改的地址，5555555500000009:5555555555555555表示内存中的内容被修改后的实际值和预期值的对比。在该信息之后，日志还会输出对应内存块的释放堆栈和分配堆栈，调用栈的格式与HWASan日志一致，此处不再赘述。

#### GWP-ASan日志规格

GWP-ASan的日志格式较为简洁，以下示例为典型的Use-After-Free问题日志，包含内存块的分配、释放及违规访问的调用栈信息。

```text
Device info:XXX <- 设备信息
Build info:XXX-XXXX x.x.x.xx(xxxxxxx) <- 版本信息
Fingerprint:c41391f9c18acc1121ea519ffdba5698bfb5342ae7125e20ebf2865e31249f1a<- 特征信息
Timestamp:xxxx-xx-xx xx:xx:xx.xxx <- 时间戳
Module name:com.example.sampleapplication <- 模块名
Version:1.0.0 <- 版本号
Pid:13305<- 进程号
Uid:20020181 <- 用户ID
Reason:GWP-ASAN <- Reason固定为GWP-ASAN
*** GWP-ASan detected a memory error ***
Use After Free at 0x5b46ddaff0 (0 bytes into a 16-byte allocation at 0x5b46ddaff0) by thread 13305 here: <- 问题概述，描述了一个UAF问题
  #0 0x5c474f049c (/data/storage/xxxxxx.so+0x3049c) <- 调用栈信息
  #1 0x5c474fa8c0 (/data/storage/xxxxxx.so+0x3a8c0)
  #2 0x5c474fa870 (/data/storage/xxxxxx.so+0x3a870)
  #3 0x5c474fa834 (/data/storage/xxxxxx.so+0x3a834)
  #4 0x5c474fa7d4 (/data/storage/xxxxxx.so+0x3a7d4)
  #5 0x5c474fa4a0 (/data/storage/xxxxxx.so+0x3a4a0)
  #6 0x5b2d444c04 (/system/lib64/platformsdk/libace_napi.z.so+0x44c04)
  #7 0x5b401d484c
  #8 0x5b3fc11d7c
  #9 0xfffffffffffffffe
0x5b46ddaff0 was deallocated by thread 13305 here: <- 问题概述，此处是释放的栈
  #0 0x5aa0c0be2c (/lib/ld-musl-aarch64.so.1+0x13de2c) <- 调用栈信息
  #1 0x5aa0c0b97c (/lib/ld-musl-aarch64.so.1+0x13d97c)
  #2 0x5c474f0494 (/data/storage/xxxxxx.so+0x30494)
  #3 0x5c474fa8c0 (/data/storage/xxxxxx.so+0x3a8c0)
  #4 0x5c474fa870 (/data/storage/xxxxxx.so+0x3a870)
  #5 0x5c474fa834 (/data/storage/xxxxxx.so+0x3a834)
  #6 0x5c474fa7d4 (/data/storage/xxxxxx.so+0x3a7d4)
  #7 0x5c474fa4a0 (/data/storage/xxxxxx.so+0x3a4a0)
  #8 0x5b2d444c04 (/system/lib64/xxxxxx.so+0x44c04)
  #9 0x5b401d484c
  #10 0x5b3fc11d7c
  #11 0xfffffffffffffffe
0x5b46ddaff0 was allocated by thread 13305 here: <- 问题概述，此处是申请的栈
  #0 0x5aa0c0be2c (/lib/ld-musl-aarch64.so.1+0x13de2c) <- 调用栈信息
  #1 0x5aa0c0b77c (/lib/ld-musl-aarch64.so.1+0x13d77c)
  #2 0x5aa0c22e5c (/lib/ld-musl-aarch64.so.1+0x154e5c)
  #3 0x5c474f047c (/data/storage/xxxxxx.so+0x3047c)
  #4 0x5c474fa8c0 (/data/storage/xxxxxx.so+0x3a8c0)
  #5 0x5c474fa870 (/data/storage/xxxxxx.so+0x3a870)
  #6 0x5c474fa834 (/data/storage/xxxxxx.so+0x3a834)
  #7 0x5c474fa7d4 (/data/storage/xxxxxx.so+0x3a7d4)
  #8 0x5c474fa4a0 (/data/storage/xxxxxx.so+0x3a4a0)
  #9 0x5b2d444c04 (/system/lib64/xxxxxx.so+0x44c04)
  #10 0x5b401d484c
  #11 0x5b3fc11d7c
  #12 0xfffffffffffffffe
* End GWP-ASan report *
```

### 异步线程栈跟踪故障场景日志规格

当异步线程发生崩溃后，把提交该异步任务的线程栈也打印出来，帮助定位由于异步任务提交者造成的崩溃问题。崩溃线程的调用栈和其提交线程的调用栈通过SubmitterStacktrace字符串分隔。

**异步线程栈生成原理**

原理示意图如下：

![工作机制说明](figures/submitter_stacktrace.png)

1. 提交线程搜集自身的调用栈信息，保存至进程特定区域内存的异步栈表中。

2. 记录保存后，异步栈表返回唯一标识stackId。

3. 提交线程提交异步任务，并传递标识stackId。

4. 执行线程在执行任务前保存stackId至线程局部存储区中。

5. 执行线程开始执行异步任务。

6. 执行线程在执行异步任务过程中发生崩溃，产生崩溃信号。

7. 信号处理函数通过GetStackId函数获取保存在线程局部存储区中的stackId。

8. 信号处理函数将stackId传递给回栈进程processdump。

9. processdump跨进程读取异步栈表，根据stackId值查询获取提交线程的调用栈信息，填充至故障日志对应的SubmitterStacktrace字段。

> **注意：**
>
> 异步线程栈跟踪维测功能默认仅在ARM 64位系统中开启。
>
> 对于**API version 22**之前版本，**三方和系统应用**通过libuv和ffrt提交异步任务仅debug版本默认开启。
>
> 对于**API version 22**及之后版本，**三方应用**通过libuv提交异步任务debug和release版本均默认开启，**三方和系统应用**通过ffrt提交异步任务仅debug版本默认开启。

四种日志均以独立的 `========SubmitterStacktrace========` 段呈现提交者调用栈，该段可出现在崩溃栈之后，也可出现在分配栈或释放栈之后。

#### ASan日志规格

```text
Device info:XXX       <- 设备信息
Build info:XXX-XXXX x.x.x.xx(xxxxxxx)    <- 版本信息
Fingerprint:65780a2e4ff10ec5234efe7ac3d0a4d07ae8603eb61396116d6d822f8918ae31  <- 标识故障特征
Timestamp:xxxx-xx-xx xx:xx:xx.xxx  <- 故障发生时间戳
Module name:com.example.dfx_test      <- 模块名
Version:1.0.1 <- 应用版本号(点分格式)
Pid:55133                                   <- 进程号
Uid:20020206                                <- 用户ID
Reason:heap-buffer-overflow <- 故障原因
==55133==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x006deedf1a80 at pc 0x007c24ae1458 bp 0x007c20478eb0 sp 0x007c20478ea8  <- 问题概述
WRITE of size 1 at 0x006deedf1a80 thread T77  <- 越界大小
    #0 0x7c24ae1454  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x721454)(XsanFaultASanHeapOverflow()+184) (BuildId: 293027d6da6f07cd0f05982bb7c55b37b7234699)  <- 调用栈信息
    #1 0x7c24ae3844  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x723844)(XsanFfrtTask(void*)+48) (BuildId: 293027d6da6f07cd0f05982bb7c55b37b7234699)
    #2 0x7c24ae3944  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x723944)(ffrt_exec_function_wrapper(void*)+236) (BuildId: 293027d6da6f07cd0f05982bb7c55b37b7234699)
    #3 0x5a6e70c89c  (/system/lib64/ndk/libffrt.so+0x8c89c)(ffrt::CPUEUTask::Execute()+176) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
    #4 0x5a6e6cf15c  (/system/lib64/ndk/libffrt.so+0x4f15c)(CoStartEntry(void*)+36) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
========SubmitterStacktrace========       <- 任务异常时打印任务提交者调用栈
    #0 0x5a6e727a4c  (/system/lib64/ndk/libffrt.so+0xa7a4c)(ffrt::HDependenceManager::onSubmit(bool, void*&, ffrt_function_header_t*, ffrt_deps_t const*, ffrt_deps_t const*, ffrt::task_attr_private const*, bool)+1332) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
    #1 0x5a6e6b2fa8  (/system/lib64/ndk/libffrt.so+0x32fa8)(ffrt_submit_h_base+120) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
    #2 0x7c24ae063c  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x72063c)(XsanRunFfrt(napi_env__*, void (*)())+436) (BuildId: 293027d6da6f07cd0f05982bb7c55b37b7234699)
    #3 0x7c24ae1388  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x721388)(TriggerASanHeapOverflowFfrt(napi_env__*, napi_callback_info__*)+28) (BuildId: 293027d6da6f07cd0f05982bb7c55b37b7234699)
    #4 0x7af5332170  (/system/lib64/platformsdk/libace_napi.z.so+0x72170)(panda::JSValueRef ArkNativeFunctionCallBack<true>(panda::JsiRuntimeCallInfo*)+288) (BuildId: c0c402d8e0e9b56b5adbf5f40eb3189c)
    #5 0x7f91637020  (/system/lib64/module/arkcompiler/stub.an+0xd93020)(RTStub_PushCallArgsAndDispatchNative+36)
    #6 0x7f914ca6a4  (/system/lib64/module/arkcompiler/stub.an+0xc266a4)(BCStub_HandleCallthis0Imm8V8StwCopy+392)
    #7 anonymous entry (entry/src/main/ets/pages/page_second/page_third_xsan/xsan_vodAdd.ets:455:30)  <- ArkTS源码帧
    #8 0x7afb6b6e9c  (/system/lib64/platformsdk/libark_jsruntime.so+0x336e9c)(panda::ecmascript::JSFunction::Call(panda::ecmascript::EcmaRuntimeCallInfo*)+1336) (BuildId: 2392f15e89e1924e4e6cacfed3440296)
    #9 0x7afb6a5ae8  (/system/lib64/platformsdk/libark_jsruntime.so+0x325ae8)(panda::FunctionRef::Call(panda::ecmascript::EcmaVM const*, panda::Local<panda::JSValueRef>, panda::Local<panda::JSValueRef> const*, int, bool)+608) (BuildId: 2392f15e89e1924e4e6cacfed3440296)
    ...
    #65 0xfffffffffff8  (<unknown module>) 
```

> **说明：**
>
> - **崩溃栈**：`#0`~`#4` 只追溯到 ffrt 任务入口 `CoStartEntry`，说明越界发生在 ffrt 工作线程上，业务代码不在崩溃栈中。
>
> - **提交者栈**：`SubmitterStacktrace` 段从 `ffrt_submit_h_base` 往上是任务的提交方，可定位到触发该任务的业务代码（`XsanRunFfrt` → `TriggerASanHeapOverflowFfrt`）及其 ArkTS 调用链，其中 `#7` 的 `xsan_vodAdd.ets:455:30` 即业务代码的源码位置。
>
> - **跨语言栈**：`#4` 为 NAPI 桥接帧（`panda::JSValueRef ArkNativeFunctionCallBack<true>(panda::JsiRuntimeCallInfo*)`），`#5`、`#6` 为字节码桩帧（`stub.an` 的 `RTStub_*`、`BCStub_*`），`#7` 为 ArkTS 源码帧，`#8`、`#9` 为解释器帧（`JSFunction::Call`、`FunctionRef::Call`），共同构成 CPP 与 ArkTS 的混合调用链。
>
> - **函数名样例**：帧格式为 `#N 0xADDR (/path/lib.so+0xOFF)(FuncName+OFF) (BuildId: xxx)`，如 `XsanFaultASanHeapOverflow()+184`、`ffrt::CPUEUTask::Execute()+176`。

#### HWASan日志规格

```text
Device info:XXX       <- 设备信息
Build info:XXX-XXXX x.x.x.xx(xxxxxxx)    <- 版本信息
Fingerprint:609d7fe9dc1d4d0c19eeff6d83e152103759d1f027fc87c6c4a27f5dfe732f38  <- 标识故障特征
Timestamp:xxxx-xx-xx xx:xx:xx.xxx  <- 故障发生时间戳
Module name:com.example.dfx_test      <- 模块名
Version:1.0.1 <- 应用版本号(点分格式)
Pid:6327                                    <- 进程号
Uid:20020206                                <- 用户ID
Reason:global-overflow <- 故障原因
==appspawn==6327==ERROR: HWAddressSanitizer: tag-mismatch on address 0x005aecc9cee0 at pc 0x005aedbd076c  <- 问题概述
WRITE of size 1 at 0x005aecc9cee0 tags: 1e/00 (ptr/mem) in thread 6644  <- 越界大小与标签
    #0 0x5aedbd076c  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x51076c)(XsanFaultHWASanStackOverflow()+224) (BuildId: bcfd86af1dc5226cc2f8c57421ccb231ad9dd034)  <- 调用栈信息
    #1 0x5aedbd33d4  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x5133d4)(XsanFfrtTask(void*)+112) (BuildId: bcfd86af1dc5226cc2f8c57421ccb231ad9dd034)
    #2 0x5aedbd34a8  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x5134a8)(ffrt_exec_function_wrapper(void*)+188) (BuildId: bcfd86af1dc5226cc2f8c57421ccb231ad9dd034)
    #3 0x5a3cd4c89c  (/system/lib64/ndk/libffrt.so+0x8c89c)(ffrt::CPUEUTask::Execute()+176) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
    #4 0x5a3cd0f15c  (/system/lib64/ndk/libffrt.so+0x4f15c)(CoStartEntry(void*)+36) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
========SubmitterStacktrace========       <- 任务异常时打印任务提交者调用栈
    #0 0x5a3cd67a4c  (/system/lib64/ndk/libffrt.so+0xa7a4c)(ffrt::HDependenceManager::onSubmit(bool, void*&, ffrt_function_header_t*, ffrt_deps_t const*, ffrt_deps_t const*, ffrt::task_attr_private const*, bool)+1332) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
    #1 0x5a3ccf2fa8  (/system/lib64/ndk/libffrt.so+0x32fa8)(ffrt_submit_h_base+120) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
    #2 0x5aedbd0610  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x510610)(XsanRunFfrt(napi_env__*, void (*)())+324) (BuildId: bcfd86af1dc5226cc2f8c57421ccb231ad9dd034)
    #3 0x5aedbd04b4  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x5104b4)(TriggerHWASanStackOverflowFfrt(napi_env__*, napi_callback_info__*)+92) (BuildId: bcfd86af1dc5226cc2f8c57421ccb231ad9dd034)
    #4 0x5ad14b2170  (/system/lib64/platformsdk/libace_napi.z.so+0x72170)(panda::JSValueRef ArkNativeFunctionCallBack<true>(panda::JsiRuntimeCallInfo*)+288) (BuildId: c0c402d8e0e9b56b5adbf5f40eb3189c)
    #5 0x5ae58a5020  (/system/lib64/module/arkcompiler/stub.an+0xd93020)(RTStub_PushCallArgsAndDispatchNative+36)
    #6 0x5ae57386a4  (/system/lib64/module/arkcompiler/stub.an+0xc266a4)(BCStub_HandleCallthis0Imm8V8StwCopy+392)
    #7 anonymous entry (entry/src/main/ets/pages/page_second/page_third_xsan/xsan_vodAdd.ets:357:30)  <- ArkTS源码帧
    #8 0x5acf8b6e9c  (/system/lib64/platformsdk/libark_jsruntime.so+0x336e9c)(panda::ecmascript::JSFunction::Call(panda::ecmascript::EcmaRuntimeCallInfo*)+1336) (BuildId: 2392f15e89e1924e4e6cacfed3440296)
    #9 0x5acf8a5ae8  (/system/lib64/platformsdk/libark_jsruntime.so+0x325ae8)(panda::FunctionRef::Call(panda::ecmascript::EcmaVM const*, panda::Local<panda::JSValueRef>, panda::Local<panda::JSValueRef> const*, int, bool)+608) (BuildId: 2392f15e89e1924e4e6cacfed3440296)
    ...
```

> **说明：**
>
> - **崩溃栈**：`#0`~`#4` 只追溯到 ffrt 任务入口 `CoStartEntry`，说明越界发生在 ffrt 工作线程上，业务代码不在崩溃栈中。
>
> - **提交者栈**：`SubmitterStacktrace` 段从 `ffrt_submit_h_base` 往上是任务的提交方，可定位到触发该任务的业务代码（`XsanRunFfrt` → `TriggerHWASanStackOverflowFfrt`）及其 ArkTS 调用链，其中 `#7` 的 `xsan_vodAdd.ets:357:30` 即业务代码的源码位置。
>
> - **跨语言栈**：`#4` 为 NAPI 桥接帧（`panda::JSValueRef ArkNativeFunctionCallBack<true>(panda::JsiRuntimeCallInfo*)`），`#5`、`#6` 为字节码桩帧（`stub.an` 的 `RTStub_*`、`BCStub_*`），`#7` 为 ArkTS 源码帧，`#8`、`#9` 为解释器帧（`JSFunction::Call`、`FunctionRef::Call`），共同构成 CPP 与 ArkTS 的混合调用链。
>
> - **函数名样例**：帧格式为 `#N 0xADDR (/path/lib.so+0xOFF)(FuncName+OFF) (BuildId: xxx)`，如 `XsanFaultHWASanStackOverflow()+224`、`ffrt::CPUEUTask::Execute()+176`。

#### UBSAN日志规格

```text
Device info:XXX       <- 设备信息
Build info:XXX-XXXX x.x.x.xx(xxxxxxx)    <- 版本信息
Fingerprint:50db3d317d0e376ce3cf83a523ceef516dac7834b43b8769a3b72c46927d8979  <- 标识故障特征
Timestamp:xxxx-xx-xx xx:xx:xx.xxx  <- 故障发生时间戳
Module name:com.example.dfx_test      <- 模块名
Version:1.0.1 <- 应用版本号(点分格式)
Pid:23609                                   <- 进程号
Uid:20020206                                <- 用户ID
Reason:UBSAN <- 故障原因
D:/2026.11/dfx_test/entry/src/main/cpp/common/xsan/ubsanAsyncTest.cpp:276:7: runtime error: load of value 2, which is not a valid value for type 'bool'  <- 问题概述
    #0 0x5c2cdb2c54  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x4b2c54)(ExecuteTypeMismatch(napi_env__*, void*)+148) (BuildId: 27b2a95908a29d3d0688bd679dca04277fa07bdb)  <- 调用栈信息
    #1 0x5b09acf8dc  (/system/lib64/platformsdk/libace_napi.z.so+0x8f8dc)(NativeAsyncWork::AsyncWorkCallback(uv_work_s*)+300) (BuildId: c0c402d8e0e9b56b5adbf5f40eb3189c)
    #2 0x5b05453a58  (/system/lib64/platformsdk/libuv.so+0x13a58)(uv__queue_work+56) (BuildId: b365c1febfc17528ade267949f54155c)
    #3 0x5a8048f840  (/system/lib64/ndk/libffrt.so+0x8f840)(ffrt::UVTask::Execute()+696) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
    #4 0x5a8048bff0  (/system/lib64/ndk/libffrt.so+0x8bff0)(ffrt::ExecuteTask(ffrt::TaskBase*)+200) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
    #5 0x5a8042da5c  (/system/lib64/ndk/libffrt.so+0x2da5c)(ffrt::CPUWorker::RunTask(ffrt::TaskBase*, ffrt::CPUWorker*)+80) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
    #6 0x5a804aecc0  (/system/lib64/ndk/libffrt.so+0xaecc0) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
    #7 0x5a7ef329e8  (/lib/ld-musl-aarch64.so.1+0x1e89e8)(start+236) (BuildId: a7d2ce0205cf0b2f14b203e7d465e16d)
    #8 0x5a7ee04104  (/lib/ld-musl-aarch64.so.1+0xba104) (BuildId: a7d2ce0205cf0b2f14b203e7d465e16d)
========SubmitterStacktrace========       <- 任务异常时打印任务提交者调用栈
    #0 0x5b05453dd4  (/system/lib64/platformsdk/libuv.so+0x13dd4)(uv_queue_work_internal+348) (BuildId: b365c1febfc17528ade267949f54155c)
    #1 0x5b09a898b4  (/system/lib64/platformsdk/libace_napi.z.so+0x498b4)(NativeAsyncWork::Queue(NativeEngine*)+372) (BuildId: c0c402d8e0e9b56b5adbf5f40eb3189c)
    #2 0x5b09ad71c0  (/system/lib64/platformsdk/libace_napi.z.so+0x971c0)(napi_queue_async_work+32) (BuildId: c0c402d8e0e9b56b5adbf5f40eb3189c)
    #3 0x5c2cdb3110  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x4b3110)(UbsanAsyncTestTypeMismatch(napi_env__*, napi_callback_info__*)+916) (BuildId: 27b2a95908a29d3d0688bd679dca04277fa07bdb)
    #4 0x5b09ab2170  (/system/lib64/platformsdk/libace_napi.z.so+0x72170)(panda::JSValueRef ArkNativeFunctionCallBack<true>(panda::JsiRuntimeCallInfo*)+288) (BuildId: c0c402d8e0e9b56b5adbf5f40eb3189c)
    #5 0x7eb783d020  (/system/lib64/module/arkcompiler/stub.an+0xd93020)(RTStub_PushCallArgsAndDispatchNative+36)
    #6 0x7eb7685a8c  (/system/lib64/module/arkcompiler/stub.an+0xbdba8c)(BCStub_HandleCallthis1Imm8V8V8StwCopy+416)
    #7 anonymous entry (entry/src/main/ets/pages/page_second/page_third_xsan/xsan_undefinedExceptionAccess.ets:200:30)  <- ArkTS源码帧
    #8 0x5b0bcb6e9c  (/system/lib64/platformsdk/libark_jsruntime.so+0x336e9c)(panda::ecmascript::JSFunction::Call(panda::ecmascript::EcmaRuntimeCallInfo*)+1336) (BuildId: 2392f15e89e1924e4e6cacfed3440296)
    #9 0x5b0bca5ae8  (/system/lib64/platformsdk/libark_jsruntime.so+0x325ae8)(panda::FunctionRef::Call(panda::ecmascript::EcmaVM const*, panda::Local<panda::JSValueRef>, panda::Local<panda::JSValueRef> const*, int, bool)+608) (BuildId: 2392f15e89e1924e4e6cacfed3440296)
    ...
SUMMARY: UndefinedBehaviorSanitizer: undefined-behavior D:/2026.11/dfx_test/entry/src/main/cpp/common/xsan/ubsanAsyncTest.cpp:276:7 in  <- 问题摘要
```

> **说明：**
>
> - **崩溃栈**：本例通过 `napi_queue_async_work` 提交 libuv 异步任务，`#1`~`#2` 为 `NativeAsyncWork::AsyncWorkCallback` → `uv__queue_work`，最终由 ffrt 的 `UVTask::Execute` 执行，业务代码不在崩溃栈中。
>
> - **提交者栈**：`SubmitterStacktrace` 段从 `uv_queue_work_internal` 往上是任务的提交方，可定位到触发该任务的业务代码（`UbsanAsyncTestTypeMismatch`）及其 ArkTS 调用链，其中 `#7` 的 `xsan_undefinedExceptionAccess.ets:200:30` 即业务代码的源码位置。
>
> - **跨语言栈**：`#4` 为 NAPI 桥接帧（`panda::JSValueRef ArkNativeFunctionCallBack<true>(panda::JsiRuntimeCallInfo*)`），`#5`、`#6` 为字节码桩帧（`stub.an` 的 `RTStub_*`、`BCStub_*`），`#7` 为 ArkTS 源码帧，`#8`、`#9` 为解释器帧（`JSFunction::Call`、`FunctionRef::Call`），共同构成 CPP 与 ArkTS 的混合调用链。
>
> - **函数名样例**：帧格式为 `#N 0xADDR (/path/lib.so+0xOFF)(FuncName+OFF) (BuildId: xxx)`，如 `ExecuteTypeMismatch(napi_env__*, void*)+148`、`ffrt::UVTask::Execute()+696`。

#### GWP-ASan日志规格

```text
Device info:XXX       <- 设备信息
Build info:XXX-XXXX x.x.x.xx(xxxxxxx)    <- 版本信息
Fingerprint:2848ddc9afa637d79e1d4736f96ed8839e27fe42d0edaa3ba38453dc7d24b525  <- 标识故障特征
Timestamp:xxxx-xx-xx xx:xx:xx.xxx  <- 故障发生时间戳
Module name:com.example.dfx_test      <- 模块名
Version:1.0.1 <- 应用版本号(点分格式)
Pid:36300                                   <- 进程号
Uid:20020206                                <- 用户ID
Reason:GWP-ASAN <- 故障原因
*** GWP-ASan detected a memory error ***
Double Free at 0x5b65759fc0 (a 64-byte allocation) by thread 36824 here:  <- 问题概述
 #0 0x5ab37a6660  (/lib/ld-musl-aarch64.so.1+0x14f660)(gwp_asan::GuardedPoolAllocator::deallocate(void*)+440) (BuildId: a7d2ce0205cf0b2f14b203e7d465e16d)  <- 调用栈信息
 #1 0x5ebee17524  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x317524)(XsanFaultGwpAsanDoubleFree()+188) (BuildId: 4b85cbe251a47e5dc760db01d04fa5b3d4b4e462)
 #2 0x5ebee17f0c  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x317f0c)(XsanFfrtTask(void*)+52) (BuildId: 4b85cbe251a47e5dc760db01d04fa5b3d4b4e462)
 #3 0x5ebee17f5c  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x317f5c)(ffrt_exec_function_wrapper(void*)+64) (BuildId: 4b85cbe251a47e5dc760db01d04fa5b3d4b4e462)
 #4 0x5ab518c8a0  (/system/lib64/ndk/libffrt.so+0x8c8a0)(ffrt::CPUEUTask::Execute()+180) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
 #5 0x5ab514f160  (/system/lib64/ndk/libffrt.so+0x4f160)(CoStartEntry(void*)+40) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
 #6 0xfffffffffffc  (<unknown module>)       <- 报错栈结束标记
========SubmitterStacktrace========       <- 报错栈对应的任务提交者调用栈
 #0 0x5ab51a7a50  (/system/lib64/ndk/libffrt.so+0xa7a50)(ffrt::HDependenceManager::onSubmit(bool, void*&, ffrt_function_header_t*, ffrt_deps_t const*, ffrt_deps_t const*, ffrt::task_attr_private const*, bool)+1336) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
 #1 0x5ab5132fac  (/system/lib64/ndk/libffrt.so+0x32fac)(ffrt_submit_h_base+124) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
 #2 0x5ebee16de4  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x316de4)(XsanRunFfrt(napi_env__*, void (*)())+132) (BuildId: 4b85cbe251a47e5dc760db01d04fa5b3d4b4e462)
 #3 0x5ebee17458  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x317458)(TriggerGwpAsanDoubleFreeFfrt(napi_env__*, napi_callback_info__*)+32) (BuildId: 4b85cbe251a47e5dc760db01d04fa5b3d4b4e462)
 #4 0x5b38b32174  (/system/lib64/platformsdk/libace_napi.z.so+0x72174)(panda::JSValueRef ArkNativeFunctionCallBack<true>(panda::JsiRuntimeCallInfo*)+292) (BuildId: c0c402d8e0e9b56b5adbf5f40eb3189c)
 #5 0x5b5a79a024  (/system/lib64/module/arkcompiler/stub.an+0xd93024)(RTStub_PushCallArgsAndDispatchNative+40)
 #6 0x5b5a62d6a8  (/system/lib64/module/arkcompiler/stub.an+0xc266a8)(BCStub_HandleCallthis0Imm8V8StwCopy+396)
 #7 0x5dc155e3d3  (/data/storage/el1/bundle/entry.hap+0x2a873d3)
 #8 0x5b3d076ea0  (/system/lib64/platformsdk/libark_jsruntime.so+0x336ea0)(panda::ecmascript::JSFunction::Call(panda::ecmascript::EcmaRuntimeCallInfo*)+1340) (BuildId: 2392f15e89e1924e4e6cacfed3440296)
 #9 0x5b3d065aec  (/system/lib64/platformsdk/libark_jsruntime.so+0x325aec)(panda::FunctionRef::Call(panda::ecmascript::EcmaVM const*, panda::Local<panda::JSValueRef>, panda::Local<panda::JSValueRef> const*, int, bool)+612) (BuildId: 2392f15e89e1924e4e6cacfed3440296)
 #10 0x5b5acee5e4  (/system/lib64/libarkui_button.z.so+0x6e5e4)(std::__h::__function::__func<OHOS::Ace::NG::ButtonBridge::SetButtonOnClick(panda::JsiRuntimeCallInfo*)::$_1, std::__h::allocator<OHOS::Ace::NG::ButtonBridge::SetButtonOnClick(panda::JsiRuntimeCallInfo*)::$_1>, void (OHOS::Ace::GestureEvent&)>::operator()(OHOS::Ace::GestureEvent&) (.2dd710390ff7db0bb7a55d16b74fc5a5)+2568) (BuildId: 70ca8ac21cfc23a94083eb038176e2a1)
 #11 0x5b484b0390  (/system/lib64/platformsdk/libace_compatible.z.so+0xd70390)(std::__h::__function::__func<OHOS::Ace::NG::ClickEventActuator::GetClickEvent()::$_0, std::__h::allocator<OHOS::Ace::NG::ClickEventActuator::GetClickEvent()::$_0>, void (OHOS::Ace::GestureEvent&)>::operator()(OHOS::Ace::GestureEvent&) (.0e49e07520797151c59b06ff257587ae)+188) (BuildId: 6d579f1a01c8fe8e5fd0d23b8488a487)
 #12 0x5b482daed0  (/system/lib64/platformsdk/libace_compatible.z.so+0xb9aed0)(OHOS::Ace::NG::ClickRecognizer::OnAccepted()+1888) (BuildId: 6d579f1a01c8fe8e5fd0d23b8488a487)
 #13 0x5b48476078  (/system/lib64/platformsdk/libace_compatible.z.so+0xd36078)(OHOS::Ace::NG::NGGestureRecognizer::AboutToAccept()+320) (BuildId: 6d579f1a01c8fe8e5fd0d23b8488a487)
 #14 0x5b482d36cc  (/system/lib64/platformsdk/libace_compatible.z.so+0xb936cc)(OHOS::Ace::NG::ExclusiveRecognizer::OnAccepted()+52) (BuildId: 6d579f1a01c8fe8e5fd0d23b8488a487)
 #15 0x5b48475fa4  (/system/lib64/platformsdk/libace_compatible.z.so+0xd35fa4)(OHOS::Ace::NG::NGGestureRecognizer::AboutToAccept()+108) (BuildId: 6d579f1a01c8fe8e5fd0d23b8488a487)
0x5b65759fc0 was deallocated by thread 36824 here:  <- 释放栈
 #0 0x5ab37ae388  (/lib/ld-musl-aarch64.so.1+0x157388)(gwp_asan::AllocationMetadata::CallSiteInfo::RecordBacktrace(unsigned long (*)(unsigned long*, unsigned long))+48) (BuildId: a7d2ce0205cf0b2f14b203e7d465e16d)
 #1 0x5ab37a66b4  (/lib/ld-musl-aarch64.so.1+0x14f6b4)(gwp_asan::GuardedPoolAllocator::deallocate(void*)+524) (BuildId: a7d2ce0205cf0b2f14b203e7d465e16d)
 #2 0x5ebee1751c  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x31751c)(XsanFaultGwpAsanDoubleFree()+180) (BuildId: 4b85cbe251a47e5dc760db01d04fa5b3d4b4e462)
 #3 0x5ebee17f0c  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x317f0c)(XsanFfrtTask(void*)+52) (BuildId: 4b85cbe251a47e5dc760db01d04fa5b3d4b4e462)
 #4 0x5ebee17f5c  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x317f5c)(ffrt_exec_function_wrapper(void*)+64) (BuildId: 4b85cbe251a47e5dc760db01d04fa5b3d4b4e462)
 #5 0x5ab518c8a0  (/system/lib64/ndk/libffrt.so+0x8c8a0)(ffrt::CPUEUTask::Execute()+180) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
 #6 0x5ab514f160  (/system/lib64/ndk/libffrt.so+0x4f160)(CoStartEntry(void*)+40) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
 #7 0xfffffffffffc  (<unknown module>)       
========SubmitterStacktrace========       <- 释放栈对应的任务提交者调用栈
 ...（内容与报错栈后的 SubmitterStacktrace 一致）
0x5b65759fc0 was allocated by thread 36824 here:  <- 分配栈
 #0 0x5ab37ae388  (/lib/ld-musl-aarch64.so.1+0x157388)(gwp_asan::AllocationMetadata::CallSiteInfo::RecordBacktrace(unsigned long (*)(unsigned long*, unsigned long))+48) (BuildId: a7d2ce0205cf0b2f14b203e7d465e16d)
 #1 0x5ab37a6384  (/lib/ld-musl-aarch64.so.1+0x14f384)(gwp_asan::GuardedPoolAllocator::allocate(unsigned long, unsigned long)+508) (BuildId: a7d2ce0205cf0b2f14b203e7d465e16d)
 #2 0x5ab37c9cc8  (/lib/ld-musl-aarch64.so.1+0x172cc8)(libc_gwp_asan_malloc+84) (BuildId: a7d2ce0205cf0b2f14b203e7d465e16d)
 #3 0x5ab385cbc0  (/lib/ld-musl-aarch64.so.1+0x205bc0)(malloc+72) (BuildId: a7d2ce0205cf0b2f14b203e7d465e16d)
 #4 0x5ebee174b8  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x3174b8)(XsanFaultGwpAsanDoubleFree()+80) (BuildId: 4b85cbe251a47e5dc760db01d04fa5b3d4b4e462)
 #5 0x5ebee17f0c  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x317f0c)(XsanFfrtTask(void*)+52) (BuildId: 4b85cbe251a47e5dc760db01d04fa5b3d4b4e462)
 #6 0x5ebee17f5c  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x317f5c)(ffrt_exec_function_wrapper(void*)+64) (BuildId: 4b85cbe251a47e5dc760db01d04fa5b3d4b4e462)
 #7 0x5ab518c8a0  (/system/lib64/ndk/libffrt.so+0x8c8a0)(ffrt::CPUEUTask::Execute()+180) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
 #8 0x5ab514f160  (/system/lib64/ndk/libffrt.so+0x4f160)(CoStartEntry(void*)+40) (BuildId: 3be0e7cf857b79b8569d3a87112d5d1d)
 #9 0xfffffffffffc  (<unknown module>)      
========SubmitterStacktrace========       <- 分配栈对应的任务提交者调用栈
 ...（内容与报错栈后的 SubmitterStacktrace 一致）
*** End GWP-ASan report ***
```

> **说明：**
>
> - **崩溃栈**：报错栈 `#0`~`#5` 只追溯到 ffrt 任务入口 `CoStartEntry`，说明 Double Free 发生在 ffrt 工作线程上，业务代码不在报错栈中。
>
> - **提交者栈**：报错栈、释放栈、分配栈三段之后各跟一段 `SubmitterStacktrace`，三段内容一致，均从 `ffrt_submit_h_base` 往上是任务的提交方，可定位到触发该任务的业务代码（`XsanRunFfrt` → `TriggerGwpAsanDoubleFreeFfrt`）及其 ArkTS 调用链。
>
> - **跨语言栈**：`#4` 为 NAPI 桥接帧（`panda::JSValueRef ArkNativeFunctionCallBack<true>(panda::JsiRuntimeCallInfo*)`），`#5`、`#6` 为字节码桩帧（`stub.an` 的 `RTStub_*`、`BCStub_*`），`#7` 为 HAP 内字节码帧（`entry.hap+0x2a873d3`），`#8`、`#9` 为解释器帧（`JSFunction::Call`、`FunctionRef::Call`），共同构成 CPP 与 ArkTS 的混合调用链。
>
> - **函数名样例**：帧格式为 `#N 0xADDR (/path/lib.so+0xOFF)(FuncName+OFF) (BuildId: xxx)`，如 `gwp_asan::GuardedPoolAllocator::deallocate(void*)+440`、`ffrt::CPUEUTask::Execute()+180`。

## AddrSanitizer聚类

### 聚类简介

应用程序在不同版本或同一版本的不同时间，AddrSanitizer可能因同一原因产生故障，但AddrSanitizer故障日志中的大部分信息会随版本、时间等因素变化，导致难以快速判断是否为重复问题。此外，AddrSanitizer故障信息中包含系统侧和应用侧的调用栈，这不利于开发者快速定位和排查应用侧的问题。

因此，为避免重复分析多份故障信息，提高应用故障问题的分析效率，需要对AddrSanitizer故障信息进行聚类；同时，聚类也能帮助开发者对不同原因问题进行分类统计。

判断多份日志是否属于同一问题，主要基于以下两个维度：

- 地址越界的故障类型。
- 业务相关调用栈，过滤基础库后的栈顶前两帧。

通过上述信息可对问题进行初步定界。

### 提取聚类信息

1. **提取故障类型**

    不同类型日志的故障类型提取方式如下：

   - GWP-ASan

     在[GWP-ASan日志](#gwp-asan日志规格)中，故障类型根据原始日志中包含"at"的行提取。可能的故障类型包括Use After Free、Double Free、Invalid (Wild) Free等，详细类型说明可参考[GWP-ASan异常检测类型](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-gwpasan-detection#section73731529454)。

   - ASan/HWASan/MemDebug

     在[ASan](#asan日志规格)、[HWASan](#hwasan日志规格)和[MemDebug](#memdebug日志规格)日志中，故障原因通过日志中的"Reason"字段提取，提取结果将作为后续聚类依据。详细字段说明可参考[AddrSanitizer日志type字段说明](hiappevent-watcher-address-sanitizer-events.md)。

2. **标准化栈信息**
   
    提取故障类型作为特征后，首先使用正则匹配筛选堆栈内容。然后，为了确保聚类准确性，需要对堆栈信息进行标准化和清洗。主要规则如下：
   
   - 去除易变信息：行号、相同的BuildID和绝对地址。
   - 过滤基础库栈帧：

      ```text
      libc.so
      libc++.so
      libclang_rt.hwasan.so
      libclang_rt.asan.so
      ld-musl-aarch64-asan.so
      ld-musl-aarch64.so
      ```

   - 保留业务相关栈帧：保留业务so路径作为关键特征。

    对调用栈进行标准化后，最后得到的特征栈如下：

    | 原始栈帧内容                                                                                                                  | 标准化后栈帧内容                                |
    | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
    |#0 0x5b6d263a58  (/system/lib64/libclang_rt.hwasan.so+0x23a58) (BuildId: a1396c21a0290124b0e0ebd03a4cced52b1addcc)| 忽略（基础库）|
    | #1 0x661be0e870  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x4e870) (BuildId: 5bc0684c2c3fc90841c2498efe1af4fd4792e5a8)| /data/storage/el1/bundle/libs/arm64/libentry.so+0x4e870 |

### 提取聚类特征

在完成标准化后，根据不同故障类型提取关键栈作为特征：

1. Use After Free

    | 故障特征  | 来源 | 提取规则                                                      |
    | ----------- | -------- | --------------------------------------------------------------- |
    | 故障特征 | 释放栈 | 过滤基础库后，取栈顶的前两帧（so名+相对偏移） |

2. Double Free

    | 故障特征  | 来源       | 提取规则                                                      |
    | ----------- | -------------- | --------------------------------------------------------------- |
    | 故障特征1 | 第一次释放栈 | 过滤基础库后，取栈顶的前两帧（so名+相对偏移） |
    | 故障特征2 | 第二次释放栈 | 过滤基础库后，取栈顶的前两帧（so名+相对偏移） |

3. 其他故障类型

    | 故障特征 | 来源     | 提取规则                                                      |
    | ---------- | ------------ | --------------------------------------------------------------- |
    | 故障特征 | 报错栈 | 过滤基础库后，取栈顶的前两帧（so名+相对偏移） |

### 生成聚类特征

最终聚类特征为：故障类型+若干条标准化业务栈帧，以GWP-ASan日志为例：

```text
*** GWP-ASan detected a memory error ***
Use After Free at 0x5bab376000 (0 bytes into a 64-byte allocation at 0x5bab376000) by thread 52616 here:
 #0 0x5cad4c7ba4  (/data/storage/el1/bundle/libs/arm64/libsample.so+0x7ba4) (BuildId: 2a3f1826c75a903f89c46b8ffcd1846295fdebcf)
 #1 0x5cad4c849c  (/data/storage/el1/bundle/libs/arm64/libsample.so+0x849c) (BuildId: 2a3f1826c75a903f89c46b8ffcd1846295fdebcf)
 #2 0x5aef3bc03c  (/lib/ld-musl-aarch64.so.1+0x1dd03c) (BuildId: c89ea5bf4368de59af764818c03eb41b)
0x5bab376000 was deallocated by thread 52616 here:
 #0 0x5aef331010  (/lib/ld-musl-aarch64.so.1+0x152010) (BuildId: c89ea5bf4368de59af764818c03eb41b)
 #1 0x5aef329614  (/lib/ld-musl-aarch64.so.1+0x14a614) (BuildId: c89ea5bf4368de59af764818c03eb41b)
 #2 0x5cad4c7b9c  (/data/storage/el1/bundle/libs/arm64/libsample.so+0x7b9c) (BuildId: 2a3f1826c75a903f89c46b8ffcd1846295fdebcf)
 #3 0x5cad4c849c  (/data/storage/el1/bundle/libs/arm64/libsample.so+0x849c) (BuildId: 2a3f1826c75a903f89c46b8ffcd1846295fdebcf)
 #4 0x5cad4c8434  (/data/storage/el1/bundle/libs/arm64/libsample.so+0x8434) (BuildId: 2a3f1826c75a903f89c46b8ffcd1846295fdebcf)
0x5bab376000 was allocated by thread 52616 here:
 #0 0x5aef331010  (/lib/ld-musl-aarch64.so.1+0x152010) (BuildId: c89ea5bf4368de59af764818c03eb41b)
 #1 0x5aef3292e4  (/lib/ld-musl-aarch64.so.1+0x14a2e4) (BuildId: c89ea5bf4368de59af764818c03eb41b)
 #2 0x5aef34b5e0  (/lib/ld-musl-aarch64.so.1+0x16c5e0) (BuildId: c89ea5bf4368de59af764818c03eb41b)
 #3 0x5cad4c7b84  (/data/storage/el1/bundle/libs/arm64/libsample.so+0x7b84) (BuildId: 2a3f1826c75a903f89c46b8ffcd1846295fdebcf)
 #4 0x5cad4c849c  (/data/storage/el1/bundle/libs/arm64/libsample.so+0x849c) (BuildId: 2a3f1826c75a903f89c46b8ffcd1846295fdebcf)
*** End GWP-ASan report ***
```

根据聚类规则：

- 从“at”处提取故障类型：Use After Free。
- 对释放栈进行标准化。
- 过滤基础库栈帧后，取栈顶前两帧作为关键特征。

最终生成的聚类特征如下：

| 故障特征   | 聚类特征 |
|---|---|
| 故障特征-释放栈 | /data/storage/el1/bundle/libs/arm64/libsample.so+0x7b9c<br>/data/storage/el1/bundle/libs/arm64/libsample.so+0x849c |

开发者可通过比对多份日志的聚类特征来归并AddrSanitizer故障，也可以对故障类型和故障特征内容计算哈希值，用于问题分类统计与自动化分析。