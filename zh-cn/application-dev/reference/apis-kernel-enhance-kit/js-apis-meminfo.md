# @ohos.meminfo (内存硬件信息)

<!--Kit: Kernel Enhance Kit-->
<!--Subsystem: Kernel-->
<!--Owner: @wl92-->
<!--Designer: @wl92-->
<!--Tester: @lianxuanself-->
<!--Adviser: @fang-jinxu-->

本模块提供内存硬件信息查询能力，包括内存总容量和内存频率。适用于设备信息展示等需要获取设备内存硬件规格的场景。

**起始版本**：26.1.0

## 导入模块

```js
import { meminfo } from '@kit.KernelEnhanceKit';
```

## meminfo.getMemoryCapacity

getMemoryCapacity(): number

同步获取设备内存总容量，单位为MB；如果无法获取到内存总容量信息，则返回0。适用于设备信息展示等需要获取设备内存硬件规格的场景。

**起始版本**：26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Kernel.Memory

**返回值**：

| 类型   | 说明                                         |
| ------ | -------------------------------------------- |
| number | 内存总容量，单位为MB。如果无法获取到内存总容量信息，则返回0。 |

**示例**：

```js
import { meminfo } from '@kit.KernelEnhanceKit';

let memoryCapacity: number = meminfo.getMemoryCapacity();
console.info(`memoryCapacity = ${memoryCapacity} MB`);
```

## meminfo.getMemoryFrequency

getMemoryFrequency(): number

同步获取设备内存频率，单位为MHz；如果无法获取到内存频率信息，则返回0。适用于设备信息展示等需要获取设备内存硬件规格的场景。

**起始版本**：26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Kernel.Memory

**返回值**：

| 类型   | 说明                                         |
| ------ | -------------------------------------------- |
| number | 内存频率，单位为MHz。如果无法获取到内存频率信息，则返回0。 |

**示例**：

```js
import { meminfo } from '@kit.KernelEnhanceKit';

let memoryFrequency: number = meminfo.getMemoryFrequency();
console.info(`memoryFrequency = ${memoryFrequency} MHz`);
```
