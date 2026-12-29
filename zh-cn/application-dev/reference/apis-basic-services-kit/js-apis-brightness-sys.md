# @ohos.brightness (屏幕亮度)(系统接口)

<!--Kit: Basic Services Kit-->
<!--Subsystem: PowerManager-->
<!--Owner: @zhang-yinglie; @volcano_wang-->
<!--Designer: @wangyantian0-->
<!--Tester: @alien0208-->
<!--Adviser: @fang-jinxu-->

该模块提供屏幕亮度的设置接口，支持设置指定亮度值及连续调节亮度，适用于需要在应用中动态控制屏幕亮度的场景，可实现屏幕亮度的精细化管理。

> **说明：**
>
> - 本模块首批接口从 API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
>
> - 本模块接口为系统接口。

## 导入模块

```js
import { brightness } from '@kit.BasicServicesKit';
```

## brightness.setValue

setValue(value: number): void

设置系统的屏幕亮度。适用于需要固定屏幕亮度的场景，例如阅读应用、视频播放应用、夜间模式等。若需要连续调节亮度，建议使用setValue(value: number, continuous: boolean)接口。

**系统接口：** 此接口为系统接口。

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**参数：**

| 参数名 | 类型   | 必填 | 说明                    |
| ------ | ------ | ---- | ----------------------- |
| value  | number | 是   | 亮度的值。取值范围：(0, 255]。超出时会设置为系统定义的亮度最小或最大值。 |

**错误码：**

