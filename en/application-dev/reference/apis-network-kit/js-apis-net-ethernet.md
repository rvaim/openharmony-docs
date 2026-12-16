# @ohos.net.ethernet (Ethernet Connection Management)

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=8a864a57f58c0e1aebd5d207a0ee7238ce58cf84 translatedAt=2026-12-15T11:57:02.299Z pushedAt=2026-12-16T07:52:36.380Z nl=1 -->

The **ethernet** module provides Ethernet management functions such as configuring a network proxy and obtaining the network IP address.

> **NOTE**
> The initial APIs of this module are supported since API version 9. Newly added APIs will be marked with a superscript to indicate their earliest API version.

## Modules to Import

```ts
import { ethernet } from '@kit.NetworkKit';
```

## HttpProxy<sup>10+</sup>

type HttpProxy = connection.HttpProxy

Defines the network proxy configuration.

**System capability**: SystemCapability.Communication.NetManager.Ethernet

| Type| Description                                      |
| ------- | ----------------------------------------|
| connection.HttpProxy     | Network proxy configuration.     |


## ethernet.getIfaceConfig

getIfaceConfig(iface: string, callback: AsyncCallback\<InterfaceConfiguration>): void

Obtains the configuration information of the specified NIC. This API uses an asynchronous callback to return the result.

**Since:** 26.1.0

**Required permission**: ohos.permission.GET_NETWORK_INFO

