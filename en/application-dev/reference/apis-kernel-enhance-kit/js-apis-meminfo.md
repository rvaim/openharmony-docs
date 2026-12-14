# @ohos.meminfo (Memory Hardware Information)

<!--Kit: Kernel Enhance Kit-->
<!--Subsystem: Kernel-->
<!--Owner: @wl92-->
<!--Designer: @wl92-->
<!--Tester: @lianxuanself-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=e9928d92735a140274d57e9b82f3b5e88f613b70 translatedAt=2026-12-09T01:15:40.275Z pushedAt=2026-12-11T01:55:48.312Z nl=1 -->

This module provides the capability to query memory hardware information, including the total memory capacity and memory frequency. It applies to scenarios where the memory hardware specifications of a device need to be obtained, such as device information display.

## Modules to Import

```ts
import { meminfo } from '@kit.KernelEnhanceKit';
```

## meminfo.getMemoryCapacity

getMemoryCapacity(): int

Obtains the total memory capacity of the system.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System capability:** SystemCapability.Kernel.Memory

**Return value**

| Type | Description |
| ---- | ----------- |
| int  | Total memory capacity, in MB. If it does not exist, 0 is returned. |

**Example**:

```ts
import { meminfo } from '@kit.KernelEnhanceKit';

let memoryCapacity: int = meminfo.getMemoryCapacity();
console.info(`memoryCapacity = ${memoryCapacity} MB`);
```

## meminfo.getMemoryFrequency

getMemoryFrequency(): int

Obtains the memory frequency.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System capability:** SystemCapability.Kernel.Memory

**Return value**

| Type | Description |
| ---- | ----------- |
| int  | Memory frequency, in MHz. If it does not exist, **0** is returned. |

**Example**:

```ts
import { meminfo } from '@kit.KernelEnhanceKit';

let memoryFrequency: int = meminfo.getMemoryFrequency();
console.info(`memoryFrequency = ${memoryFrequency} MHz`);
```
