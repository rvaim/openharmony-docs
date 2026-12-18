# 屏上感知开发指导
<!--Kit: Multimodal Awareness Kit-->
<!--Subsystem: MultimodalAwareness-->
<!--Owner: @majincen-->
<!--Designer: @baidengke-->
<!--Tester: @judan-->
<!--Adviser: @hu-zhiqiang1-->

## 概述

onScreen（屏上感知）模块提供对屏上内容的感知能力。直播类应用可通过本模块向系统声明和更新直播页面的信息（包括应用信息、会话信息、直播状态等），系统基于声明的信息发布对应的直播状态广播，供屏上感知业务使用。

详细的接口介绍请参考[@ohos.multimodalAwareness.onScreen (屏上感知)](../../reference/apis-multimodalawareness-kit/js-apis-awareness-onScreen.md)。

## 直播页面信息声明与更新开发指导

### 场景介绍

直播应用开始一场直播时，调用declarePageInfo向系统声明当前直播页面的信息；直播过程中状态发生变化（如暂停、恢复、结束）时，调用updatePageInfo更新页面信息。适用于直播状态同步、直播场景识别等场景。

从API version 26.1.0开始支持。仅支持Stage模型。

### 接口说明

| 接口名 | 描述 |
| ------ | ---- |
| declarePageInfo(info: [OnscreenPageInfo](#onscreenpageinfo)): Promise\<string\>; | 声明当前直播页面的信息，返回系统生成的页面信息唯一标识key。 |
| updatePageInfo(infoList: [OnscreenPageInfoEntry](#onscreenpageinfoentry)[]): Promise\<void\>; | 更新已声明直播页面的信息。 |

### 参数说明

**OnscreenPageInfo**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| appName | string | 是 | 应用名称。 |
| bundleName | string | 是 | 应用Bundle名称，必须为调用方自身应用的包名。 |
| items | [OnscreenPageItem](#onscreenpageitem)[] | 是 | 数据项信息，至少包含1个直播数据项，上限50个。 |
| miniProgramId | string | 否 | 小程序ID，例如微信或支付宝的ID。未设置表示非小程序页面。 |
| miniProgramName | string | 否 | 第三方小程序名称。未设置表示非小程序页面。 |
| sessionId | number | 是 | 应用会话ID，为long类型整数。 |

**OnscreenPageItem**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| itemInfo | [OnscreenPageItemInfo](#onscreenpageiteminfo) | 是 | 数据项信息。 |

**OnscreenPageItemInfo**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| itemName | [OnscreenPageItemName](#onscreenpageitemname) | 是 | 数据项名称，当前仅支持LIVE。 |
| itemType | [OnscreenPageItemType](#onscreenpageitemtype) | 是 | 数据项类型，当前仅支持ONSCREEN_SCENARIO。 |
| liveStatus | [OnscreenLiveStatus](#onscreenlivestatus) | 是 | 直播状态。 |

**OnscreenLiveStatus**

| 值 | 说明 |
| ---- | ---- |
| 0 | 开始直播（START）。 |
| 1 | 结束直播（STOP）。 |
| 2 | 暂停直播（PAUSE）。 |
| 3 | 恢复直播（RESUME）。 |

**OnscreenPageInfoEntry**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| key | string | 是 | declarePageInfo返回的页面信息唯一标识key。 |
| info | [OnscreenPageInfo](#onscreenpageinfo) | 是 | 页面信息。 |

### 约束与限制

- 仅支持手机（Phone）、平板（Tablet）设备，其他设备类型调用接口时返回801错误码。
- 调用方只能声明或更新自身应用的页面信息，传入其他应用的bundleName将返回401错误码。
- items至少包含1个直播数据项，上限50个；updatePageInfo入参列表长度取值范围为1~50。
- 每开始一场直播均应调用一次declarePageInfo进行声明，重复调用会生成新的key，并发布对应的直播状态广播。
- updatePageInfo对入参列表进行整单校验，列表中任一项校验失败（例如key不属于调用方或bundleName不是调用方自身应用）时，整次更新失败并返回401错误码，列表中的页面信息均不会生效。
- 接口调用异常时，可能返回错误码34000001（服务异常），错误码的详细介绍请参考[屏上感知错误码](../../reference/apis-multimodalawareness-kit/errorcode-onScreen.md)。

### 开发步骤

1. 导入模块。

   ``` TypeScript
   import { onScreen } from '@kit.MultimodalAwarenessKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```

2. 声明直播页面信息。

   开始直播时调用declarePageInfo，保存返回的页面信息唯一标识key，供后续更新页面信息使用。

   ``` TypeScript
   const info: onScreen.OnscreenPageInfo = {
     bundleName: 'com.example.liveapp',
     appName: '直播助手',
     sessionId: 20261211001,
     items: [
       {
         itemInfo: {
           itemName: onScreen.OnscreenPageItemName.LIVE,
           itemType: onScreen.OnscreenPageItemType.ONSCREEN_SCENARIO,
           liveStatus: onScreen.OnscreenLiveStatus.START
         }
       }
     ]
   };

   try {
     onScreen.declarePageInfo(info).then((key: string) => {
       console.info(`declare page info succeed, key: ${key}`);
     }).catch((err: BusinessError) => {
       console.error(`declare page info failed, Code: ${err.code}, message: ${err.message}`);
     });
   } catch (err) {
     console.error(`declare page info failed, Code: ${(err as BusinessError).code}, message: ${(err as BusinessError).message}`);
   }
   ```

3. 更新直播页面信息。

   直播状态变化时，使用declarePageInfo返回的key，调用updatePageInfo更新页面信息。

   ``` TypeScript
   // key为declarePageInfo成功返回的页面信息唯一标识key
   const info: onScreen.OnscreenPageInfo = {
     bundleName: 'com.example.liveapp',
     appName: '直播助手',
     sessionId: 20261211001,
     items: [
       {
         itemInfo: {
           itemName: onScreen.OnscreenPageItemName.LIVE,
           itemType: onScreen.OnscreenPageItemType.ONSCREEN_SCENARIO,
           liveStatus: onScreen.OnscreenLiveStatus.STOP
         }
       }
     ]
   };

   const entry: onScreen.OnscreenPageInfoEntry = {
     key: 'lp_1796893637508_1',
     info: info
   };

   try {
     onScreen.updatePageInfo([entry]).then(() => {
       console.info('update page info succeed');
     }).catch((err: BusinessError) => {
       console.error(`update page info failed, Code: ${err.code}, message: ${err.message}`);
     });
   } catch (err) {
     console.error(`update page info failed, Code: ${(err as BusinessError).code}, message: ${(err as BusinessError).message}`);
   }
   ```