**System capability**: SystemCapability.Communication.NetManager.Ethernet

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| -------- | -------- | -------- | -------- |
| iface | string | Yes | Ethernet NIC name, for example, "eth0". It can be obtained through [getMacAddress](#ethernetgetmacaddress14). 2201005 is returned when the NIC is not an Ethernet NIC or the name does not exist. |
| callback | AsyncCallback\<[InterfaceConfiguration](#interfaceconfiguration)> | Yes | Callback function used to return the configuration information of the specified network interface. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Ethernet Connection Error Codes](errorcode-net-ethernet.md).

| ID | Error Message |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 2200001 | Invalid parameter value. |
| 2200002 | Failed to connect to the service. |
| 2200003 | System internal error. |
| 2201005 | Device information does not exist. |

**Example**

```ts
import { ethernet } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

ethernet.getIfaceConfig("eth0", (error: BusinessError, value: ethernet.InterfaceConfiguration) => {
  if (error) {
    console.error(`getIfaceConfig callback error = ${JSON.stringify(error)}`);
  } else {
    console.info(`getIfaceConfig callback mode = ${JSON.stringify(value.mode)}`);
    console.info(`getIfaceConfig callback ipAddr = ${JSON.stringify(value.ipAddr)}`);
    console.info(`getIfaceConfig callback route = ${JSON.stringify(value.route)}`);
    console.info(`getIfaceConfig callback gateway = ${JSON.stringify(value.gateway)}`);
    console.info(`getIfaceConfig callback netMask = ${JSON.stringify(value.netMask)}`);
    console.info(`getIfaceConfig callback dnsServers = ${JSON.stringify(value.dnsServers)}`);
  }
});
```

## ethernet.getIfaceConfig

getIfaceConfig(iface: string): Promise\<InterfaceConfiguration>

Obtains the configuration information of the specified NIC. This API uses a promise to return the result.

**Since:** 26.1.0

**Required permission**: ohos.permission.GET_NETWORK_INFO

**System capability**: SystemCapability.Communication.NetManager.Ethernet

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| -------- | -------- | -------- | -------- |
| iface | string | Yes | Ethernet NIC name, for example, "eth0". It can be obtained through [getMacAddress](#ethernetgetmacaddress14). The value 2201005 is returned when the device is not an Ethernet NIC or the name does not exist. |

**Return value**

| Type | Description |
| -------- | -------- |
| Promise\<[InterfaceConfiguration](#interfaceconfiguration)> | Promise object, returns the configuration information of the specified network interface. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Ethernet Connection Error Codes](errorcode-net-ethernet.md).

| ID | Error Message |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 2200001 | Invalid parameter value. |
| 2200002 | Failed to connect to the service. |
| 2200003 | System internal error. |
| 2201005 | Device information does not exist. |

**Example**

```ts
import { ethernet } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

ethernet.getIfaceConfig("eth0").then((data: ethernet.InterfaceConfiguration) => {
  console.info(`getIfaceConfig promise mode = ${JSON.stringify(data.mode)}`);
  console.info(`getIfaceConfig promise ipAddr = ${JSON.stringify(data.ipAddr)}`);
  console.info(`getIfaceConfig promise route = ${JSON.stringify(data.route)}`);
  console.info(`getIfaceConfig promise gateway = ${JSON.stringify(data.gateway)}`);
  console.info(`getIfaceConfig promise netMask = ${JSON.stringify(data.netMask)}`);
  console.info(`getIfaceConfig promise dnsServers = ${JSON.stringify(data.dnsServers)}`);
}).catch((error: BusinessError) => {
  console.error(`getIfaceConfig promise error = ${JSON.stringify(error)}`);
});
```

## ethernet.on('interfaceStateChange')

on(type: 'interfaceStateChange', callback: Callback\<InterfaceStateInfo\>): void

Registers a listener for the Ethernet NIC state change event.

This event is triggered when an Ethernet NIC is connected, removed, or when its link activation status changes. After registration, you will not immediately receive a notification of the  current NIC state; the callback is triggered only when the state changes.

If the same callback function is used to call on repeatedly, it takes effect only once and no duplicate notification is received. To register multiple listeners, use different callback functions, and each callback function receives the event notification.

**Since:** 26.1.0

**Required permission**: ohos.permission.GET_NETWORK_INFO

**System capability**: SystemCapability.Communication.NetManager.Ethernet

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| -------- | ------------------------------------------------------ | ---- | ---------------------------------------- |
| type | string | Yes | Subscribed event type. 'interfaceStateChange': registers to listen for the Ethernet NIC state change event. |
| callback | Callback\<[InterfaceStateInfo](#interfacestateinfo)\> | Yes | Callback invoked to return the Ethernet NIC state information. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                 |
| -------- | ---------------------------------------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API.                       |

**Example**

```ts
import { ethernet } from '@kit.NetworkKit';

ethernet.on('interfaceStateChange', (state: ethernet.InterfaceStateInfo) => {
  console.info(`on interfaceStateChange = ${JSON.stringify(state)}`);
});
ethernet.off('interfaceStateChange');
```

## ethernet.off('interfaceStateChange')

off(type: 'interfaceStateChange', callback?: Callback\<InterfaceStateInfo\>): void

Unregisters the event for listening for Ethernet NIC state changes.

**Since:** 26.1.0

**Required permission**: ohos.permission.GET_NETWORK_INFO

**System capability**: SystemCapability.Communication.NetManager.Ethernet

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name     | Type                                                   | Mandatory | Description                                     |
| -------- | ------------------------------------------------------ | -------- | ---------------------------------------- |
| type     | string                                                 | Yes      | Event type to unsubscribe from. 'interfaceStateChange': unregisters the event for listening for Ethernet NIC state changes. |
| callback | Callback\<[InterfaceStateInfo](#interfacestateinfo)\> | No       | Callback function. You can specify a callback to cancel the corresponding subscription, or omit the callback to cancel all subscriptions.        |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                 |
| -------- | ---------------------------------------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API.                       |

**Example**

```ts
import { ethernet } from '@kit.NetworkKit';

ethernet.on('interfaceStateChange', (state: ethernet.InterfaceStateInfo) => {
  console.info(`on interfaceStateChange = ${JSON.stringify(state)}`);
});
ethernet.off('interfaceStateChange');
```

## ethernet.getMacAddress<sup>14+</sup>

getMacAddress(): Promise\<Array\<MacAddressInfo>>

Obtains the names of all Ethernet NICs and the MAC address information of the corresponding NICs. This API uses a promise to return the result.

**Required permission**: ohos.permission.GET_ETHERNET_LOCAL_MAC

**System capability**: SystemCapability.Communication.NetManager.Ethernet

**Return value**

| Type                                                   | Description                              |
|-------------------------------------------------------| ---------------------------------- |
| Promise\<Array\<[MacAddressInfo](#macaddressinfo14)\>\> | Promise object used to return the names of all Ethernet NICs and the corresponding MAC address information.        |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Ethernet Connection Error Codes](errorcode-net-ethernet.md).

| ID| Error Message                                |
| ------- | ----------------------------------------|
| 201     | Permission denied.                      |
| 2200002 | Operation failed. Cannot connect to service.       |
| 2201005 | Device information does not exist.  |

**Example**

```ts
import { ethernet } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

ethernet.getMacAddress().then((data: Array<ethernet.MacAddressInfo>) => {
  console.info(`getMacAddress promise data = ${JSON.stringify(data)}`);
}).catch((error: BusinessError) => {
  console.error(`getMacAddress promise error = ${JSON.stringify(error)}`);
});
```

## MacAddressInfo<sup>14+</sup>
Defines the name and MAC address of an Ethernet NIC.

**System capability**: SystemCapability.Communication.NetManager.Ethernet

| Name  | Type                                          | Read-Only| Optional|Description                   |
| -------- | ---------------------------------------------- | ---- | --- | ---------------------- |
| iface        | string                  |  No   | No | Ethernet NIC name, for example, "eth0". It can be obtained through [getMacAddress](#ethernetgetmacaddress14).                                        |
| macAddress       | string                |  No   | No | MAC address information of the Ethernet NIC, in the format of "XX:XX:XX:XX:XX:XX". |

## ethernet.getEthernetDeviceInfos

getEthernetDeviceInfos(): Promise\<Array\<EthernetDeviceInfos>>

Obtains the device information of the local Ethernet NIC (such as supplier name, product name, maximum link rate, etc.). This API uses a promise to return the result.

**Since:** 26.1.0

**Required permission**: ohos.permission.GET_NETWORK_INFO

**System capability**: SystemCapability.Communication.NetManager.Ethernet

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type | Description |
| -------- | -------- |
| Promise\<Array\<[EthernetDeviceInfos](#ethernetdeviceinfos)>> | Promise used to return the result. If the operation is successful, the Ethernet device information list is returned. If the operation fails, an error code is returned. |

**Error code**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Ethernet Connection Error Codes](errorcode-net-ethernet.md).

| ID | Error Message |
| -------- | -------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 2201005 | Device information does not exist. |

**Example**

```ts
import { ethernet } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

ethernet.getEthernetDeviceInfos().then((data: Array<ethernet.EthernetDeviceInfos>) => {
  console.info(`getEthernetDeviceInfos data.length = ${JSON.stringify(data.length)}`);
  for (let i = 0; i < data.length; i++) {
    console.info(`getEthernetDeviceInfos = ${JSON.stringify(data[i])}`);
  }
}).catch((err: BusinessError) => {
  console.error(`getEthernetDeviceInfos err = ${err.code}`);
});
```

## InterfaceConfiguration

Defines the network configuration for the Ethernet connection.

**Since:** 26.1.0

**System capability**: SystemCapability.Communication.NetManager.Ethernet

| Name          | Type                    | Read-Only |Optional| Description                                                         |
| ------------ | ----------------------- | ---|-----|------------------------------------------------------- |
| mode         | [IPSetMode](#ipsetmode) | No |No |Ethernet connection configuration mode. |
| ipAddr       | string                  | No |No |Static IP address. Multiple addresses are separated by commas. |
| route        | string                  | No |No |Static route. Multiple addresses are separated by commas. |
| gateway      | string                  | No |No |Gateway. Multiple addresses are separated by commas. |
| netMask      | string                  | No |No |Subnet mask (dotted decimal notation). Multiple addresses are separated by commas. |
| dnsServers   | string                  | No |No |DNS server address. Multiple addresses are separated by commas. |
| httpProxy    | [HttpProxy](js-apis-net-connection.md#httpproxy10) | No |Yes |HTTP proxy configuration. This field is not returned when no proxy is configured. |

## IPSetMode

Defines the Ethernet connection mode.

**Since:** 26.1.0

**System capability**: SystemCapability.Communication.NetManager.Ethernet

| Name                  | Value   | Description                        |
| --------------------- | ---- | -------------------------- |
| STATIC                | 0    | Static network configuration for an Ethernet connection. |
| DHCP                  | 1    | Dynamic network configuration for an Ethernet connection. |
| LAN_STATIC            | 2    | Static network configuration for a LAN connection.    |
| LAN_DHCP              | 3    | Dynamic network configuration for a LAN connection.    |

## EthernetDeviceInfos

Defines the Ethernet device information.

**Since:** 26.1.0

**System capability**: SystemCapability.Communication.NetManager.Ethernet

| Name           | Type                    | Read-Only | Optional | Description                                                         |
| ------------   | ----------------------- | ---| ---|------------------------------------------------------------ |
| ifaceName      | string                  | No | No | NIC name.      |
| deviceName     | string                  | No | No | Device name.    |
| connectionMode | [DeviceConnectionType](#deviceconnectiontype)  | No | No | Device connection mode. |
| supplierName   | string                  | No | No | Vendor name. |
| supplierId     | string                  | No | No | Supplier ID. |
| productName    | string                  | No | No | Product name. |
| maximumRate    | string                  | No | No | Maximum link rate, in Mb/s. |

## DeviceConnectionType

Defines the Ethernet device connection modes.

**Since:** 26.1.0

**System capability**: SystemCapability.Communication.NetManager.Ethernet

| Name                  | Value   | Description                        |
| --------------------- | ---- | -------------------------- |
| BUILT_IN              | 0    | Internal connection mode. |
| EXTERNAL              | 1    | External connection mode. For example, the Ethernet device is connected through a USB. |

## InterfaceStateInfo

Listens for state changes of an Ethernet NIC.

**Since:** 26.1.0

**System capability**: SystemCapability.Communication.NetManager.Ethernet

**Model restriction**: This API can be used only in the stage model.

| Name   | Type    | Read-Only | Optional | Description                                                      |
| ------ | ------- | --------- | -------- | --------------------------------------------------------------- |
| iface  | string  | No        | No       | Name of the Ethernet NIC.                                             |
| active | boolean | No        | No       | Whether the Ethernet NIC is in the active state. The value **true** indicates active, and **false** indicates inactive. This field reflects only the link state, and does not mean that the NIC has been configured with an IP address. |