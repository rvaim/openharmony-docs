# @ohos.multimodalAwareness.onScreen (屏上感知)
<!--Kit: Multimodal Awareness Kit-->
<!--Subsystem: MultimodalAwareness-->
<!--Owner: @majincen-->
<!--Designer: @baidengke-->
<!--Tester: @judan-->
<!--Adviser: @hu-zhiqiang1-->

本模块提供对屏上内容的感知能力，支持获取页面内容、链接、截屏等信息，识别阅读场景、短视频场景等应用场景，提供文章标题、正文等实体信息，以及点击、滚动等交互信息。

> **说明：**
>
> 本模块首批接口从API version 20开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

```ts
import { onScreen } from '@kit.MultimodalAwarenessKit';
```

## OnscreenPageItemName

直播数据项名称枚举。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

| 名称 | 值 | 说明 |
| ---- | ---- | ---- |
| LIVE | 0 | 直播数据项。 |

## OnscreenPageItemType

直播数据项类型枚举。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

| 名称 | 值 | 说明 |
| ---- | ---- | ---- |
| ONSCREEN_SCENARIO | 0 | 屏幕感知场景数据项。 |

## OnscreenLiveStatus

直播状态枚举。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

| 名称 | 值 | 说明 |
| ---- | ---- | ---- |
| START | 0 | 开始直播。 |
| STOP | 1 | 结束直播。 |
| PAUSE | 2 | 暂停直播。 |
| RESUME | 3 | 恢复直播。 |

## OnscreenPageItemInfo

直播数据项信息。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

