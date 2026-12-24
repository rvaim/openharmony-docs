# @ohos.multimodalAwareness.onScreen (屏上感知)
<!--Kit: Multimodal Awareness Kit-->
<!--Subsystem: MultimodalAwareness-->
<!--Owner: @majincen-->
<!--Designer: @baidengke-->
<!--Tester: @judan-->
<!--Adviser: @hu-zhiqiang1-->

本模块提供对屏上内容的感知能力，支持获取页面内容、链接、截屏等信息。同时可识别阅读场景、短视频场景等应用场景，提供文章标题、正文等实体信息，以及点击、滚动等交互信息。此外，直播类应用可通过本模块提供的declarePageInfo、updatePageInfo接口，主动声明和更新自身直播页面信息（如直播状态、会话信息等），由系统发布对应的直播状态广播，供屏上感知业务使用，实现直播场景的感知与状态同步。

> **说明：**
>
> 本模块首批接口从API version 26.1.0开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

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
| liveStatus | [OnscreenLiveStatus](#onscreenlivestatus) | 否 | 否 | 直播状态。 |

## OnscreenPageItem

直播页面中的数据项。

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
| appName | string | 否 | 否 | 应用名称，需为非空字符串，长度范围为1~128个字符。 |
| bundleName | string | 否 | 否 | 应用包名，必须为调用方自身应用的包名，传入其他应用的包名将返回401错误码。 |
| items | [OnscreenPageItem](#onscreenpageitem)[] | 否 | 否 | 数据项信息，至少包含1个直播数据项、上限50个。 |
| miniProgramId | string | 否 | 是 | 小程序ID，例如微信或支付宝的ID。未设置表示非小程序页面。 |
| miniProgramName | string | 否 | 是 | 第三方小程序名称。未设置表示非小程序页面。 |
| sessionId | number | 否 | 否 | 应用会话ID，为long类型整数，取值范围[-2^63, 2^63-1]，用于唯一标识一场直播会话，由调用方应用自行分配，同一场直播会话中应保持不变。 |

## OnscreenPageInfoEntry

待更新的页面信息条目，由declarePageInfo返回的页面信息唯一标识key和新的页面信息组成。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

| 名称 | 类型 | 只读 | 可选 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| info | [OnscreenPageInfo](#onscreenpageinfo) | 否 | 否 | 页面信息，其中bundleName必须为调用方自身应用的包名。 |
| key | string | 否 | 否 | declarePageInfo返回的页面信息唯一标识key。 |

## onScreen.declarePageInfo

declarePageInfo(info: OnscreenPageInfo): Promise&lt;string&gt;

声明当前直播页面的信息，供屏上感知业务使用。使用Promise异步回调。

接口返回系统生成的页面信息唯一标识key，后续可通过该key调用[onScreen.updatePageInfo](#onscreenupdatepageinfo)更新页面信息。每开始一场直播均应调用一次本接口进行声明；重复调用时，系统会生成新的key，并发布与本次调用传入的直播状态（liveStatus）对应的直播状态广播（即系统将直播状态变化通知给屏上感知业务的相关方）。declarePageInfo与updatePageInfo的整体协作流程如下图所示。

```mermaid
flowchart LR
    A[应用调用declarePageInfo声明直播页面信息] --> B[系统校验声明方身份并生成唯一key返回]
    B --> C[直播状态或会话变化时应用携带key调用updatePageInfo]
    C --> D[系统校验通过后覆盖原页面信息并发布直播状态广播]
```

直播状态迁移关系如下图所示，直播状态通过declarePageInfo声明初始状态，并通过updatePageInfo更新。

```mermaid
stateDiagram-v2
    [*] --> START: declarePageInfo(liveStatus=START)
    START --> PAUSE: updatePageInfo(liveStatus=PAUSE)
    PAUSE --> RESUME: updatePageInfo(liveStatus=RESUME)
    RESUME --> PAUSE: updatePageInfo(liveStatus=PAUSE)
    START --> STOP: updatePageInfo(liveStatus=STOP)
    PAUSE --> STOP: updatePageInfo(liveStatus=STOP)
    RESUME --> STOP: updatePageInfo(liveStatus=STOP)
    STOP --> [*]
```

> **说明：**
>
> 调用方只能声明自身应用的页面信息，传入其他应用的bundleName将返回401错误码。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

**原子化服务API**：从API version 26.1.0开始，该接口支持在原子化服务中使用。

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
| 34000001 | Service exception. Possible causes: 1. The on-screen awareness service is abnormal or not ready. How to fix: 1. Try again later; 2. If the error persists, restart the app and retry. |

**示例：**

```js
import { onScreen } from '@kit.MultimodalAwarenessKit';

const OWN_BUNDLE_NAME: string = 'com.example.myapplication'; // 调用方自身应用包名，需替换为实际包名

class LivePageController {
  private pageKey: string = '';
  private sessionId: string = '123456';
  private appName: string = '直播示例';
  private resultMsg: string = '';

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
            liveStatus: liveStatus // 必填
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
      this.resultMsg = `declare failed. Code: ${err.code}, message: ${err.message}`;
    }
  }
}
```

## onScreen.updatePageInfo

updatePageInfo(infoList: OnscreenPageInfoEntry[]): Promise&lt;void&gt;

更新已声明直播页面的信息。使用Promise异步回调。

入参中的key为[onScreen.declarePageInfo](#onscreendeclarepageinfo)返回的页面信息唯一标识key，列表长度取值范围为1~50。当本次传入的直播状态（liveStatus）或会话ID（sessionId）与上一次声明或更新时传入的值不同时，系统会发布与本次传入的直播状态对应的直播状态广播（即系统将直播状态变化通知给屏上感知业务的相关方）；传入相同key时，后传入的页面信息会覆盖先前的页面信息。

> **说明：**
>
> 1. 必须先调用declarePageInfo完成声明并获取返回的key，方可调用本接口更新页面信息；未持有有效key时调用本接口将整体校验失败并返回401错误码。
> 2. 系统对入参列表进行整体校验：列表中任一项校验失败（例如key不属于调用方或bundleName不是调用方自身应用）时，本次更新整体失败并返回401错误码，所有页面信息均不生效。

整体校验机制如下图所示。

```mermaid
flowchart TD
    A[调用updatePageInfo传入页面信息列表] --> B{系统逐项校验key与bundleName}
    B -- 任一项校验失败 --> C[本次更新整体失败并返回401错误码，所有页面信息均不生效]
    B -- 全部校验通过 --> D[列表中页面信息全部更新生效]
```

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.MultimodalAwareness.OnScreenAwareness

**原子化服务API**：从API version 26.1.0开始，该接口支持在原子化服务中使用。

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
| 34000001 | Service exception. Possible causes: 1. The on-screen awareness service is abnormal or not ready. How to fix: 1. Try again later; 2. If the error persists, restart the app and retry. |

**示例：**

```js
import { onScreen } from '@kit.MultimodalAwarenessKit';

const OWN_BUNDLE_NAME: string = 'com.example.myapplication'; // 调用方自身应用包名，需替换为实际包名

class LivePageController {
  private pageKey: string = '';
  private sessionId: string = '123456';
  private appName: string = '直播示例';
  private resultMsg: string = '';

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
            liveStatus: liveStatus // 必填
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
      this.resultMsg = `update failed. Code: ${err.code}, message: ${err.message}`;
    }
  }
}
```
