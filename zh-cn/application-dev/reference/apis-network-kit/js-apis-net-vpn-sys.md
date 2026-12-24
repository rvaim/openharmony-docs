# @ohos.net.vpn (VPN 管理)（系统接口）

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->

VPN管理模块，支持VPN的启动和停止功能。

本模块是操作系统提供的内置VPN功能，允许用户通过系统的网络设置进行VPN连接，通常提供的功能较少，而且有比较严格的限制。

> **说明：**
>
> 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> 本模块为系统接口。

## 导入模块

```js
import { vpn } from '@kit.NetworkKit';
```

## vpn.createVpnConnection

createVpnConnection(context: AbilityContext): VpnConnection

创建一个 VPN 连接对象。

**系统接口**：此接口为系统接口。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名  | 类型                                                                             | 必填 | 说明         |
| ------- | -------------------------------------------------------------------------------- | ---- | ------------ |
| context | [AbilityContext](../apis-ability-kit/js-apis-inner-application-uiAbilityContext.md) | 是   | 指定 context。 |

**返回值：**

| 类型                            | 说明                    |
| :------------------------------ | :---------------------- |
| [VpnConnection](#vpnconnection) | 返回一个 VPN 连接对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息         |
| --------- | ---------------- |
| 202       | Non-system applications use system APIs.         |
| 401       | Parameter error.                                 |

**示例：**

> **说明：** 
>
>在本文档的示例中，通过this.context来获取UIAbilityContext，其中this代表继承自UIAbility的UIAbility实例。如需在页面中使用UIAbilityContext提供的能力，请参见[获取UIAbility的上下文信息](../../application-models/uiability-usage.md#获取uiability的上下文信息)。

Stage 模型示例：

```ts
import { vpn } from '@kit.NetworkKit';
import { common } from '@kit.AbilityKit';

@Entry
@Component
struct Index {
  private context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
  private VpnConnection: vpn.VpnConnection = vpn.createVpnConnection(this.context);
  functionTest(): void {
    console.info("vpn createVpnConnection: " + JSON.stringify(this.VpnConnection));
  }
  build() {  }
}
```

## VpnConnection

VPN连接对象。在调用VpnConnection的方法前，需要先通过[vpn.createVpnConnection()](#vpncreatevpnconnection)创建VPN连接对象。

### setUp

setUp(config: VpnConfig, callback: AsyncCallback\<number\>): void

使用config创建一个VPN网络。使用callback异步回调。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名   | 类型                    | 必填 | 说明                                                                                               |
| -------- | ----------------------- | ---- | -------------------------------------------------------------------------------------------------- |
| config   | [VpnConfig](#vpnconfig) | 是   | 指定 VPN 网络的配置信息。                                                                          |
| callback | AsyncCallback\<number\> | 是   | 回调函数。当成功启动VPN网络时，返回虚拟网卡的文件描述符fd，error为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                         |
| --------- | ------------------------------------------------ |
| 201       | Permission denied.                               |
| 202       | Non-system applications use system APIs.         |
| 401       | Parameter error.                                 |
| 2200001   | Invalid parameter value.                         |
| 2200002   | Operation failed. Cannot connect to service.     |
| 2200003   | System internal error.                           |
| 2203001   | VPN creation denied. Check the user type.        |
| 2203002   | VPN already exists.                              |

**示例：**

> **说明：** 
>
>在本文档的示例中，通过this.context来获取UIAbilityContext，其中this代表继承自UIAbility的UIAbility实例。如需在页面中使用UIAbilityContext提供的能力，请参见[获取UIAbility的上下文信息](../../application-models/uiability-usage.md#获取uiability的上下文信息)。

```ts
import { vpn } from '@kit.NetworkKit';
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  private context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
  private VpnConnection: vpn.VpnConnection = vpn.createVpnConnection(this.context);
  SetUp(): void {
    let config: vpn.VpnConfig = {
      addresses: [{
        address: {
          address: "10.0.0.5",
          family: 1
        },
        prefixLength: 24
      }],
      mtu: 1400,
      dnsAddresses: ["114.114.114.114"]
    }
    this.VpnConnection.setUp(config, (error: BusinessError, data: number) => {
      if (error) {
        console.error(JSON.stringify(error));
        return;
      };
      console.info("tunfd: " + JSON.stringify(data));
    });
  }
  build() { }
}
```

### setUp

setUp(config: VpnConfig): Promise\<number\>

使用config创建一个VPN网络。使用Promise异步回调。

> **注意**：
>
> 同一用户同一时刻仅允许存在一个VPN连接，若已存在VPN连接将返回错误码2203002。VPN网络会持续保持，需调用destroy销毁。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名 | 类型                    | 必填 | 说明                      |
| ------ | ----------------------- | ---- | ------------------------- |
| config | [VpnConfig](#vpnconfig) | 是   | 指定 VPN 网络的配置信息。 |

**返回值：**

| 类型              | 说明                                                           |
| ----------------- | -------------------------------------------------------------- |
| Promise\<number\> | Promise对象，返回指定虚拟网卡的文件描述符 fd。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                         |
| --------- | ------------------------------------------------ |
| 201       | Permission denied.                               |
| 202       | Non-system applications use system APIs.         |
| 401       | Parameter error.                                 |
| 2200001   | Invalid parameter value.                         |
| 2200002   | Operation failed. Cannot connect to service.     |
| 2200003   | System internal error.                           |
| 2203001   | VPN creation denied. Check the user type.        |
| 2203002   | VPN already exists.                              |

**示例：**

> **说明：** 
>
>在本文档的示例中，通过this.context来获取UIAbilityContext，其中this代表继承自UIAbility的UIAbility实例。如需在页面中使用UIAbilityContext提供的能力，请参见[获取UIAbility的上下文信息](../../application-models/uiability-usage.md#获取uiability的上下文信息)。

```ts
import { vpn } from '@kit.NetworkKit';
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  private context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
  private VpnConnection: vpn.VpnConnection = vpn.createVpnConnection(this.context);
  SetUp(): void {
    let config: vpn.VpnConfig = {
      addresses: [{
        address: {
          address: "10.0.0.5",
          family: 1
        },
        prefixLength: 24
      }],
      mtu: 1400,
      dnsAddresses: ["114.114.114.114"]
    }
    this.VpnConnection.setUp(config).then((data: number) => {
      console.info("setUp success, tunfd: " + JSON.stringify(data));
    }).catch((err: BusinessError) => {
      console.error("setUp fail" + JSON.stringify(err));
    });
  }
  build() { }
}
```

### protect

protect(socketFd: number, callback: AsyncCallback\<void\>): void

保护指定套接字，使该套接字的数据流量绕过VPN网络，直接经物理网络收发数据。使用callback方式作为异步方法。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名   | 类型                  | 必填 | 说明                                                                                      |
| -------- | --------------------- | ---- | ----------------------------------------------------------------------------------------- |
| socketFd | number                | 是   | 指定保护的 socketfd，该文件描述符通过[getSocketFd()](js-apis-socket.md#getsocketfd10)获取。 |
| callback | AsyncCallback\<void\> | 是   | 回调函数。成功时，error 为 undefined，失败返回错误码错误信息。                            |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 201       | Permission denied.                           |
| 202       | Non-system applications use system APIs.     |
| 401       | Parameter error.                             |
| 2200001   | Invalid parameter value.                     |
| 2200002   | Operation failed. Cannot connect to service. |
| 2200003   | System internal error.                       |
| 2203004   | Invalid socket file descriptor.              |

**示例：**

> **说明：** 
>
>在本文档的示例中，通过this.context来获取UIAbilityContext，其中this代表继承自UIAbility的UIAbility实例。如需在页面中使用UIAbilityContext提供的能力，请参见[获取UIAbility的上下文信息](../../application-models/uiability-usage.md#获取uiability的上下文信息)。

```ts
import { socket, vpn } from '@kit.NetworkKit';
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  private context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
  private VpnConnection: vpn.VpnConnection = vpn.createVpnConnection(this.context);

  Protect(): void {
    let tcp: socket.TCPSocket = socket.constructTCPSocketInstance();
    let ipAddress: socket.NetAddress = {
      address: "0.0.0.0"
    }
    tcp.bind(ipAddress);
    let netAddress: socket.NetAddress = {
      address: "192.168.1.11",
      port: 8888
    }
    let addressConnect: socket.TCPConnectOptions = {
      address: netAddress,
      timeout: 6000
    }
    tcp.connect(addressConnect);
    tcp.getSocketFd().then((tunnelFd: number) => {
      console.info("tunnelFd: " + tunnelFd);
      this.VpnConnection.protect(tunnelFd, (error: BusinessError) => {
        console.error(JSON.stringify(error));
      });
    });
  }
  build() { }
}
```

### protect

protect(socketFd: number): Promise\<void\>

保护指定套接字，使该套接字的数据流量绕过VPN网络，直接经物理网络收发数据。使用Promise方式作为异步方法。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名   | 类型   | 必填 | 说明                                                                                        |
| -------- | ------ | ---- | ------------------------------------------------------------------------------------------- |
| socketFd | number | 是   | 指定保护的 socketfd，该文件描述符通过[getSocketFd()](js-apis-socket.md#getsocketfd10-1)获取。 |

**返回值：**

| 类型            | 说明                                                  |
| --------------- | ----------------------------------------------------- |
| Promise\<void\> | Promise对象，无返回结果。失败返回错误码错误信息。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 201       | Permission denied.                           |
| 202       | Non-system applications use system APIs.     |
| 401       | Parameter error.                             |
| 2200001   | Invalid parameter value.                     |
| 2200002   | Operation failed. Cannot connect to service. |
| 2200003   | System internal error.                       |
| 2203004   | Invalid socket file descriptor.              |

**示例：**

> **说明：** 
>
>在本文档的示例中，通过this.context来获取UIAbilityContext，其中this代表继承自UIAbility的UIAbility实例。如需在页面中使用UIAbilityContext提供的能力，请参见[获取UIAbility的上下文信息](../../application-models/uiability-usage.md#获取uiability的上下文信息)。

```ts
import { socket, vpn } from '@kit.NetworkKit';
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  private context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
  private VpnConnection: vpn.VpnConnection = vpn.createVpnConnection(this.context);

  Protect(): void {
    let tcp: socket.TCPSocket = socket.constructTCPSocketInstance();
    let ipAddress: socket.NetAddress = {
      address: "0.0.0.0"
    }
    tcp.bind(ipAddress);
    let netAddress: socket.NetAddress = {
      address: "192.168.1.11",
      port: 8888
    }
    let addressConnect: socket.TCPConnectOptions = {
      address: netAddress,
      timeout: 6000
    }
    tcp.connect(addressConnect);
    tcp.getSocketFd().then((tunnelFd: number) => {
      console.info("tunnelFd: " + tunnelFd);
      this.VpnConnection.protect(tunnelFd).then(() => {
        console.info("protect success.");
      }).catch((err: BusinessError) => {
        console.error("protect fail" + JSON.stringify(err));
      });
    });
  }
  build() { }
}
```

### destroy

destroy(callback: AsyncCallback\<void\>): void

销毁启动的VPN网络。使用callback异步回调。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名   | 类型                  | 必填 | 说明                                                           |
| -------- | --------------------- | ---- | -------------------------------------------------------------- |
| callback | AsyncCallback\<void\> | 是   | 回调函数。成功时，error 为 undefined，失败返回错误码错误信息。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 201       | Permission denied.                           |
| 202       | Non-system applications use system APIs.     |
| 401       | Parameter error.                             |
| 2200002   | Operation failed. Cannot connect to service. |
| 2200003   | System internal error.                       |

**示例：**

> **说明：** 
>
>在本文档的示例中，通过this.context来获取UIAbilityContext，其中this代表继承自UIAbility的UIAbility实例。如需在页面中使用UIAbilityContext提供的能力，请参见[获取UIAbility的上下文信息](../../application-models/uiability-usage.md#获取uiability的上下文信息)。

```ts
import { vpn } from '@kit.NetworkKit';
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  private context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
  private VpnConnection: vpn.VpnConnection = vpn.createVpnConnection(this.context);
  Destroy(): void {
    this.VpnConnection.destroy((error: BusinessError) => {
      console.error(JSON.stringify(error));
    });
  }
  build() { }
}
```

### destroy

destroy(): Promise\<void\>

销毁启动的VPN网络。使用Promise异步回调。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**返回值：**

| 类型            | 说明                                                  |
| --------------- | ----------------------------------------------------- |
| Promise\<void\> | Promise对象，无返回结果。失败返回错误码错误信息。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| --------- | -------------------------------------------- |
| 201       | Permission denied.                           |
| 202       | Non-system applications use system APIs.     |
| 401       | Parameter error.                                 |
| 2200002   | Operation failed. Cannot connect to service. |
| 2200003   | System internal error.                       |

**示例：**

> **说明：** 
>
>在本文档的示例中，通过this.context来获取UIAbilityContext，其中this代表继承自UIAbility的UIAbility实例。如需在页面中使用UIAbilityContext提供的能力，请参见[获取UIAbility的上下文信息](../../application-models/uiability-usage.md#获取uiability的上下文信息)。

```ts
import { vpn } from '@kit.NetworkKit';
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  private context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
  private VpnConnection: vpn.VpnConnection = vpn.createVpnConnection(this.context);
  Destroy(): void {
    this.VpnConnection.destroy().then(() => {
      console.info("destroy success.");
    }).catch((err: BusinessError) => {
      console.error("destroy fail" + JSON.stringify(err));
    });
  }
  build() { }
}
```

## VpnConfig

VPN配置参数。

**系统接口**：此接口为系统接口。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

| 名称                | 类型                                                           | 只读 |可选| 说明                                |
| ------------------- | -------------------------------------------------------------- | ---- | ---|----------------------------------- |
| vpnId<sup>20+</sup>           | string | 否   |是| VPN唯一标识。不设置该参数时默认为空。            |
| addresses           | Array\<[LinkAddress](js-apis-net-connection.md#linkaddress)\> | 否   |否| VPN虚拟网卡的 IP 地址。            |
| routes              | Array\<[RouteInfo](js-apis-net-connection.md#routeinfo)\>     | 否   |是 | VPN虚拟网卡的路由信息。不设置该参数时默认为空。            |
| dnsAddresses        | Array\<string\>                                                | 否   |是 | DNS服务器地址信息。不设置该参数时默认为空。                |
| searchDomains       | Array\<string\>                                                | 否   | 是| DNS 的搜索域列表。不设置该参数时默认为空。                  |
| mtu                 | number                                                         | 否   |是 |最大传输单元MTU值(单位：字节)。不设置该参数时使用系统默认MTU值。     |
| isIPv4Accepted      | boolean                                                        | 否   | 是| 是否支持IPv4。true表示支持IPv4，false表示不支持IPv4。默认值为true。      |
| isIPv6Accepted      | boolean                                                        | 否   |是 |是否支持IPv6。true表示支持IPv6，false表示不支持IPv6。默认值为false。     |
| isLegacy            | boolean                                                        | 否   |是 |是否支持内置VPN。true表示支持内置VPN，false表示不支持内置VPN。默认值为false。   |
| isBlocking          | boolean                                                        | 否   |是 |是否阻塞模式。true表示是阻塞模式，false表示不是阻塞模式。默认值为false。       |
| trustedApplications | Array\<string\>                                                | 否   |是 | string类型表示的包名可以接入VPN网络。不设置该参数时默认为空。  |
| blockedApplications | Array\<string\>                                                | 否   |是 | string类型表示的包名不能接入VPN网络。不设置该参数时默认为空。  |

## vpn.on('connect')<sup>12+</sup>

on(type: 'connect', callback: Callback\<VpnConnectState\>): void

订阅VPN连接状态变化事件。使用callback异步回调。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名   | 类型                        | 必填 | 说明                                                         |
| -------- | --------------------------- | ---- | ------------------------------------------------------------ |
| type     | string                      | 是   | 事件类型，固定为'connect'，表示VPN连接状态变化事件。          |
| callback | Callback\<[VpnConnectState](#vpnconnectstate12)\> | 是   | 回调函数。返回VPN连接状态。                                   |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| -------- | -------------------------------------------- |
| 201      | Permission denied.                           |
| 202      | Non-system applications use system APIs.     |
| 401      | Parameter error.                             |
| 2200001  | Invalid parameter value.                     |
| 2200002  | Operation failed. Cannot connect to service. |
| 2200003  | System internal error.                       |

**示例：**

```ts
import { vpn } from '@kit.NetworkKit';

let connectCallback = (state: Object) => {
  console.info("vpn connect state: " + JSON.stringify(state));
};
vpn.on('connect', connectCallback);
```

## vpn.on('connectMulti')<sup>20+</sup>

on(type: 'connectMulti', callback: Callback\<MultiVpnConnectState\>): void

订阅多VPN连接状态变化事件。使用callback异步回调。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名   | 类型                             | 必填 | 说明                                                         |
| -------- | -------------------------------- | ---- | ------------------------------------------------------------ |
| type     | string                           | 是   | 事件类型，固定为'connectMulti'，表示多VPN连接状态变化事件。  |
| callback | Callback\<[MultiVpnConnectState](#multivpnconnectstate20)\> | 是   | 回调函数。返回多VPN连接状态。                                 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                 |
| -------- | ---------------------------------------- |
| 201      | Permission denied.                       |
| 202      | Non-system applications use system APIs. |
| 19900001 | Invalid parameter value.                 |
| 19900002 | System internal error.                   |

**示例：**

```ts
import { vpn } from '@kit.NetworkKit';

let connectMultiCallback = (state: Object) => {
  console.info("vpn connect multi state: " + JSON.stringify(state));
};
vpn.on('connectMulti', connectMultiCallback);
```

## vpn.off('connect')<sup>12+</sup>

off(type: 'connect', callback?: Callback\<VpnConnectState\>): void

取消订阅VPN连接状态变化事件。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名   | 类型                        | 必填 | 说明                                                                 |
| -------- | --------------------------- | ---- | -------------------------------------------------------------------- |
| type     | string                      | 是   | 事件类型，固定为'connect'，表示VPN连接状态变化事件。                  |
| callback | Callback\<[VpnConnectState](#vpnconnectstate12)\> | 否   | 回调函数。不传入该参数时，取消订阅该事件类型的所有回调函数。          |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| -------- | -------------------------------------------- |
| 201      | Permission denied.                           |
| 202      | Non-system applications use system APIs.     |
| 401      | Parameter error.                             |
| 2200001  | Invalid parameter value.                     |
| 2200002  | Operation failed. Cannot connect to service. |
| 2200003  | System internal error.                       |

**示例：**

```ts
import { vpn } from '@kit.NetworkKit';

let connectCallback = (state: Object) => {
  console.info("vpn connect state: " + JSON.stringify(state));
};
vpn.on('connect', connectCallback);
vpn.off('connect', connectCallback);
```

## vpn.off('connectMulti')<sup>20+</sup>

off(type: 'connectMulti', callback?: Callback\<MultiVpnConnectState\>): void

取消订阅多VPN连接状态变化事件。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名   | 类型                             | 必填 | 说明                                                                 |
| -------- | -------------------------------- | ---- | -------------------------------------------------------------------- |
| type     | string                           | 是   | 事件类型，固定为'connectMulti'，表示多VPN连接状态变化事件。          |
| callback | Callback\<[MultiVpnConnectState](#multivpnconnectstate20)\> | 否   | 回调函数。不传入该参数时，取消订阅该事件类型的所有回调函数。          |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                 |
| -------- | ---------------------------------------- |
| 201      | Permission denied.                       |
| 202      | Non-system applications use system APIs. |
| 19900001 | Invalid parameter value.                 |
| 19900002 | System internal error.                   |

**示例：**

```ts
import { vpn } from '@kit.NetworkKit';

let connectMultiCallback = (state: Object) => {
  console.info("vpn connect multi state: " + JSON.stringify(state));
};
vpn.on('connectMulti', connectMultiCallback);
vpn.off('connectMulti', connectMultiCallback);
```

## vpn.addSysVpnConfig<sup>12+</sup>

addSysVpnConfig(config: SysVpnConfig): Promise\<void\>

添加系统VPN网络配置。使用Promise异步回调。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名 | 类型                          | 必填 | 说明                     |
| ------ | ----------------------------- | ---- | ------------------------ |
| config | [SysVpnConfig](#sysvpnconfig12) | 是   | 系统VPN网络配置信息。    |

**返回值：**

| 类型           | 说明                        |
| -------------- | --------------------------- |
| Promise\<void\> | Promise对象，无返回结果。   |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| -------- | -------------------------------------------- |
| 201      | Permission denied.                           |
| 202      | Non-system applications use system APIs.     |
| 401      | Parameter error.                             |
| 2200001  | Invalid parameter value.                     |
| 2200002  | Operation failed. Cannot connect to service. |
| 2200003  | System internal error.                       |

**示例：**

```ts
import { vpn } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let config: vpn.SysVpnConfig = {
  vpnName: "test_vpn",
  vpnType: vpn.SysVpnType.IKEV2_IPSEC_PSK,
  userName: "test_user",
  password: "test_password",
  saveLogin: false
};
vpn.addSysVpnConfig(config).then(() => {
  console.info("addSysVpnConfig success");
}).catch((error: BusinessError) => {
  console.error(`Failed to addSysVpnConfig. Code:${error.code}, message:${error.message}`);
});
```

## vpn.deleteSysVpnConfig<sup>12+</sup>

deleteSysVpnConfig(vpnId: string): Promise\<void\>

删除指定vpnId的系统VPN网络配置。使用Promise异步回调。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名 | 类型   | 必填 | 说明                        |
| ------ | ------ | ---- | --------------------------- |
| vpnId  | string | 是   | 系统VPN网络配置的uuid。     |

**返回值：**

| 类型           | 说明                        |
| -------------- | --------------------------- |
| Promise\<void\> | Promise对象，无返回结果。   |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| -------- | -------------------------------------------- |
| 201      | Permission denied.                           |
| 202      | Non-system applications use system APIs.     |
| 401      | Parameter error.                             |
| 2200001  | Invalid parameter value.                     |
| 2200002  | Operation failed. Cannot connect to service. |
| 2200003  | System internal error.                       |

**示例：**

```ts
import { vpn } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let vpnId: string = "test_vpn_id";
vpn.deleteSysVpnConfig(vpnId).then(() => {
  console.info("deleteSysVpnConfig success");
}).catch((error: BusinessError) => {
  console.error(`Failed to deleteSysVpnConfig. Code:${error.code}, message:${error.message}`);
});
```

## vpn.getSysVpnConfigList<sup>12+</sup>

getSysVpnConfigList(): Promise\<Array\<SysVpnConfig\>\>

获取所有系统VPN网络配置。使用Promise异步回调。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**返回值：**

| 类型                          | 说明                                  |
| ----------------------------- | ------------------------------------- |
| Promise\<Array\<SysVpnConfig\>\> | Promise对象，返回所有系统VPN网络配置列表。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| -------- | -------------------------------------------- |
| 201      | Permission denied.                           |
| 202      | Non-system applications use system APIs.     |
| 2200002  | Operation failed. Cannot connect to service. |
| 2200003  | System internal error.                       |

**示例：**

```ts
import { vpn } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

vpn.getSysVpnConfigList().then((configList: Array<vpn.SysVpnConfig>) => {
  console.info("getSysVpnConfigList success: " + JSON.stringify(configList));
}).catch((error: BusinessError) => {
  console.error(`Failed to getSysVpnConfigList. Code:${error.code}, message:${error.message}`);
});
```

## vpn.getSysVpnConfig<sup>12+</sup>

getSysVpnConfig(vpnId: string): Promise\<SysVpnConfig\>

获取指定vpnId的系统VPN网络配置。使用Promise异步回调。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名 | 类型   | 必填 | 说明                        |
| ------ | ------ | ---- | --------------------------- |
| vpnId  | string | 是   | 系统VPN网络配置的uuid。     |

**返回值：**

| 类型                        | 说明                                |
| --------------------------- | ----------------------------------- |
| Promise\<SysVpnConfig\>     | Promise对象，返回系统VPN网络配置。  |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| -------- | -------------------------------------------- |
| 201      | Permission denied.                           |
| 202      | Non-system applications use system APIs.     |
| 401      | Parameter error.                             |
| 2200001  | Invalid parameter value.                     |
| 2200002  | Operation failed. Cannot connect to service. |
| 2200003  | System internal error.                       |

**示例：**

```ts
import { vpn } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

let vpnId: string = "test_vpn_id";
vpn.getSysVpnConfig(vpnId).then((config: vpn.SysVpnConfig) => {
  console.info("getSysVpnConfig success: " + JSON.stringify(config));
}).catch((error: BusinessError) => {
  console.error(`Failed to getSysVpnConfig. Code:${error.code}, message:${error.message}`);
});
```

## vpn.getConnectedSysVpnConfig<sup>12+</sup>

getConnectedSysVpnConfig(): Promise\<SysVpnConfig\>

获取当前已连接的系统VPN网络配置。使用Promise异步回调。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**返回值：**

| 类型                    | 说明                                            |
| ----------------------- | ----------------------------------------------- |
| Promise\<SysVpnConfig\> | Promise对象，返回当前已连接的系统VPN网络配置。  |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                     |
| -------- | -------------------------------------------- |
| 201      | Permission denied.                           |
| 202      | Non-system applications use system APIs.     |
| 2200002  | Operation failed. Cannot connect to service. |
| 2200003  | System internal error.                       |

**示例：**

```ts
import { vpn } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

vpn.getConnectedSysVpnConfig().then((config: vpn.SysVpnConfig) => {
  console.info("getConnectedSysVpnConfig success: " + JSON.stringify(config));
}).catch((error: BusinessError) => {
  console.error(`Failed to getConnectedSysVpnConfig. Code:${error.code}, message:${error.message}`);
});
```

## vpn.getConnectedVpnAppInfo<sup>20+</sup>

getConnectedVpnAppInfo(): Promise\<Array\<string\>\>

获取当前已连接的VPN应用信息。使用Promise异步回调。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.MANAGE_VPN

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**返回值：**

| 类型                     | 说明                                    |
| ------------------------ | --------------------------------------- |
| Promise\<Array\<string\>\> | Promise对象，返回已连接的VPN应用信息列表。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                 |
| -------- | ---------------------------------------- |
| 201      | Permission denied.                       |
| 202      | Non-system applications use system APIs. |
| 19900001 | Invalid parameter value.                 |
| 19900002 | System internal error.                   |

**示例：**

```ts
import { vpn } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

vpn.getConnectedVpnAppInfo().then((appInfo: Array<string>) => {
  console.info("getConnectedVpnAppInfo success: " + JSON.stringify(appInfo));
}).catch((error: BusinessError) => {
  console.error(`Failed to getConnectedVpnAppInfo. Code:${error.code}, message:${error.message}`);
});
```

## SysVpnConfig<sup>12+</sup>

系统VPN网络配置。继承自[VpnConfig](#vpnconfig)。

**系统接口**：此接口为系统接口。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

| 名称                            | 类型                                                        | 只读 | 可选 | 说明                                                         |
| ------------------------------- | ----------------------------------------------------------- | ---- | ---- | ------------------------------------------------------------ |
| vpnId                           | string                                                      | 否   | 是   | VPN唯一标识（uuid）。                                        |
| vpnName                         | string                                                      | 否   | 是   | VPN名称。                                                    |
| vpnType                         | [SysVpnType](#sysvpntype12)                                  | 否   | 是   | VPN类型。                                                    |
| userName                        | string                                                      | 否   | 是   | VPN用户名。                                                  |
| password                        | string                                                      | 否   | 是   | VPN密码。                                                    |
| saveLogin                       | boolean                                                     | 否   | 是   | 是否保存用户名和密码。true表示保存，false表示不保存。默认值为false。 |
| userId                          | number                                                      | 否   | 是   | 系统用户ID。                                                 |
| forwardingRoutes                | string                                                      | 否   | 是   | VPN的转发路由。                                              |
| remoteAddresses<sup>20+</sup>   | Array\<string\>                                             | 否   | 是   | 远端服务器地址列表。                                         |
| localAddresses | Array\<[LinkAddress](js-apis-net-connection.md#linkaddress)\> | 否   | 是   | VPN接口的本地地址列表。<br>**起始版本：** 26.0.0 |
| pkcs12Password<sup>20+</sup>    | string                                                      | 否   | 是   | IPsec VPN的p12证书密码。                                     |
| pkcs12FileData<sup>20+</sup>    | Uint8Array                                                  | 否   | 是   | IPsec VPN的p12证书数据。                                     |

## OpenVpnConfig<sup>12+</sup>

OpenVPN网络配置。继承自[SysVpnConfig](#sysvpnconfig12)。

**系统接口**：此接口为系统接口。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

| 名称        | 类型   | 只读 | 可选 | 说明                       |
| ----------- | ------ | ---- | ---- | -------------------------- |
| ovpnPort    | string | 否   | 是   | OpenVPN端口。              |
| ovpnProtocol | number | 否   | 是   | OpenVPN协议。              |
| ovpnConfig  | string | 否   | 是   | OpenVPN配置。              |
| ovpnAuthType | number | 否   | 是   | OpenVPN认证类型。          |
| askpass     | string | 否   | 是   | OpenVPN询问密码。          |
| ovpnConfigFilePath | string | 否 | 是 | OpenVPN配置文件路径。      |
| ovpnCaCertFilePath | string | 否 | 是 | OpenVPN CA证书文件路径。   |
| ovpnUserCertFilePath | string | 否 | 是 | OpenVPN用户证书文件路径。 |
| ovpnPrivateKeyFilePath | string | 否 | 是 | OpenVPN私钥文件路径。    |

## IpsecVpnConfig<sup>12+</sup>

IPsec VPN网络配置。继承自[SysVpnConfig](#sysvpnconfig12)。

**系统接口**：此接口为系统接口。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

| 名称                             | 类型   | 只读 | 可选 | 说明                          |
| -------------------------------- | ------ | ---- | ---- | ----------------------------- |
| ipsecPreSharedKey                | string | 否   | 是   | IPsec预共享密钥。             |
| ipsecIdentifier                  | string | 否   | 是   | IPsec标识。                   |
| swanctlConfig                    | string | 否   | 是   | swanctl配置。                 |
| strongSwanConfig                 | string | 否   | 是   | strongSwan配置。              |
| ipsecCaCertConfig                | string | 否   | 是   | CA证书配置。                  |
| ipsecPrivateUserCertConfig       | string | 否   | 是   | 用户私钥证书配置。            |
| ipsecPublicUserCertConfig        | string | 否   | 是   | 用户公钥证书配置。            |
| ipsecPrivateServerCertConfig     | string | 否   | 是   | 服务端私钥证书配置。          |
| ipsecPublicServerCertConfig      | string | 否   | 是   | 服务端公钥证书配置。          |
| ipsecCaCertFilePath              | string | 否   | 是   | CA证书文件路径。              |
| ipsecPrivateUserCertFilePath     | string | 否   | 是   | 用户私钥证书文件路径。        |
| ipsecPublicUserCertFilePath      | string | 否   | 是   | 用户公钥证书文件路径。        |
| ipsecPrivateServerCertFilePath   | string | 否   | 是   | 服务端私钥证书文件路径。      |
| ipsecPublicServerCertFilePath    | string | 否   | 是   | 服务端公钥证书文件路径。      |

## L2tpVpnConfig<sup>12+</sup>

L2TP VPN网络配置。继承自[SysVpnConfig](#sysvpnconfig12)。

**系统接口**：此接口为系统接口。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

| 名称                             | 类型   | 只读 | 可选 | 说明                          |
| -------------------------------- | ------ | ---- | ---- | ----------------------------- |
| ipsecPreSharedKey                | string | 否   | 是   | IPsec预共享密钥。             |
| ipsecIdentifier                  | string | 否   | 是   | IPsec标识。                   |
| strongSwanConfig                 | string | 否   | 是   | strongSwan配置。              |
| ipsecCaCertConfig                | string | 否   | 是   | CA证书配置。                  |
| ipsecPrivateUserCertConfig       | string | 否   | 是   | 用户私钥证书配置。            |
| ipsecPublicUserCertConfig        | string | 否   | 是   | 用户公钥证书配置。            |
| ipsecPrivateServerCertConfig     | string | 否   | 是   | 服务端私钥证书配置。          |
| ipsecPublicServerCertConfig      | string | 否   | 是   | 服务端公钥证书配置。          |
| ipsecCaCertFilePath              | string | 否   | 是   | CA证书文件路径。              |
| ipsecPrivateUserCertFilePath     | string | 否   | 是   | 用户私钥证书文件路径。        |
| ipsecPublicUserCertFilePath      | string | 否   | 是   | 用户公钥证书文件路径。        |
| ipsecPrivateServerCertFilePath   | string | 否   | 是   | 服务端私钥证书文件路径。      |
| ipsecPublicServerCertFilePath    | string | 否   | 是   | 服务端公钥证书文件路径。      |
| ipsecConfig                      | string | 否   | 是   | IPsec配置。                   |
| ipsecSecrets                     | string | 否   | 是   | IPsec密钥。                   |
| optionsL2tpdClient               | string | 否   | 是   | L2TP客户端选项。              |
| xl2tpdConfig                     | string | 否   | 是   | xl2tpd配置。                  |
| l2tpSharedKey                    | string | 否   | 是   | L2TP共享密钥。                |

## SysVpnType<sup>12+</sup>

系统VPN网络类型。

**系统接口**：此接口为系统接口。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

| 名称                     | 值 | 说明                          |
| ------------------------ | -- | ----------------------------- |
| IKEV2_IPSEC_MSCHAPv2     | 1  | IKEv2/IPsec MSCHAPv2 VPN。    |
| IKEV2_IPSEC_PSK          | 2  | IKEv2/IPsec PSK VPN。         |
| IKEV2_IPSEC_RSA          | 3  | IKEv2/IPsec RSA VPN。         |
| L2TP_IPSEC_PSK           | 4  | L2TP/IPsec PSK VPN。          |
| L2TP_IPSEC_RSA           | 5  | L2TP/IPsec RSA VPN。          |
| IPSEC_XAUTH_PSK          | 6  | IPsec XAUTH PSK VPN。         |
| IPSEC_XAUTH_RSA          | 7  | IPsec XAUTH RSA VPN。         |
| IPSEC_HYBRID_RSA         | 8  | IPsec HYBRID RSA VPN。        |
| OPENVPN                  | 9  | OpenVPN。                     |

## VpnConnectState<sup>12+</sup>

VPN连接状态。

**系统接口**：此接口为系统接口。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

| 名称        | 类型    | 只读 | 可选 | 说明                                           |
| ----------- | ------- | ---- | ---- | ---------------------------------------------- |
| isConnected | boolean | 否   | 否   | VPN连接状态。true表示已连接，false表示未连接。 |

## MultiVpnConnectState<sup>20+</sup>

多VPN连接状态。

**系统接口**：此接口为系统接口。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

| 名称        | 类型    | 只读 | 可选 | 说明                                           |
| ----------- | ------- | ---- | ---- | ---------------------------------------------- |
| isConnected | boolean | 否   | 否   | VPN连接状态。true表示已连接，false表示未连接。 |
| bundleName  | string  | 否   | 否   | VPN所属应用的包名。                            |
| vpnId       | string  | 否   | 否   | VPN唯一标识（uuid）。                          |