| 名称 | 类型 | 只读 | 可选 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| itemName | [OnscreenPageItemName](#onscreenpageitemname) | 否 | 否 | 数据项名称。 |
| itemType | [OnscreenPageItemType](#onscreenpageitemtype) | 否 | 否 | 数据项类型。 |
| liveStatus | [OnscreenLiveStatus](#onscreenlivestatus) | 否 | 是 | 直播状态。 |

## OnscreenPageItem

直播页面中数据项。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

| 名称 | 类型 | 只读 | 可选 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| itemInfo | [OnscreenPageItemInfo](#onscreenpageiteminfo) | 否 | 否 | 数据项信息。 |

## OnscreenPageInfo

直播页面信息。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

| 名称 | 类型 | 只读 | 可选 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| appName | string | 否 | 否 | 应用名称。 |
| bundleName | string | 否 | 否 | 应用Bundle名称。 |
| items | [OnscreenPageItem](#onscreenpageitem)[] | 否 | 否 | 数据项信息，至少包含1个直播数据项，上限50个。 |
| miniProgramId | string | 否 | 是 | 小程序ID，例如微信或支付宝的ID。未设置表示非小程序页面。 |
| miniProgramName | string | 否 | 是 | 第三方小程序名称。未设置表示非小程序页面。 |
| sessionId | number | 否 | 否 | 应用会话ID，为long类型整数。 |

## OnscreenPageInfoEntry

待更新的页面信息条目，由declarePageInfo返回的页面信息唯一标识key和新的页面信息组成。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

| 名称 | 类型 | 只读 | 可选 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| info | [OnscreenPageInfo](#onscreenpageinfo) | 否 | 否 | 页面信息。 |
| key | string | 否 | 否 | declarePageInfo返回的页面信息唯一标识key。 |

## onScreen.declarePageInfo

declarePageInfo(info: [OnscreenPageInfo](#onscreenpageinfo)): Promise&lt;string&gt;

声明当前直播页面的信息，供屏上感知业务使用。使用Promise异步回调。

接口返回系统生成的页面信息唯一标识key，后续可通过该key调用[onScreen.updatePageInfo](#onscreenupdatepageinfo)更新页面信息。每开始一场直播均应调用一次本接口进行声明；重复调用会生成新的key，并发布对应的直播状态广播。

> **说明：**
>
> 调用方只能声明自身应用的页面信息，传入其他应用的bundleName将返回401错误码。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

**设备行为差异：** 该接口在Phone、Tablet中可正常调用，在其他设备类型中返回801错误码。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| info | [OnscreenPageInfo](#onscreenpageinfo) | 是 | 待声明的直播页面信息。其中bundleName必须为调用方自身应用的包名，items至少包含1个直播数据项、上限50个。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Promise&lt;string&gt; | Promise对象，返回系统生成的页面信息唯一标识key，非空且长度不超过64个字符。 |

**错误码：**

以下错误码的详细介绍请参见[屏上感知错误码](errorcode-onScreen.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Function can not work correctly due to limited device capabilities. |
| 34000001 | Service exception. |

**示例：**

```ts
import onScreen from '@ohos.multimodalAwareness.onScreen';

const OWN_BUNDLE_NAME: string = 'com.example.livedemo';

@Entry
@Component
struct Index {
  @State appName: string = 'LiveAssistant';
  @State sessionId: string = '20261221001';
  @State pageKey: string = '';
  @State resultMsg: string = '尚未调用';

  build() {
    Column() {
      Text(this.resultMsg)
    }
  }

  private buildPageInfo(liveStatus: onScreen.OnscreenLiveStatus): onScreen.OnscreenPageInfo | undefined {
    const sessionId: number = Number(this.sessionId);
    if (this.sessionId.trim() === '' || Number.isNaN(sessionId)) {
      this.resultMsg = 'sessionId 必须为数字';
      return undefined;
    }
    const info: onScreen.OnscreenPageInfo = {
      bundleName: OWN_BUNDLE_NAME, // 必填
      appName: this.appName, // 必填
      sessionId: sessionId, // 必填
      items: [
        {
          itemInfo: {
            itemName: onScreen.OnscreenPageItemName.LIVE,
            itemType: onScreen.OnscreenPageItemType.ONSCREEN_SCENARIO,
            liveStatus: liveStatus // 可选
          }
        }
      ]
    };
    return info;
  }

  private async doDeclare(): Promise<void> {
    try {
      const info: onScreen.OnscreenPageInfo | undefined =
        this.buildPageInfo(onScreen.OnscreenLiveStatus.START);
      if (info === undefined) {
        return;
      }
      const key: string = await onScreen.declarePageInfo(info);
      this.pageKey = key;
      this.resultMsg = `declare success, key: ${key}`;
    } catch (err) {
      this.resultMsg = `declare failed, ${JSON.stringify(err)}`;
    }
  }
}
```

## onScreen.updatePageInfo

updatePageInfo(infoList: [OnscreenPageInfoEntry](#onscreenpageinfoentry)[]): Promise&lt;void&gt;

更新已声明直播页面的信息。使用Promise异步回调。

入参中的key为[onScreen.declarePageInfo](#onscreendeclarepageinfo)返回的页面信息唯一标识key，列表长度取值范围为1~50。当直播状态或会话发生变化时，系统会发布对应的直播状态广播；传入相同key时，后传入的页面信息会覆盖先前的页面信息。

> **说明：**
>
> 1. 建议先调用declarePageInfo完成声明后再调用本接口。
> 2. 系统对入参列表进行整单校验，列表中任一项校验失败（例如key不属于调用方或bundleName不是调用方自身应用）时，整次更新失败并返回401错误码，列表中的页面信息均不会生效。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

**设备行为差异：** 该接口在Phone、Tablet中可正常调用，在其他设备类型中返回801错误码。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| infoList | [OnscreenPageInfoEntry](#onscreenpageinfoentry)[] | 是 | 待更新的页面信息列表，列表长度取值范围为1~50。每项仅可包含key和info两个字段，key必须为调用方已通过declarePageInfo声明返回的key；info中的bundleName必须为调用方自身应用的包名，info中的items至少包含1个直播数据项、上限50个。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[屏上感知错误码](errorcode-onScreen.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Function can not work correctly due to limited device capabilities. |
| 34000001 | Service exception. |

**示例：**

```ts
import onScreen from '@ohos.multimodalAwareness.onScreen';

const OWN_BUNDLE_NAME: string = 'com.example.livedemo';

@Entry
@Component
struct Index {
  @State appName: string = 'LiveAssistant';
  @State sessionId: string = '20261221001';
  @State pageKey: string = '';
  @State resultMsg: string = '尚未调用';

  build() {
    Column() {
      Text(this.resultMsg)
    }
  }

  private buildPageInfo(liveStatus: onScreen.OnscreenLiveStatus): onScreen.OnscreenPageInfo | undefined {
    const sessionId: number = Number(this.sessionId);
    if (this.sessionId.trim() === '' || Number.isNaN(sessionId)) {
      this.resultMsg = 'sessionId 必须为数字';
      return undefined;
    }
    const info: onScreen.OnscreenPageInfo = {
      bundleName: OWN_BUNDLE_NAME, // 必填
      appName: this.appName, // 必填
      sessionId: sessionId, // 必填
      items: [
        {
          itemInfo: {
            itemName: onScreen.OnscreenPageItemName.LIVE,
            itemType: onScreen.OnscreenPageItemType.ONSCREEN_SCENARIO,
            liveStatus: liveStatus // 可选
          }
        }
      ]
    };
    return info;
  }

  private async doUpdate(liveStatus: onScreen.OnscreenLiveStatus): Promise<void> {
    if (this.pageKey === '') {
      this.resultMsg = '请先 declare 获取 key';
      return;
    }
    const info: onScreen.OnscreenPageInfo | undefined = this.buildPageInfo(liveStatus);
    if (info === undefined) {
      return;
    }
    const entry: onScreen.OnscreenPageInfoEntry = {
      key: this.pageKey,
      info: info
    };
    try {
      await onScreen.updatePageInfo([entry]);
      this.resultMsg = `update success, liveStatus: ${liveStatus}`;
    } catch (err) {
      this.resultMsg = `update failed, ${JSON.stringify(err)}`;
    }
  }
}
```
