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
| declarePageInfo(info: OnscreenPageInfo): Promise\<string\>; | 声明当前直播页面的信息，返回系统生成的页面信息唯一标识key。 |
| updatePageInfo(infoList: OnscreenPageInfoEntry[]): Promise\<void\>; | 更新已声明直播页面的信息。 |

具体API说明详见[@ohos.multimodalAwareness.onScreen (屏上感知)](../../reference/apis-multimodalawareness-kit/js-apis-awareness-onScreen.md)。

### 约束与限制

- 仅支持手机（Phone）、平板（Tablet）设备，其他设备类型调用接口时返回801错误码。
- 调用方只能声明或更新自身应用的页面信息，传入其他应用的bundleName将返回401错误码。
- items至少包含1个直播数据项，上限50个；updatePageInfo入参列表长度取值范围为1~50。
- 每开始一场直播均应调用一次declarePageInfo进行声明，重复调用会生成新的key，并发布对应的直播状态广播。
- updatePageInfo对入参列表进行整单校验，列表中任一项校验失败（例如key不属于调用方或bundleName不是调用方自身应用）时，整次更新失败并返回401错误码，列表中的页面信息均不会生效。
- 接口调用异常时，可能返回错误码34000001（服务异常），错误码的详细介绍请参考[屏上感知错误码](../../reference/apis-multimodalawareness-kit/errorcode-onScreen.md)。

### 开发步骤

1. 导入模块。

   <!-- @[onscreen_import](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Stationary/LiveAssistant/entry/src/main/ets/pages/Index.ets) -->

   ``` TypeScript
   import onScreen from '@ohos.multimodalAwareness.onScreen';
   ```

2. 声明直播页面信息。

   开始直播时调用declarePageInfo，保存返回的页面信息唯一标识key，供后续更新页面信息使用。

   <!-- @[onscreen_page_info](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Stationary/LiveAssistant/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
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
   ```

3. 更新直播页面信息。

   直播状态变化时，使用declarePageInfo返回的key，调用updatePageInfo更新页面信息。

   <!-- @[onscreen_page_info](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Stationary/LiveAssistant/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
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
   ```
