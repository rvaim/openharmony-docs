# Class (AVCastPickerHelper)(系统接口)
<!--Kit: AVSession Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @gcw_7KSyM10J; @devil_red-->
<!--Designer: @gcw_7KSyM10J-->
<!--Tester: @chenmingxi1_huawei-->
<!--Adviser: @w_Machine_cc-->

投播选择器对象，样式显示为半模态，实际会绑定全模态页面，可用于选择本地和投播设备。在使用前，需要创建AVCastPickerHelper实例。

> **说明：**
>
> - 本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
>
> - 本Class首批接口从API version 14开始支持。
>
> - 当前页面仅包含本Class的系统接口，其他公开接口参见[Class (AVCastPickerHelper)](arkts-apis-avsession-AVCastPickerHelper.md)。
>
> - AVCastPickerHelper样式显示为半模态，实际会绑定[全模态页面（bindContentCover()）](../apis-arkui/arkui-ts/ts-universal-attributes-modal-transition.md#bindcontentcover)。
>
> - 本模块从API版本26.0.0开始支持Wearable设备。

## 导入模块

```ts
import { avSession } from '@kit.AVSessionKit';
```

## closeAll

static closeAll(): Promise\<void>

关闭本进程下所有由PickerHelper创建的AVCastPicker。如果需要再次显示AVCastPicker，若开发者需要获取组件ID，则通过[selectForId()](arkts-apis-avsession-AVCastPickerHelper.md#selectforid)拉起；否则使用[select()](arkts-apis-avsession-AVCastPickerHelper.md#select14)拉起。使用Promise异步回调。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.AVCast

**返回值：**

| 类型           | 说明                          |
| -------------- | ----------------------------- |
| Promise\<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| -------- | ---------------------------------------- |
| 202 | Permission verification failed. A non-system application calls a system API. |

**示例：**

```ts
import { avSession } from '@kit.AVSessionKit';

async function closeAllPicker() {
  avSession.AVCastPickerHelper.closeAll().then(() => {
    console.info('Succeeded in closing all pickers.');
  });
}
```
