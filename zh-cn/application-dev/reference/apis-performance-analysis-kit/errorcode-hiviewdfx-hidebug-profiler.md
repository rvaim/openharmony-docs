# HiDebug Profiler错误码

<!--Kit: Performance Analysis Kit-->
<!--Subsystem: HiviewDFX-->
<!--Owner: @leiguangyu-->
<!--Designer: @mgce1-->
<!--Tester: @gcw_KuLfPSbe-->
<!--Adviser: @jinqiuheng-->

> **说明：**
>
> 以下仅介绍本模块特有错误码，通用错误码请参考[通用错误码说明文档](../errorcode-universal.md)。

## 11400411 资源采集最大持续时间参数无效

**错误信息**

Invalid maximum duration.

**错误描述**

资源采集最大持续时间参数无效。

**可能原因**

maxDurationSec取值不在[1, 3600]范围内。

**处理步骤**

检查maxDurationSec参数，确保取值为[1, 3600]内的整数。

## 11400412 资源采集过滤大小参数无效

**错误信息**

Invalid filter size.

**错误描述**

资源采集过滤大小参数无效。

**可能原因**

filterSize取值不在[1, 4294967295]范围内。

**处理步骤**

检查filterSize参数，确保取值为[1, 4294967295]内的整数。

## 11400413 资源采集栈回溯深度参数无效

**错误信息**

Invalid stack depth.

**错误描述**

资源采集栈回溯深度参数无效。

**可能原因**

maxStackDepth取值不在[1, 30]范围内。

**处理步骤**

检查maxStackDepth参数，确保取值为[1, 30]内的整数。

## 11400414 资源采集统计间隔参数无效

**错误信息**

Invalid statistics interval.

**错误描述**

资源采集统计间隔参数无效。

**可能原因**

statisticsIntervalSec取值不在[1, 3600]范围内。

**处理步骤**

检查statisticsIntervalSec参数，确保取值为[1, 3600]内的整数。

## 11400415 资源采集采样大小参数无效

**错误信息**

Invalid sample interval bytes.

**错误描述**

资源采集采样大小参数无效。

**可能原因**

sampleIntervalBytes取值不在[384, 4294967295]范围内。

**处理步骤**

检查sampleIntervalBytes参数，确保取值为[384, 4294967295]内的整数。

## 11400416 资源采集资源类型参数无效

**错误信息**

Invalid resource type.

**错误描述**

资源采集资源类型参数无效。

**可能原因**

type参数不是有效的[ProfilerResourceType](js-apis-hidebug.md#profilerresourcetype)枚举值。

**处理步骤**

检查type参数，确保传入有效的[ProfilerResourceType](js-apis-hidebug.md#profilerresourcetype)枚举值。

## 11400421 资源采集重复启动

**错误信息**

Resource profiler already started.

**错误描述**

资源采集重复启动。

**可能原因**

当前进程已启动资源采集，再次调用[startProfiler()](js-apis-hidebug.md#hidebugstartprofiler)启动采集。

**处理步骤**

先调用[stopProfiler()](js-apis-hidebug.md#hidebugstopprofiler)停止当前采集，或等待采集自动结束后，再重新启动。

## 11400422 资源采集未启动导致停止失败

**错误信息**

Failed to stop resource profiling because it is not started.

**错误描述**

资源采集未启动，停止失败。

**可能原因**

当前进程未启动资源采集，调用[stopProfiler()](js-apis-hidebug.md#hidebugstopprofiler)停止采集。

**处理步骤**

确认已调用[startProfiler()](js-apis-hidebug.md#hidebugstartprofiler)启动资源采集后，再调用[stopProfiler()](js-apis-hidebug.md#hidebugstopprofiler)。

## 11400423 资源采集并行进程数超出限制

**错误信息**

The number of resource profiling processes exceeds.

**错误描述**

资源采集并行进程数超出限制，整机最多4个不同应用并行采集，应用内最多2个进程并行采集。

**可能原因**

1. 整机并行采集的应用数超过4个。
2. 同一应用内并行采集的进程数超过2个。

**处理步骤**

等待其他进程采集结束后再启动。

## 11400424 资源采集与命令行工具或系统采集任务冲突

**错误信息**

Resource profiling conflicts with CLI tools or system profiling tasks.

**错误描述**

资源采集与命令行工具或系统采集任务冲突。

**可能原因**

当前正在使用命令行工具或系统采集任务进行资源采集。

**处理步骤**

停止命令行工具或系统采集任务后重试。

## 11400426 资源采集每日配额超出限制

**错误信息**

The daily quota for resource collection has been exhausted.

**错误描述**

资源采集每日配额超出限制，release签名（非debug）应用整机每日最多4次、单应用每日最多2次，debug签名应用不受配额限制。

**可能原因**

1. 整机当日采集次数超过4次。
2. 当前应用当日采集次数超过2次。

**处理步骤**

release签名应用等待次日配额重置后重试。

## 11400427 系统CPU占用率过高

**错误信息**

The system CPU is overloaded.

**错误描述**

系统CPU占用率过高，资源采集无法启动。

**可能原因**

整机系统CPU占用率超过70%，系统负载过高。

**处理步骤**

关闭部分高负载进程，待系统CPU占用率降至70%以下后重试。

## 11400428 系统可用内存不足

**错误信息**

The available memory space is insufficient.

**错误描述**

整机系统可用内存低于2GB。

**可能原因**

整机系统可用内存低于2GB，内存压力过大。

**处理步骤**

关闭部分进程释放内存，待系统可用内存高于2GB后重试。

## 11400429 系统可用存储空间不足

**错误信息**

The available storage space is insufficient.

**错误描述**

整机系统可用存储空间低于存储阈值，阈值为总存储容量的3%与15GB中的较大值。

**可能原因**

整机系统可用存储空间低于存储阈值。

**处理步骤**

清理设备存储空间，待可用存储空间高于存储阈值（总存储容量的3%与15GB中的较大值）后重试。

## 11400430 资源采集启动或停止失败

**错误信息**

Other profiling errors.

**错误描述**

资源采集启动/停止失败。

**可能原因**

资源采集启动或停止过程中发生其他错误。

**处理步骤**

检查系统日志定位具体原因，稍后重试。

## 11400431 资源采集异步嵌套深度参数无效

**错误信息**

Invalid nesting depth.

**错误描述**

资源采集异步嵌套深度参数无效。

**可能原因**

maxAsyncNestingDepth取值不在[0, 16]范围内。

**处理步骤**

检查maxAsyncNestingDepth参数，确保取值为[0, 16]内的整数。

## 11400432 资源采集异步任务回栈深度参数无效

**错误信息**

Invalid async-stack depth.

**错误描述**

资源采集异步任务回栈深度参数无效。

**可能原因**

maxAsyncTaskStackDepth取值不在[1, 256]范围内。

**处理步骤**

检查maxAsyncTaskStackDepth参数，确保取值为[1, 256]内的整数。
