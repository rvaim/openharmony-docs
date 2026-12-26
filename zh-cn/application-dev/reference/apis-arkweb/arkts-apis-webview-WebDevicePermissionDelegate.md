# Class (WebDevicePermissionDelegate)
<!--Kit: ArkWeb-->
<!--Subsystem: Web-->
<!--Owner: @zhang-yinglie-->
<!--Designer: @handyohos-->
<!--Tester: @ghiker-->
<!--Adviser: @HelloShuo-->

WebDevicePermissionDelegate是Web设备权限代理类，用于处理ArkWeb与应用之间的设备权限交互，适用于网页通过WebUSB等方式访问设备、需要应用自主管控设备授权并自定义授权交互的场景。应用需创建本类实例并按需注册以下回调，将实例通过[setDevicePermissionDelegate](./arkts-apis-webview-WebviewController.md#setdevicepermissiondelegate)绑定到WebviewController。绑定后，ArkWeb会调用本类的回调完成设备权限配置查询、权限撤销通知、设备选择和设备列表更新通知。

> **说明：**
>
> - 本模块首批接口从API版本26.1.0开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> - 本Class首批接口从API版本26.1.0开始支持。
>
> - 本类的回调在UI线程同步执行，请在收到回调后立即响应，不要在回调中执行耗时操作（如网络请求、文件读写等阻塞UI线程的操作）。
>
> - 应用必须对每次查询调用reply或cancel之一、对每次选择请求调用select或cancel之一提交结果。若查询未及时响应，会影响ArkWeb启动流程；若对选择请求均不调用，网页侧的设备权限请求将一直挂起，可能导致页面冻结等异常行为。
>
> - 设备权限的持久化存储由应用负责，ArkWeb不存储设备权限，应用须自行保存用户的授权结果，并在绑定代理后通过onQueryDevicePermission返回完整配置；收到onDevicePermissionRevoke事件后须同步移除对应的授权记录。
>
> - 示例效果请以真机运行为准。

## 导入模块

```ts
import { webview } from '@kit.ArkWeb';
```

## onQueryDevicePermission

onQueryDevicePermission(query: Callback\<WebDevicePermissionQuery\>): void

ArkWeb需要获取完整设备权限配置时调用。使用callback异步回调。绑定代理后立即触发一次，应用须立即调用query的[reply](./arkts-apis-webview-WebDevicePermissionQuery.md#reply)或[cancel](./arkts-apis-webview-WebDevicePermissionQuery.md#cancel)之一结束本次查询，并通过reply返回完整配置；若延迟响应或未响应，会影响ArkWeb启动流程。本回调在UI线程同步执行，请在收到回调后立即响应，不要在回调中执行耗时操作。

设备权限的持久化存储由应用负责：ArkWeb不存储设备权限，应用须自行保存授权结果，并在本次回调中通过reply完整返回。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| query | Callback\<[WebDevicePermissionQuery](./arkts-apis-webview-WebDevicePermissionQuery.md)\> | 是 | 注册的回调函数，ArkWeb需要获取完整设备权限配置时通过该回调返回查询对象，应用须在回调中调用reply或cancel之一结束本次查询。 |

**示例：**

以下示例同时注册了本类的全部回调，完整演示设备权限代理的用法。

```ts
// xxx.ets
import { webview } from '@kit.ArkWeb';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController();
  delegate: webview.WebDevicePermissionDelegate = new webview.WebDevicePermissionDelegate();
  private request: webview.WebDevicePermissionRequest | null = null;
  @State showPicker: boolean = false;
  @State pickerTitle: string = '';
  @State pickerInfo: string = '';
  @State pickerDevices: Array<webview.WebDeviceIdentifier> = [];
  @State selectedDeviceKey: string = '';

  aboutToAppear(): void {
    // setDevicePermissionDelegate后立即触发，通过reply返回完整设备权限配置
    this.delegate.onQueryDevicePermission((query: webview.WebDevicePermissionQuery) => {
      try {
        query.reply([]);
        console.info('onQueryDevicePermission 已reply空配置');
      } catch (e) {
        query.cancel();
        console.error(`onQueryDevicePermission reply 失败已 cancel, code: ${(e as BusinessError).code}`);
      }
    });

    // 执行USBDevice对象的forget方法时触发
    this.delegate.onDevicePermissionRevoke((event: webview.WebDevicePermissionRevokeEvent) => {
      console.info(`onDevicePermissionRevoke: origin: ${event.origin}, incognito: ${event.incognito}, ` +
        `hardwareType: ${event.hardwareType}, deviceKey: ${event.device.deviceKey}`);
    });

    // 执行navigator.usb.requestDevice时触发：弹出设备选择弹框
    this.delegate.onDeviceSelect((request: webview.WebDevicePermissionRequest) => {
      if (this.request !== null) {
        this.request.cancel();
      }
      const info: webview.WebDevicePermissionRequestInfo = request.getRequestInfo();
      this.request = request;
      this.pickerTitle = `选择要授权给 ${info.origin} 的设备`;
      this.pickerInfo = `requestId: ${request.getRequestId()} | 隐私模式: ${info.incognito}`;
      this.pickerDevices = request.getDeviceList();
      this.selectedDeviceKey = '';
      this.showPicker = true;
      console.info(`onDeviceSelect: requestId: ${request.getRequestId()}, origin: ${info.origin}, ` +
        `devices: ${this.pickerDevices.length}`);
    });

    // 弹框打开期间设备插拔增量更新（仅 ADD/REMOVE）
    this.delegate.onDeviceListUpdate((event: webview.WebDeviceListUpdateEvent) => {
      if (this.request === null || this.request.getRequestId() !== event.requestId) {
        return;
      }
      if (event.action === webview.WebDeviceListUpdateAction.ADD) {
        const remain: Array<webview.WebDeviceIdentifier> = this.pickerDevices.slice();
        for (const added of event.devices) {
          if (!this.containsDevice(remain, added)) {
            remain.push(added);
          }
        }
        this.pickerDevices = remain;
      } else if (event.action === webview.WebDeviceListUpdateAction.REMOVE) {
        const remain: Array<webview.WebDeviceIdentifier> = [];
        for (const current of this.pickerDevices) {
          if (!this.containsDevice(event.devices, current)) {
            remain.push(current);
          }
        }
        this.pickerDevices = remain;
        if (this.selectedDeviceKey !== '' &&
          !this.containsKey(this.pickerDevices, this.selectedDeviceKey)) {
          this.selectedDeviceKey = '';
        }
      }
      console.info(`onDeviceListUpdate: requestId: ${event.requestId}, action: ${event.action}, ` +
        `devices: ${this.pickerDevices.length}`);
    });
  }

  build() {
    Stack() {
      Column({ space: 12 }) {
        Button('setDevicePermissionDelegate')
          .onClick(() => {
            try {
              this.controller.setDevicePermissionDelegate(this.delegate);
              console.info('setDevicePermissionDelegate 成功');
            } catch (error) {
              console.error(`失败 code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
            }
          })

        Web({ src: 'www.example.com', controller: this.controller })
      }

      if (this.showPicker) {
        Column()
          .width('100%')
          .height('100%')
          .backgroundColor('rgba(0, 0, 0, 0.4)')
          .onClick(() => {
            this.cancelPicker();
          })

        Column({ space: 12 }) {
          Text(this.pickerTitle)
            .fontSize(16)
            .fontWeight(FontWeight.Bold)
            .maxLines(1)
            .textOverflow({ overflow: TextOverflow.Ellipsis })

          Text(this.pickerInfo)
            .fontSize(12)
            .fontColor(Color.Gray)
            .maxLines(1)
            .textOverflow({ overflow: TextOverflow.Ellipsis })

          if (this.pickerDevices.length === 0) {
            Text('暂无可用设备，请插入设备')
              .fontSize(14)
              .fontColor(Color.Gray)
              .margin(16)
          }

          List({ space: 8 }) {
            ForEach(this.pickerDevices, (device: webview.WebDeviceIdentifier) => {
              ListItem() {
                Text(`${device.deviceName} (vendorId:${device.vendorId} productId:${device.productId})`)
                  .fontSize(14)
                  .padding(12)
                  .width('100%')
                  .backgroundColor(this.selectedDeviceKey === device.deviceKey ? '#007DFF' : '#F1F3F5')
                  .fontColor(this.selectedDeviceKey === device.deviceKey ? Color.White : Color.Black)
                  .borderRadius(6)
                  .onClick(() => {
                    this.selectedDeviceKey = device.deviceKey;
                  })
              }
            }, (device: webview.WebDeviceIdentifier) => device.deviceKey)
          }
          .layoutWeight(1)

          Row({ space: 8 }) {
            Button('选择')
              .layoutWeight(1)
              .enabled(this.selectedDeviceKey !== '')
              .opacity(this.selectedDeviceKey !== '' ? 1 : 0.5)
              .onClick(() => {
                this.confirmSelection();
              })

            Button('取消授权')
              .layoutWeight(1)
              .onClick(() => {
                this.cancelPicker();
              })
          }
        }
        .width('85%')
        .height('60%')
        .backgroundColor(Color.White)
        .borderRadius(16)
        .padding(16)
      }
    }
  }

  private confirmSelection(): void {
    const request: webview.WebDevicePermissionRequest | null = this.request;
    if (request === null) {
      return;
    }
    const device: webview.WebDeviceIdentifier | undefined =
      this.findDevice(this.selectedDeviceKey);
    if (device === undefined) {
      return;
    }
    try {
      request.select(device);
      console.info(`已 select 设备: ${device.deviceName}, deviceKey: ${device.deviceKey}`);
    } catch (error) {
      console.error(`select 失败 code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
    }
    this.closePicker();
  }

  private cancelPicker(): void {
    const request: webview.WebDevicePermissionRequest | null = this.request;
    if (request !== null) {
      try {
        request.cancel();
        console.info('已 cancel 授权请求');
      } catch (error) {
        console.error(`cancel 失败 code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
      }
    }
    this.closePicker();
  }

  private closePicker(): void {
    this.request = null;
    this.pickerDevices = [];
    this.selectedDeviceKey = '';
    this.showPicker = false;
  }

  private containsDevice(devices: Array<webview.WebDeviceIdentifier>,
    target: webview.WebDeviceIdentifier): boolean {
    return this.containsKey(devices, target.deviceKey);
  }

  private containsKey(devices: Array<webview.WebDeviceIdentifier>, deviceKey: string): boolean {
    for (const device of devices) {
      if (device.deviceKey === deviceKey) {
        return true;
      }
    }
    return false;
  }

  private findDevice(deviceKey: string): webview.WebDeviceIdentifier | undefined {
    for (const device of this.pickerDevices) {
      if (device.deviceKey === deviceKey) {
        return device;
      }
    }
    return undefined;
  }
}
```

## onDevicePermissionRevoke

onDevicePermissionRevoke(event: Callback\<WebDevicePermissionRevokeEvent\>): void

ArkWeb需要撤销设备权限时调用，例如网页执行USBDevice对象的forget方法时。使用callback异步回调。本回调需先通过[setDevicePermissionDelegate](./arkts-apis-webview-WebviewController.md#setdevicepermissiondelegate)将代理绑定到WebviewController后才会被触发。应用收到本事件后，须同步更新自身持久化的设备权限配置（移除对应的授权记录），否则后续onQueryDevicePermission返回的完整配置中仍会包含已撤销的权限。本回调在UI线程同步执行，请在收到回调后立即响应，不要在回调中执行耗时操作。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| event | Callback\<[WebDevicePermissionRevokeEvent](./arkts-apis-webview-i.md#webdevicepermissionrevokeevent)\> | 是 | 注册的回调函数，ArkWeb需要撤销设备权限时通过该回调返回事件对象。 |

**示例：**

请参考[onQueryDevicePermission](#onquerydevicepermission)的示例，其中包含本接口的注册与处理逻辑。

## onDeviceSelect

onDeviceSelect(request: Callback\<WebDevicePermissionRequest\>): void

ArkWeb需要用户选择设备时调用，例如网页执行navigator.usb.requestDevice时。使用callback异步回调。本回调需先通过[setDevicePermissionDelegate](./arkts-apis-webview-WebviewController.md#setdevicepermissiondelegate)将代理绑定到WebviewController后才会被触发。应用可通过request获取请求信息和设备列表，在用户选择后调用[select](./arkts-apis-webview-WebDevicePermissionRequest.md#select)授权设备，或调用[cancel](./arkts-apis-webview-WebDevicePermissionRequest.md#cancel)取消本次请求。调用select授权设备后，应用须自行保存该授权结果，以便后续onQueryDevicePermission通过reply返回的完整配置包含该授权。在调用select或cancel之前，设备上下线导致的设备列表变化将通过onDeviceListUpdate回调通知，应用可根据requestId匹配本次请求并更新设备列表。本回调在UI线程同步执行，请在收到回调后立即响应，不要在回调中执行耗时操作，select或cancel可在用户完成选择后再调用。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| request | Callback\<[WebDevicePermissionRequest](./arkts-apis-webview-WebDevicePermissionRequest.md)\> | 是 | 注册的回调函数，ArkWeb需要用户选择设备时通过该回调返回请求对象。 |

**示例：**

请参考[onQueryDevicePermission](#onquerydevicepermission)的示例，其中包含本接口的注册与处理逻辑。

## onDeviceListUpdate

onDeviceListUpdate(event: Callback\<WebDeviceListUpdateEvent\>): void

ArkWeb需要通知设备列表更新时调用。本回调需先通过[setDevicePermissionDelegate](./arkts-apis-webview-WebviewController.md#setdevicepermissiondelegate)将代理绑定到WebviewController后才会被触发。设备选择弹框展示期间，设备上下线导致设备列表变化后触发，应用可根据requestId匹配对应的设备选择请求并更新设备列表。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| event | Callback\<[WebDeviceListUpdateEvent](./arkts-apis-webview-i.md#webdevicelistupdateevent)\> | 是 | 注册的回调函数，设备选择弹框展示期间设备列表变化时通过该回调返回事件对象。 |

**示例：**

请参考[onQueryDevicePermission](#onquerydevicepermission)的示例，其中包含本接口的注册与处理逻辑。