以下错误码的详细介绍请参见[屏幕亮度错误码](errorcode-brightness.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID   | 错误信息    |
|---------|---------|
| 4700101 | Failed to connect to the service. |
| 401     | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2.Incorrect parameter types. |
| 202     | Permission verification failed. A non-system application calls a system API.  |

**示例：**

```js
try {
    brightness.setValue(128);
} catch (err) {
    console.error(`Failed to set brightness. Code: ${err.code}, message: ${err.message}`);
}
```

## brightness.setValue<sup>11+</sup>

setValue(value: number, continuous: boolean): void

设置系统的屏幕亮度。用于连续调节亮度的场景，在连续调节亮度过程中，设置continuous为true可减少不必要的系统亮度刷新，结束时设置continuous为false恢复正常刷新模式，从而提升连续调节时的流畅度。

**系统接口：** 此接口为系统接口。

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**参数：**

| 参数名 | 类型   | 必填 | 说明                    |
| ------ | ------ | ---- | ----------------------- |
| value  | number | 是   | 亮度的值。取值范围：(0, 255]。超出时会设置为系统定义的亮度最小或最大值。 |
| continuous  | boolean | 是   | 亮度调节是否连续。true表示亮度调节连续，false表示亮度调节不连续。 |

**错误码：**

以下错误码的详细介绍请参见[屏幕亮度错误码](errorcode-brightness.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID   | 错误信息    |
|---------|---------|
| 4700101 | Failed to connect to the service. |
| 401     | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2.Incorrect parameter types. |
| 202     | Permission verification failed. A non-system application calls a system API.  |

**示例：**

```js
try {
    brightness.setValue(128, true);
} catch (err) {
    console.error(`Failed to set brightness. Code: ${err.code}, message: ${err.message}`);
}
```

## brightness.setValue

setValue(value: number, continuous: boolean, displayId: number): void

设置指定屏幕的亮度。用于连续调节亮度的场景，在连续调节亮度过程中，设置continuous为true可减少不必要的系统亮度刷新，结束时设置continuous为false恢复正常刷新模式，从而提升连续调节时的流畅度。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**参数：**

| 参数名 | 类型   | 必填 | 说明                    |
| ------ | ------ | ---- | ----------------------- |
| value  | number | 是   | 亮度的值。取值范围：[0, 255]。超出时会设置为系统定义的亮度最小或最大值。 |
| continuous  | boolean | 是   | 亮度调节是否连续。true表示亮度调节连续，false表示亮度调节不连续。 |
| displayId  | number | 是   | 屏幕ID。取值范围：[0, 10000]。 |

**错误码：**

以下错误码的详细介绍请参见[屏幕亮度错误码](errorcode-brightness.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID   | 错误信息    |
|---------|---------|
| 202     | Permission verification failed. A non-system application calls a system API.  |
| 4700101 | Failed to connect to the service. |

**示例：**

```js
try {
    brightness.setValue(128, true, 0);
} catch (err) {
    console.error(`Failed to set brightness. Code: ${err.code}, message: ${err.message}`);
}
```

## brightness.isScreenFlashSupport

isScreenFlashSupport(): boolean

检查当前设备是否支持屏幕闪烁。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 查询结果：如果支持屏幕闪烁，则为true；否则为false。 |

**错误码：**

以下错误码的详细介绍请参见[屏幕亮度错误码](errorcode-brightness.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 4700101 | Failed to connect to the service. |

**示例：**

```js
try {
    let isSupport = brightness.isScreenFlashSupport();
    console.info(`Screen flash support: ${isSupport}`);
} catch (err) {
    console.error(`Failed to check screen flash support. Code: ${err.code}, message: ${err.message}`);
}
```

## brightness.setAutoModeEnabled

setAutoModeEnabled(enable: boolean): void

设置屏幕ID为0的屏幕是否使能自动亮度调节模式。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | boolean | 是 | 是否使能自动亮度调节模式。true表示使能自动亮度调节模式，false表示不使能。 |

**错误码：**

以下错误码的详细介绍请参见[屏幕亮度错误码](errorcode-brightness.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 4700101 | Failed to connect to the service. |

**示例：**

```js
try {
    brightness.setAutoModeEnabled(true);
} catch (err) {
    console.error(`Failed to set auto mode enabled. Code: ${err.code}, message: ${err.message}`);
}
```

## brightness.setAutoModeEnabled

setAutoModeEnabled(enable: boolean, displayId: number): void

设置指定屏幕是否使能自动亮度调节模式。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | boolean | 是 | 是否使能自动亮度调节模式。true表示使能自动亮度调节模式，false表示不使能。 |
| displayId | number | 是 | 屏幕ID。取值范围：[0, 10000]。 |

**错误码：**

以下错误码的详细介绍请参见[屏幕亮度错误码](errorcode-brightness.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 4700101 | Failed to connect to the service. |

**示例：**

```js
try {
    brightness.setAutoModeEnabled(true, 0);
} catch (err) {
    console.error(`Failed to set auto mode enabled. Code: ${err.code}, message: ${err.message}`);
}
```

## brightness.getAutoModeEnabled

getAutoModeEnabled(): boolean

查询屏幕ID为0的屏幕是否使能自动亮度调节模式。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 查询结果：如果使能自动亮度调节模式，则为true；否则为false。 |

**错误码：**

以下错误码的详细介绍请参见[屏幕亮度错误码](errorcode-brightness.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 4700101 | Failed to connect to the service. |

**示例：**

```js
try {
    let enabled = brightness.getAutoModeEnabled();
    console.info(`Auto mode enabled: ${enabled}`);
} catch (err) {
    console.error(`Failed to get auto mode enabled. Code: ${err.code}, message: ${err.message}`);
}
```

## brightness.getAutoModeEnabled

getAutoModeEnabled(displayId: number): boolean

查询指定屏幕是否使能自动亮度调节模式。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| displayId | number | 是 | 屏幕ID。取值范围：[0, 10000]。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 查询结果：如果使能自动亮度调节模式，则为true；否则为false。 |

**错误码：**

以下错误码的详细介绍请参见[屏幕亮度错误码](errorcode-brightness.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 4700101 | Failed to connect to the service. |

**示例：**

```js
try {
    let enabled = brightness.getAutoModeEnabled(0);
    console.info(`Auto mode enabled: ${enabled}`);
} catch (err) {
    console.error(`Failed to get auto mode enabled. Code: ${err.code}, message: ${err.message}`);
}
```

## brightness.onAutoModeChange

onAutoModeChange(callback: Callback&lt;boolean&gt;): void

注册屏幕ID为0的屏幕自动亮度调节模式变化事件的监听器。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback&lt;boolean&gt; | 是 | 回调函数。返回true表示自动亮度调节模式已开启；返回false表示自动亮度调节模式已关闭。 |

**错误码：**

以下错误码的详细介绍请参见[屏幕亮度错误码](errorcode-brightness.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 4700101 | Failed to connect to the service. |

**示例：**

```js
let callback = (enabled: boolean) => {
    console.info(`Auto mode changed: ${enabled}`);
};
try {
    brightness.onAutoModeChange(callback);
} catch (err) {
    console.error(`Failed to register auto mode change callback. Code: ${err.code}, message: ${err.message}`);
}
```

## brightness.offAutoModeChange

offAutoModeChange(callback?: Callback&lt;boolean&gt;): void

注销自动亮度调节模式变化事件的监听器。如果该回调函数未注册，则不做任何操作。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback&lt;boolean&gt; | 否 | 需要取消事件注册的回调函数。 |

**错误码：**

以下错误码的详细介绍请参见[屏幕亮度错误码](errorcode-brightness.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 4700101 | Failed to connect to the service. |

**示例：**

```js
let callback = (enabled: boolean) => {
    console.info(`Auto mode changed: ${enabled}`);
};
try {
    brightness.offAutoModeChange(callback);
} catch (err) {
    console.error(`Failed to unregister auto mode change callback. Code: ${err.code}, message: ${err.message}`);
}
```

## brightness.onAutoModeChangeByDisplayId

onAutoModeChangeByDisplayId(displayId: number, callback: Callback&lt;boolean&gt;): void

注册指定屏幕自动亮度调节模式变化事件的监听器。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| displayId | number | 是 | 屏幕ID。取值范围：[0, 10000]。 |
| callback | Callback&lt;boolean&gt; | 是 | 回调函数。返回true表示自动亮度调节模式已开启；返回false表示自动亮度调节模式已关闭。 |

**错误码：**

以下错误码的详细介绍请参见[屏幕亮度错误码](errorcode-brightness.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 4700101 | Failed to connect to the service. |

**示例：**

```js
let callback = (enabled: boolean) => {
    console.info(`Auto mode changed: ${enabled}`);
};
try {
    brightness.onAutoModeChangeByDisplayId(0, callback);
} catch (err) {
    console.error(`Failed to register auto mode change callback. Code: ${err.code}, message: ${err.message}`);
}
```

## brightness.offAutoModeChangeByDisplayId

offAutoModeChangeByDisplayId(displayId: number, callback?: Callback&lt;boolean&gt;): void

注销自动亮度调节模式变化事件的监听器。如果指定ID的监听器不存在，则不做任何操作。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力：** SystemCapability.PowerManager.DisplayPowerManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| displayId | number | 是 | 屏幕ID。取值范围：[0, 10000]。 |
| callback | Callback&lt;boolean&gt; | 否 | 需要取消事件注册的回调函数。 |

**错误码：**

以下错误码的详细介绍请参见[屏幕亮度错误码](errorcode-brightness.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 4700101 | Failed to connect to the service. |

**示例：**

```js
let callback = (enabled: boolean) => {
    console.info(`Auto mode changed: ${enabled}`);
};
try {
    brightness.offAutoModeChangeByDisplayId(0, callback);
} catch (err) {
    console.error(`Failed to unregister auto mode change callback. Code: ${err.code}, message: ${err.message}`);
}
```
