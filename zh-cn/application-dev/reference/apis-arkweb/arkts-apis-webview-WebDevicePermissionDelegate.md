# Class (WebDevicePermissionDelegate)
<!--Kit: ArkWeb-->
<!--Subsystem: Web-->
<!--Owner: @zhang-yinglie-->
<!--Designer: @handyohos-->
<!--Tester: @ghiker-->
<!--Adviser: @HelloShuo-->

## onQueryDevicePermission

onQueryDevicePermission(query: Callback<WebDevicePermissionQuery>):void

ArkWeb需要获取完整设备权限配置时调用。

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名    | 类型    | 必填  | 说明                                     |
| ------ | ------- | ---- | ---------------------------------------- |
| query | Callback<WebDevicePermissionQuery>  | 是   | 本次查询的设备权限配置。 |

**示例：**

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

ArkWeb需要撤销设备权限时调用。

onDevicePermissionRevoke(event: Callback<WebDevicePermissionRevokeEvent>): void

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名    | 类型    | 必填  | 说明                                     |
| ------ | ------- | ---- | ---------------------------------------- |
| event | Callback<WebDevicePermissionRevokeEvent>  | 是   | 本次权限撤销事件。 |

**示例：**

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

## onDeviceSelect

ArkWeb请求应用让用户选择设备时调用。

onDeviceSelect(request: Callback<WebDevicePermissionRequest>): void

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名    | 类型    | 必填  | 说明                                     |
| ------ | ------- | ---- | ---------------------------------------- |
| request | Callback<WebDevicePermissionRequest>  | 是   | 本次设备选择请求。 |

**示例：**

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

## onDeviceListUpdate

ArkWeb需要通知设备列表更新时调用。

onDeviceListUpdate(request: Callback<WebDevicePermissionRequst>): void

**起始版本：** 26.1.0

**系统能力：** SystemCapability.Web.Webview.Core

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名    | 类型    | 必填  | 说明                                     |
| ------ | ------- | ---- | ---------------------------------------- |
| event | Callback<WebDeviceListUpdateEvent>  | 是   | 本次设备选择请求。 |

**示例：**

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


